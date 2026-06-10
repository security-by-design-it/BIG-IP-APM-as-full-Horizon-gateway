# 01 — Prerequisites

## 1. Versions and licensing

- BIG-IP **LTM + APM** (APM add-on or Better/Best bundle). Blast Extreme over **UDP with BEAT** requires APM **14.0 or later**; use a current LTS release (15.1+ / 17.x recommended).
- APM **Access Sessions / CCU** licensed for your peak concurrent external users (+ ~20% headroom). Variant A (LTM-only) does not consume APM sessions.
- Omnissa Horizon 8 (Connection Servers in a replicated group). Validate the exact combination against the **F5 APM Client Compatibility Matrix** for your TMOS version.
- Horizon clients: Omnissa Horizon Client, HTML Access (browser), and for variant A your zero/thin client firmware with Blast support.

## 2. Certificates

- A publicly trusted certificate for the external FQDN (e.g. `horizon.example.com`), including any additional SANs you plan to use (one FQDN per variant keeps things clean, e.g. `desktop.example.com` for variant A).
- Import certificate, key and CA chain on the BIG-IP:

```bash
tmsh install sys crypto cert horizon.example.com from-local-file /var/tmp/horizon.example.com.crt
tmsh install sys crypto key  horizon.example.com from-local-file /var/tmp/horizon.example.com.key
tmsh install sys crypto cert ca-bundle-horizon   from-local-file /var/tmp/ca-chain.crt
```

> Tip: automate renewal (e.g. ACME-based tooling on the BIG-IP) so the gateway never goes down on an expired cert.

## 3. Firewall ports

External → BIG-IP VIP:

| Port | Proto | Purpose |
|------|-------|---------|
| 443  | TCP | XML-API, HTML Access, tunnel |
| 8443 | TCP | Blast Extreme (TCP fallback) |
| 8443 | UDP | Blast Extreme / BEAT (best user experience) |

BIG-IP (self-IP/SNAT) → internal:

| Dest | Port | Proto | Purpose |
|------|------|-------|---------|
| Connection Servers | 443 | TCP | XML-API (re-encrypted) |
| Connection Servers | 8443 | TCP | Only variant A (Blast Secure Gateway on CS) |
| VDI desktops / RDS hosts | 22443 | TCP+UDP | Blast (variants B/C: proxied directly to the agent) |
| Domain controllers | 636/389/3268 | TCP | LDAPS/LDAP for APM AD auth & queries (variants B/C) |
| MFA server (optional) | 1812 | UDP | RADIUS |

DNS + NTP must be configured on the BIG-IP (`System → Configuration → Device`) — APM hard-requires both.

## 4. Horizon Connection Server settings

### 4.1 Gateway settings per variant

| Setting (per Connection Server) | Variant A (LTM-only) | Variants B/C (APM gateway) |
|---|---|---|
| Secure Tunnel | Enabled | **Disabled** |
| Blast Secure Gateway | Enabled | **Disabled** |
| PCoIP Secure Gateway | Disabled (PCoIP out of scope) | Disabled |

Disabling tunnel/BSG in variants B/C is essential: with them enabled you get **double tunneling** (BIG-IP proxy → CS gateway → desktop) and a measurable performance hit.

### 4.2 `locked.properties` (origin checking)

Because clients connect to a load-balanced FQDN that differs from the Connection Server hostnames, add on **each** Connection Server (`<install>\VMware\VMware View\Server\sslgateway\conf\locked.properties`):

```properties
balancedHost=horizon.example.com
# add every FQDN that fronts the CS group:
portalHost.1=horizon.example.com
portalHost.2=desktop.example.com
```

Restart the Connection Server service after editing. (Setting `checkOrigin=false` also works but weakens CSRF/origin protection — prefer the explicit host entries.)

### 4.3 External URLs (variant A only)

In variant A the Blast Secure Gateway on the CS terminates Blast, so set per CS:

- **Blast External URL**: `https://desktop.example.com:8443`

Source-address persistence across services on the BIG-IP (see common base config) guarantees the 8443 connection lands on the same CS that brokered the session.

## 5. What to collect from the existing UAGs before you start

- Authentication methods and any smart policies in use
- Session timeout values (idle / max)
- Peak concurrent session counts (sizing input for APM CCU)
- TLS certificate inventory and expiry dates
- Client mix: browser vs Horizon Client vs zero/thin clients (decides which variants you need)
