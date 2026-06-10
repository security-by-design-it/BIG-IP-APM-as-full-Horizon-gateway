# 02 — Common base configuration (all variants)

All objects below are created manually with `tmsh` (or the equivalent GUI screens). They are shared by all three variants.

## 1. Nodes

```bash
tmsh create ltm node cs01 address 10.10.20.11 description "Horizon Connection Server 1"
tmsh create ltm node cs02 address 10.10.20.12 description "Horizon Connection Server 2"
```

## 2. Broker-aware health monitor

A plain TCP-443 check keeps a Connection Server "up" even when the broker service is dead. Use an HTTPS monitor that exercises the web stack:

```bash
tmsh create ltm monitor https mon_horizon_cs \
    defaults-from https \
    send "GET /favicon.ico HTTP/1.1\r\nHost: horizon.example.com\r\nConnection: Close\r\n\r\n" \
    recv "HTTP/1.1 200" \
    interval 10 timeout 31
```

> Stricter option: probe `GET /broker/xml` and match on the XML response of the broker itself. Validate the expected receive string against your Horizon version first (`curl -k https://10.10.20.11/broker/xml`).

## 3. Pools

```bash
# XML-API / web traffic to the Connection Servers (all variants)
tmsh create ltm pool pool_horizon_cs_443 \
    members add { cs01:443 cs02:443 } \
    monitor mon_horizon_cs \
    load-balancing-mode least-connections-member

# Blast Secure Gateway on the CS — VARIANT A ONLY
tmsh create ltm pool pool_horizon_cs_8443 \
    members add { cs01:8443 cs02:8443 } \
    monitor tcp \
    load-balancing-mode least-connections-member
```

## 4. Persistence

The Horizon logon flow must stick to one Connection Server, and in variant A the Blast 8443 connection must land on the **same** CS as the 443 XML session. Hence `match-across-services` and `match-across-virtuals`:

```bash
tmsh create ltm persistence source-addr persist_horizon_src \
    defaults-from source_addr \
    timeout 3600 \
    match-across-services enabled \
    match-across-virtuals enabled
```

Align the timeout with (or above) your Horizon session timeout.

## 5. SSL profiles

```bash
# Client-side: public cert, modern TLS only
tmsh create ltm profile client-ssl cssl_horizon \
    defaults-from clientssl \
    cert-key-chain replace-all-with { horizon { cert horizon.example.com key horizon.example.com chain ca-bundle-horizon } } \
    options { dont-insert-empty-fragments no-tlsv1 no-tlsv1.1 no-sslv3 }

# Server-side: re-encrypt to the Connection Servers (no plain HTTP)
tmsh create ltm profile server-ssl sssl_horizon \
    defaults-from serverssl \
    server-name horizon.example.com
```

If you terminate multiple FQDNs (one per variant) on the same VIP, either use one certificate with SANs or create one client-ssl profile per FQDN with SNI (`server-name` + default profile).

## 6. HTTP profile

```bash
tmsh create ltm profile http http_horizon \
    defaults-from http \
    insert-xforwarded-for enabled
```

## 7. APM connectivity & VDI profiles (variants B/C)

The **VDI profile** is what makes APM speak the Horizon protocols (XML-API interception, Blast proxying). The **connectivity profile** is a prerequisite for the VDI profile.

```bash
tmsh create apm profile connectivity cp_horizon defaults-from connectivity
tmsh create apm profile vdi vdi_horizon defaults-from vdi
```

GUI equivalent: `Access → Connectivity/VPN → Connectivity → Profiles` and `Access → Connectivity/VPN → VDI/RDP → VDI Profiles`. The default VDI settings are correct for Blast; no per-protocol tuning is needed for a standard deployment.

## 8. SNAT

All examples use `source-address-translation { type automap }` on the virtual servers, so return traffic from Connection Servers and desktops flows back via the BIG-IP without routing changes. With > 6000 concurrent connections per backend, create a SNAT pool instead of automap to avoid ephemeral-port exhaustion.

## 9. High availability

Standard device-group HA (active/standby, config-sync, network failover). Verify:

```bash
tmsh show cm sync-status
tmsh run cm config-sync to-group <device-group>
```

After a failover, active Blast sessions reconnect automatically from the client side; document this expected behaviour for the service desk.

---

Continue with the variant you need:

- [03 — Variant A: native Horizon authentication (zero clients)](03-variant-a-native-auth.md)
- [04 — Variant B: APM authentication against AD](04-variant-b-apm-ad-auth.md)
- [05 — Variant C: Entra ID SAML](05-variant-c-entra-id-saml.md)
