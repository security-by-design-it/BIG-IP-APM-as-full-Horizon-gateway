# 06 — Testing, migration from UAG, and rollback

## 1. Test matrix

| # | Test | Variant | Expected result |
|---|------|---------|-----------------|
| 1 | Zero client login via native Omnissa prompt | A | Login on CS, Blast via BSG, session pinned to brokering CS |
| 2 | Browser login → HTML Access desktop | B/C | APM/Entra auth, SSO, Blast via 443/8443 |
| 3 | Horizon Client login → desktop | B/C | Native prompt (B) or embedded Entra flow (C), Blast **UDP 8443** (BEAT) |
| 4 | UDP 8443 blocked at client side | A/B/C | Transparent fallback to Blast TCP |
| 5 | Wrong password / non-entitled group | B/C | Clean denial, logged in `/var/log/apm` |
| 6 | MFA / Conditional Access enforced | B (RADIUS) / C (Entra) | Second factor required |
| 7 | Desktop disconnect → reconnect | all | Session resumes; C: True SSO re-issues cert, no password prompt |
| 8 | CS service stopped | all | Monitor marks member down ≤ ~30s, new logins on surviving CS |
| 9 | BIG-IP failover | all | Standby takes over; clients reconnect automatically |
| 10 | Session idle/max timeout | B/C | Matches configured APM values |
| 11 | Certificate chain check (`openssl s_client`) | all | Full chain, TLS 1.2/1.3 only |

Useful commands during testing:

```bash
tail -f /var/log/apm                       # access policy execution
tmsh show apm access-info                  # active session count / CCU usage
tmsh show ltm persistence persist-records  # variant A: 443/8443 pinned to same CS
tmsh show ltm pool pool_horizon_cs_443 members
```

## 2. Pilot

- Publish each variant on its own pilot FQDN (`horizon-new.example.com`, `desktop-new.example.com`) while production stays on the UAGs.
- Pilot group: 10–25 users per variant, minimum one week, explicitly including home/4G/hotel networks (this is where the UDP→TCP fallback and BEAT prove themselves).
- Exit criteria: all matrix tests green, no unexplained APM denials, helpdesk ticket volume flat.

## 3. Cutover (per variant / FQDN)

1. Lower the DNS TTL of the production FQDN to 300s at least 24h in advance.
2. In a maintenance window, switch the public DNS record from the UAG VIP to the BIG-IP VIP.
3. Variants B/C only: disable Secure Tunnel/BSG on the Connection Servers **in the same window** (if the UAGs pointed at the same CS group, this must be coordinated — UAGs perform their own gateway function, so it is usually cleanest to migrate per CS group or accept that the UAG path ends at cutover).
4. Hypercare for one week: daily review of `/var/log/apm`, pool statistics, CCU peak vs license, service-desk tickets.

## 4. Rollback

- DNS back to the UAG VIP (minutes, thanks to the low TTL).
- Variants B/C: re-enable Secure Tunnel/BSG on the CS group if it was disabled.
- Keep the UAGs powered but idle for at least two weeks after cutover before decommissioning.

## 5. Decommissioning & handover

- Power off UAGs, remove after sign-off; clean up UAG firewall rules and DNS leftovers.
- Export the as-built config for the repo/runbook:

```bash
tmsh save sys config
tmsh list ltm virtual    > asbuilt-virtuals.txt
tmsh list ltm pool       > asbuilt-pools.txt
tmsh list apm profile    > asbuilt-apm-profiles.txt
tmsh list apm aaa        > asbuilt-aaa.txt   # scrub secrets before committing!
```

- Add certificate expiry, pool member status and APM CCU usage to the monitoring platform.
- Hand over: failover procedure, certificate renewal procedure, and the VPE export (screenshots or `ng_export`) of each access policy.
