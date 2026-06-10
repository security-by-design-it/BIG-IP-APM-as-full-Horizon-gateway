# 03 — Variant A: Native Horizon authentication (zero / thin clients)

In this variant the BIG-IP is **LTM-only**: it load balances and persists, but does **not** authenticate. The zero/thin client (or any Horizon client) talks straight to the **native Omnissa login** exposed by the Connection Server via the XML-API. The Blast Secure Gateway (BSG) on the Connection Server terminates the Blast session.

Use this variant when:

- zero/thin clients cannot (or should not) interact with an APM access policy and must see the unmodified native Horizon authentication flow;
- you want a path that consumes **no APM CCU licenses**;
- internal users should be load balanced without pre-authentication.

> Security note: there is **no pre-authentication in the DMZ** in this variant. Unauthenticated traffic reaches the Connection Servers. If these clients connect from the internet, compensate with network controls (source restrictions, IPS) or keep this variant internal-only / restricted to known sites.

## Traffic flow

```mermaid
flowchart LR
    zc["Zero client"]
    subgraph f5["BIG-IP (LTM only)"]
        v1["vs_native_443"]
        v2["vs_native_8443_tcp/udp<br/>SSL pass-through"]
        p(["persist_horizon_src<br/>match-across-services:<br/>443 + 8443 → same CS"])
    end
    cs["Connection Server (BSG enabled)<br/>native Omnissa login"]
    d["Desktop :22443"]

    zc -- "443: XML-API, native auth" --> v1
    zc -- "8443: Blast" --> v2
    v1 --> cs
    v2 --> cs
    cs -- "Blast Secure Gateway" --> d
    p -.- v1
    p -.- v2
```

## Horizon side

Per Connection Server (see also [01-prerequisites](01-prerequisites.md)):

- Secure Tunnel: **enabled**
- Blast Secure Gateway: **enabled**
- Blast External URL: `https://desktop.example.com:8443`
- `locked.properties`: `balancedHost=desktop.example.com`

## BIG-IP virtual servers

Uses the common objects from [02-common-base-config](02-common-base-config.md).

```bash
# 443 — XML-API + native login + tunnel
tmsh create ltm virtual vs_native_443 \
    destination 192.0.2.20:443 \
    ip-protocol tcp \
    profiles add { tcp http_horizon cssl_horizon { context clientside } sssl_horizon { context serverside } } \
    pool pool_horizon_cs_443 \
    persist replace-all-with { persist_horizon_src } \
    source-address-translation { type automap }

# 8443 TCP — Blast to the Blast Secure Gateway on the CS
tmsh create ltm virtual vs_native_8443_tcp \
    destination 192.0.2.20:8443 \
    ip-protocol tcp \
    profiles add { tcp } \
    pool pool_horizon_cs_8443 \
    persist replace-all-with { persist_horizon_src } \
    source-address-translation { type automap }

# 8443 UDP — Blast/BEAT to the Blast Secure Gateway on the CS
tmsh create ltm virtual vs_native_8443_udp \
    destination 192.0.2.20:8443 \
    ip-protocol udp \
    profiles add { udp } \
    pool pool_horizon_cs_8443 \
    persist replace-all-with { persist_horizon_src } \
    source-address-translation { type automap }
```

Notes:

- The 8443 virtuals are deliberately **SSL pass-through** (no client-ssl profile): BSG terminates Blast TLS itself, and the persistence record — not SNI/HTTP — pins the client to the right CS.
- `match-across-services` + `match-across-virtuals` on `persist_horizon_src` (defined in the common base) is what makes this work. Without it, Blast can land on a CS that did not broker the session and the connection fails.
- Use a **separate FQDN/VIP** (`desktop.example.com` / `192.0.2.20`) for this variant so it can coexist with variants B/C on the same BIG-IP.

## Validation

1. From a zero client, point the broker address to `desktop.example.com`. The native Omnissa login must appear unchanged.
2. Log in, launch a desktop, verify Blast over UDP 8443 (client stats / Horizon Performance Tracker).
3. `tmsh show ltm persistence persist-records` — confirm 443 and 8443 entries reference the same pool member.
4. Disable one CS pool member; new sessions must broker via the surviving CS.
