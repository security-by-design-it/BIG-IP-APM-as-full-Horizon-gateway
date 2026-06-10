# Replacing Omnissa Unified Access Gateway with F5 BIG-IP APM

Manual (non-Guided-Configuration) implementation guide for replacing Omnissa (formerly VMware) **Unified Access Gateway (UAG)** appliances with **F5 BIG-IP LTM + APM** as the secure gateway, authentication point and load balancer for an Omnissa Horizon environment.

**Scope: Blast Extreme only.** PCoIP is deliberately out of scope because vendor support for PCoIP is being phased out.

## What you get

The BIG-IP takes over three UAG roles:

| Role | BIG-IP module | How |
|------|---------------|-----|
| Load balancing of Connection Servers | LTM | Pool + broker-aware health monitor + persistence |
| Pre-authentication in the DMZ | APM | Access policy (AD, or SAML to Entra ID) |
| Blast Extreme gateway/proxy | APM (VDI profile) | Blast over TCP **and** UDP 8443, incl. BEAT |

## Three authentication variants

This repo documents three deployment variants. They can co-exist on the same BIG-IP (separate virtual servers / FQDNs), so you can serve zero clients and SAML users side by side.

| Variant | Doc | Who authenticates | Typical clients |
|---------|-----|-------------------|-----------------|
| **A — Native Horizon authentication (LTM-only)** | [docs/03-variant-a-native-auth.md](docs/03-variant-a-native-auth.md) | Connection Server (native Omnissa login) | Zero/thin clients that must talk to the native Horizon XML-API login, internal users |
| **B — APM authentication (AD, web-based)** | [docs/04-variant-b-apm-ad-auth.md](docs/04-variant-b-apm-ad-auth.md) | BIG-IP APM (logon page / native client prompt), AD (+ optional MFA), credential-based SSO to Horizon | Browser (HTML Access) **and** Omnissa Horizon Client |
| **C — Entra ID SAML** | [docs/05-variant-c-entra-id-saml.md](docs/05-variant-c-entra-id-saml.md) | Entra ID (SAML IdP), APM as SP; SSO into Horizon is also SAML + True SSO | Browser and Horizon Client, MFA/Conditional Access via Entra |

## Reading order

1. [docs/01-prerequisites.md](docs/01-prerequisites.md) — versions, licensing, certificates, firewall ports, Horizon-side settings (`locked.properties`, gateway settings)
2. [docs/02-common-base-config.md](docs/02-common-base-config.md) — tmsh objects shared by all variants: monitor, pool, SSL profiles, persistence, connectivity & VDI profiles
3. One (or more) of the variant documents above
4. [docs/06-testing-and-cutover.md](docs/06-testing-and-cutover.md) — test matrix, migration from UAG, rollback

## Architecture

### Variants B/C — BIG-IP APM as full Horizon gateway

```mermaid
flowchart TB
    subgraph internet["Internet"]
        client["Browser / Omnissa Horizon Client"]
    end

    subgraph dmz["DMZ — BIG-IP HA pair (LTM + APM)"]
        vs443["vs_horizon_443<br/>XML-API + HTML Access<br/>APM access policy"]
        vstcp["vs_blast_8443_tcp<br/>Blast Extreme TCP"]
        vsudp["vs_blast_8443_udp<br/>Blast Extreme UDP / BEAT"]
        vdi["APM VDI profile<br/>(Blast proxy, per-session routing)"]
        vstcp --> vdi
        vsudp --> vdi
    end

    subgraph idp["Identity"]
        ad["Active Directory<br/>(variant B)"]
        entra["Entra ID — SAML IdP<br/>(variant C)"]
    end

    subgraph internal["Internal network"]
        cs1["Connection Server cs01<br/>tunnel/BSG <b>disabled</b>"]
        cs2["Connection Server cs02<br/>tunnel/BSG <b>disabled</b>"]
        desk["VDI desktops / RDS hosts<br/>Horizon Agent :22443"]
        tsso["True SSO<br/>Enrollment Server + MS CA<br/>(variant C)"]
    end

    client -- "443 TCP" --> vs443
    client -- "8443 TCP" --> vstcp
    client -- "8443 UDP (BEAT)" --> vsudp
    client -. "SAML redirect (variant C)" .-> entra

    vs443 -- "AD Auth / AD Query<br/>(variant B)" --> ad
    vs443 -- "443 re-encrypt<br/>least-conn + persistence" --> cs1
    vs443 --> cs2
    vdi -- "Blast 22443 TCP/UDP<br/>direct to assigned desktop" --> desk

    cs1 -. "True SSO cert logon" .-> tsso
    cs2 -.-> tsso
    tsso -.-> desk
```

### Variant A — LTM-only, native Horizon authentication (zero clients)

```mermaid
flowchart LR
    zc["Zero / thin client<br/>(native Omnissa login)"]

    subgraph bigip["BIG-IP (LTM only)"]
        v443["vs_native_443"]
        v8443["vs_native_8443_tcp/udp<br/>SSL pass-through"]
        persist(["source-addr persistence<br/>match-across-services<br/>pins 443 + 8443 to same CS"])
    end

    subgraph cs["Connection Servers — BSG <b>enabled</b>"]
        csa["cs01 :443 / :8443"]
        csb["cs02 :443 / :8443"]
    end

    desk["VDI desktop :22443"]

    zc -- "443 (XML-API, native auth)" --> v443
    zc -- "8443 TCP/UDP (Blast)" --> v8443
    v443 --> csa
    v8443 --> csa
    v443 -.-> csb
    v8443 -.-> csb
    csa -- "Blast Secure Gateway" --> desk

    persist -.- v443
    persist -.- v8443
```

## Example values used throughout

| Placeholder | Meaning |
|-------------|---------|
| `horizon.example.com` | External FQDN (VIP) |
| `192.0.2.10` | External VIP address |
| `10.10.20.11` / `10.10.20.12` | Connection Servers `cs01` / `cs02` |
| `EXAMPLE` / `example.local` | AD NetBIOS / DNS domain |

Replace these with your own values. **Never commit real IPs, hostnames or certificates to a public repo.**

## Disclaimer

Tested concepts against BIG-IP TMOS 15.1+/17.x with APM and Omnissa Horizon 8 (2xxx). Always validate the exact TMOS ↔ Horizon ↔ client combination against the current **F5 APM Client Compatibility Matrix** and Omnissa interoperability documentation before production use. Configuration snippets are provided as-is, without warranty.

## License

MIT — see [LICENSE](LICENSE).
