# 04 — Variant B: APM authentication against Active Directory

The classic UAG-replacement scenario: BIG-IP APM pre-authenticates users in the DMZ against AD (optionally with MFA), then performs **credential-based SSO** into Horizon and proxies Blast directly to the desktops. Works for:

- **Browsers** (HTML Access): APM presents its logon page, then the Horizon HTML5 client.
- **Omnissa Horizon Client**: APM intercepts the Horizon XML-API, so the *client renders its own native credential prompt* — driven by the APM policy. Users do not see a web form; the experience is identical to UAG.

## Traffic flow

```mermaid
flowchart LR
    c["Browser /<br/>Horizon Client"]
    subgraph f5["BIG-IP APM"]
        v1["vs_horizon_443<br/>access policy psp_horizon_ad"]
        v2["vs_blast_8443_tcp/udp<br/>VDI profile (no pool)"]
    end
    ad["Active Directory<br/>(+ optional RADIUS MFA)"]
    cs["pool_horizon_cs_443<br/>tunnel/BSG disabled"]
    d["Assigned desktop :22443"]

    c -- "443" --> v1
    c -- "8443 TCP/UDP" --> v2
    v1 -- "AD Auth + AD Query" --> ad
    v1 -- "443 re-encrypt, SSO" --> cs
    v2 -- "Blast, per APM session" --> d
```

Connection Servers: Secure Tunnel and Blast Secure Gateway **disabled** (see prerequisites).

## 1. AAA server (Active Directory)

`Access → Authentication → Active Directory`:

```bash
tmsh create apm aaa active-directory aaa_ad_example \
    domain example.local \
    use-pool enabled \
    domain-controller-pool-name pool_dc_ldap \
    admin-name "svc-f5-ldap" \
    admin-encrypted-password '<set-via-gui-or-secure-method>'
```

Create `pool_dc_ldap` with ≥2 domain controllers and an LDAP monitor first. The bind account needs read rights only. Prefer LDAPS (636) — set this on the AAA object in the GUI (`SSL: Enabled`).

Optional MFA: add a RADIUS AAA object (`Access → Authentication → RADIUS`) pointing at your MFA broker and insert a RADIUS Auth agent in the policy after AD Auth.

## 2. SSO configuration (credential forwarding)

APM caches the credentials from logon and replays them to Horizon. With the VDI profile this happens through the View XML-API natively; explicitly map the variables in the access profile's SSO/credential settings:

- `Access → Profiles/Policies → [profile] → SSO / Auth Domains`
- Username source: `session.logon.last.username`
- Password source: `session.logon.last.password`

## 3. Webtop and VMware View resource

```bash
# Full webtop (for browser users)
tmsh create apm resource webtop webtop_horizon type full customization-group standard

# VMware View remote desktop resource pointing at the CS pool
# GUI: Access → Connectivity/VPN → VDI/RDP → Remote Desktops → Create
#   Type: VMware View
#   Destination: pool_horizon_cs_443  (Pool)
#   Server Side SSL: enabled (re-encrypt)
#   Single Sign-On: enabled, username/password from session variables above
```

(The View resource has GUI-only options; create it in the GUI and export with `tmsh list apm resource remote-desktop` for your repo.)

## 4. Access profile and policy (VPE)

Create the profile:

```bash
tmsh create apm profile access psp_horizon_ad \
    profile-type all \
    accept-languages add { en }
```

Build the policy in the Visual Policy Editor (`Access → Profiles/Policies → Edit`):

```
Start
 └─ Client Type
     ├─ [VMware View]   ─ VMware View Logon Page ─ AD Auth ─ AD Query ─ Advanced Resource Assign ─ Allow
     ├─ [Full/Browser]  ─ Logon Page ───────────── AD Auth ─ AD Query ─ Advanced Resource Assign ─ Allow
     └─ [fallback] ─ Deny
```

Agent settings:

- **Client Type**: distinguishes the native Horizon Client (View branch) from browsers; the *VMware View Logon Page* agent renders the prompt inside the native client.
- **AD Auth**: AAA server `aaa_ad_example`. Insert a RADIUS Auth agent after it for MFA if required. (For the native-client branch, verify your MFA flow is client-compatible — challenge/response prompts work, browser redirects do not.)
- **AD Query**: fetch `memberOf`; add a branch rule so only members of e.g. `GRP-Horizon-Extern` continue, all others hit Deny.
- **Advanced Resource Assign**: assign the **VMware View resource** + **webtop_horizon**.

Set the access profile timeouts to mirror (or tighten) the old UAG values: `Inactivity Timeout`, `Maximum Session Timeout`, `Max Sessions Per User`.

Apply the policy (green **Apply Access Policy** banner) after every change.

## 5. Virtual servers

```bash
# 443 — XML-API + HTML Access, with the access policy
tmsh create ltm virtual vs_horizon_443 \
    destination 192.0.2.10:443 \
    ip-protocol tcp \
    profiles add { tcp http_horizon \
                   cssl_horizon { context clientside } \
                   sssl_horizon { context serverside } \
                   cp_horizon { context clientside } \
                   vdi_horizon ppp rewrite \
                   psp_horizon_ad } \
    pool pool_horizon_cs_443 \
    persist replace-all-with { persist_horizon_src } \
    source-address-translation { type automap }

# 8443 TCP — Blast proxy (no pool: APM routes per session to the assigned desktop)
tmsh create ltm virtual vs_blast_8443_tcp \
    destination 192.0.2.10:8443 \
    ip-protocol tcp \
    profiles add { tcp http_horizon \
                   cssl_horizon { context clientside } \
                   cp_horizon { context clientside } \
                   vdi_horizon \
                   psp_horizon_ad } \
    source-address-translation { type automap }

# 8443 UDP — Blast/BEAT proxy
tmsh create ltm virtual vs_blast_8443_udp \
    destination 192.0.2.10:8443 \
    ip-protocol udp \
    profiles add { udp vdi_horizon } \
    source-address-translation { type automap }
```

Notes:

- The Blast virtuals have **no pool**: the VDI profile proxies each Blast connection to the desktop (`:22443`) recorded in the user's APM session.
- The exact profile set on the 8443 virtuals differs slightly per TMOS release — after building, compare with what F5's current manual-deployment guidance for your version generates (`tmsh list ltm virtual vs_blast_8443_tcp` vs. the K-article) and align. The functional requirements are: client-ssl on TCP, the VDI profile on both, and SNAT.
- If `ppp`/`rewrite` are rejected on your version when attached via tmsh, add the connectivity profile via the GUI on the 443 virtual (`Access Policy` section) — the GUI attaches the correct dependent profiles automatically.

## 6. Validation

1. **Browser**: `https://horizon.example.com` → APM logon page → webtop → launch desktop → HTML Access session over Blast.
2. **Horizon Client**: add server `horizon.example.com` → native credential prompt (driven by APM) → desktop list → launch → verify Blast over **UDP 8443** (Horizon Performance Tracker shows BEAT switching to UDP).
3. Wrong password / non-group member → denied, with a clear entry in `/var/log/apm`.
4. Session report: `Access → Overview → Active Sessions` shows session variables incl. assigned desktop.
5. Kill the UDP path on the firewall → client must transparently fall back to Blast over TCP 8443.
