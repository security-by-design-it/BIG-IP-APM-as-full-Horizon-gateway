# 05 — Variant C: Entra ID (SAML) with SAML SSO into Horizon

In this variant authentication moves to **Microsoft Entra ID**: APM acts as **SAML Service Provider** towards Entra ID, and — because no AD password ever touches the BIG-IP — SSO into Horizon is **also SAML**: APM asserts the identity to the Connection Server (SAML authenticator), and **Horizon True SSO** logs the user into the Windows desktop with a short-lived certificate.

You get Entra Conditional Access, MFA, passwordless/FIDO2 and device compliance in front of Horizon, with single sign-on all the way to the desktop.

## Components and trust chain

```mermaid
sequenceDiagram
    autonumber
    participant U as User (browser /<br/>Horizon Client)
    participant F5 as BIG-IP APM<br/>(SP ⇄ Entra, IdP ⇄ Horizon)
    participant E as Entra ID (IdP)
    participant CS as Connection Server<br/>(SAML authenticator)
    participant TS as True SSO<br/>Enrollment Server + MS CA
    participant D as VDI Desktop

    U->>F5: https://horizon.example.com (443)
    F5->>U: Redirect to Entra (SAML AuthnRequest)
    U->>E: Login + MFA / Conditional Access
    E->>F5: SAML assertion (UPN) via ACS
    Note over F5: APM session established<br/>resource assign: View resource (SAML SSO)
    F5->>CS: XML-API + SAML assertion<br/>(APM acts as IdP)
    CS->>TS: Request short-lived logon certificate
    TS-->>CS: Certificate issued
    CS-->>F5: Desktop entitlement / launch info
    U->>F5: Blast 8443 TCP/UDP
    F5->>D: Blast proxied to agent :22443
    CS->>D: Certificate logon (True SSO)
    Note over U,D: Single sign-on all the way<br/>to the Windows desktop
```

Three trusts to configure:

1. **Entra ID ⇄ APM (SP)** — Enterprise application in Entra, SP service + external IdP connector on the BIG-IP.
2. **APM (IdP) ⇄ Connection Server (SP)** — SAML authenticator in the Horizon Console pointing at the BIG-IP's IdP metadata.
3. **True SSO** — Enrollment Server + Microsoft Enterprise CA with the True SSO certificate template; Connection Servers configured for True SSO per the Omnissa documentation.

## 1. Entra ID: Enterprise application

In Entra ID (`Enterprise applications → New application → Create your own`):

- Single sign-on method: **SAML**
- **Identifier (Entity ID)**: `https://horizon.example.com`
- **Reply URL (ACS)**: `https://horizon.example.com/saml/sp/profile/post/acs`
- **NameID**: `user.userprincipalname` (format: persistent or unspecified)
- Optional claims: `memberOf`-style group claims if you want to authorize on Entra groups instead of an on-prem AD Query.
- Assign the user groups that may access Horizon.
- Download the **Federation Metadata XML**.

Apply your Conditional Access policy (MFA, compliant device, etc.) to this application — this replaces UAG smart policies.

## 2. BIG-IP: SAML SP towards Entra ID

`Access → Federation → SAML Service Provider`:

1. **External IdP Connectors → Create From Metadata** → upload the Entra Federation Metadata XML → name `idp_entra_horizon`.
2. **Local SP Services → Create**:
   - Name: `sp_horizon`
   - Entity ID: `https://horizon.example.com`
   - Host: `horizon.example.com`
3. **Bind/Unbind IdP Connectors**: bind `sp_horizon` ⇄ `idp_entra_horizon`.

## 3. BIG-IP: SAML IdP towards the Connection Servers

`Access → Federation → SAML Identity Provider`:

1. **Local IdP Services → Create**:
   - Name: `idp_horizon_cs`
   - IdP Entity ID: `https://horizon.example.com/idp`
   - Assertion Subject: `%{session.saml.last.nameIDValue}` (the UPN received from Entra)
   - Signing certificate: a dedicated SAML signing cert/key pair.
2. **Export Metadata** for this IdP service — you import this XML in the Horizon Console in step 4.
3. **External SP Connectors**: import the Connection Server SP metadata (`https://cs01.example.local/SAML/metadata/sp.xml`) and bind it to `idp_horizon_cs`. Repeat/bind for every CS in the group as required by your Horizon version.

## 4. Horizon Console: SAML authenticator + True SSO

1. `Settings → Servers → Connection Servers → Edit → Authentication`:
   - *Delegation of authentication to VMware Horizon (SAML 2.0 Authenticator)*: **Allowed** (use **Required** only after successful testing — it blocks all non-SAML logins, including variant A/B on the same CS group; use separate CS groups if you mix variants with `Required`).
   - Create a SAML authenticator of type *Static* and paste the BIG-IP IdP metadata XML from step 3.
2. Configure **True SSO** (Omnissa docs): install the Enrollment Server, create the `True SSO` certificate template on the Microsoft Enterprise CA, then pair it via `vdmutil --authAs ... --enableTrueSSO` and link the SAML authenticator to True SSO mode `ENABLED`.
3. Keep Secure Tunnel / Blast Secure Gateway **disabled** (the BIG-IP proxies Blast, identical to variant B).

## 5. Access policy (VPE)

Create a separate access profile `psp_horizon_saml` (profile-type `all`) and build:

```
Start
 └─ Client Type
     ├─ [Full/Browser] ─ SAML Auth (SP: sp_horizon) ─ [AD Query*] ─ Advanced Resource Assign ─ Allow
     ├─ [VMware View]  ─ SAML Auth (SP: sp_horizon) ─ [AD Query*] ─ Advanced Resource Assign ─ Allow
     └─ [fallback] ─ Deny
```

- **SAML Auth** agent: AAA = `sp_horizon`. The Horizon Client performs the Entra login through its embedded browser flow; verify your installed client version supports SAML redirect through APM (APM Client Compatibility Matrix).
- **AD Query*** (optional but recommended): cross-reference the UPN (`session.saml.last.nameIDValue`) against on-prem AD to fetch `memberOf` for authorization and to populate `sAMAccountName` if needed. Skip it if you authorize purely on Entra group claims.
- **Advanced Resource Assign**: the same **VMware View resource** pattern as variant B, but with Single Sign-On method **SAML** — select the IdP service `idp_horizon_cs` in the resource's SSO settings so APM sends the SAML artifact/assertion to the CS instead of credentials.

## 6. Virtual servers

Identical to variant B (`vs_horizon_443`, `vs_blast_8443_tcp`, `vs_blast_8443_udp`) but with `psp_horizon_saml` attached instead of `psp_horizon_ad`. If both variants must run simultaneously, use a second FQDN + VIP (e.g. `sso.example.com` / `192.0.2.11`) with its own client-ssl profile and virtual servers.

## 7. Validation

1. Browser → `https://horizon.example.com` → redirect to Entra login (MFA/Conditional Access enforced) → back to APM webtop → launch desktop → **no Windows credential prompt** (True SSO certificate logon).
2. Horizon Client → same flow via embedded browser.
3. Disconnect/reconnect and desktop **unlock** scenarios — these exercise True SSO re-issuance and are the classic weak spot; test them explicitly.
4. Revoke the user's Entra session / disable the account → new logins blocked.
5. Check the True SSO health dashboard in the Horizon Console (Enrollment Server and CA status green).

## Common pitfalls

| Symptom | Cause |
|---|---|
| Entra login OK, then Horizon shows its own password prompt | SAML authenticator not linked to the assertion APM sends, or the View resource SSO is still set to credential mode instead of SAML |
| Desktop launch prompts for Windows password | True SSO chain broken (Enrollment Server, CA template, or authenticator not in True SSO mode) |
| Works in browser, fails in Horizon Client | Client version lacks SAML-through-APM support — check the compatibility matrix |
| Login loop at ACS | Reply URL mismatch (`/saml/sp/profile/post/acs`) or clock skew between BIG-IP and Entra |
