# INC-001: DNS lookups time out before succeeding

**Type:** Lab simulation
**Severity:** P3 (partial problem, working fallback)
**Detected:** 2026-10-27 22:28 PHT
**Status:** Resolved by CHG-001 on 2026-11-01

## Summary
Some DNS lookups on the Ubuntu VM waited for a timeout before succeeding.

## Symptoms and detection
During a start-of-day check, `nslookup example.com` printed `communications error to 127.0.0.53#53: timed out`, then returned addresses.

## Investigation
1. `resolvectl status` listed two DNS servers: 192.168.2.1 (pfSense, on ens33) and 192.168.172.5 (Global, for `cplab.com`).
2. `ping 192.168.172.5` had 100% loss. This alone does not prove the server is down, because ping can be blocked.
3. `nslookup example.com 192.168.172.5` timed out three times. The same query to 192.168.2.1 returned addresses.
4. `/etc/systemd/resolved.conf` contained `DNS=192.168.172.5` and `Domains=cplab.com`.
5. `realm list` showed the VM is a member of `cplab.com`.

## Cause
A stale setting from an earlier lab activity (the file was last changed 2026-10-21 22:35). The domain controller runs on a groupmate's machine, outside this lab.

## Resolution and verification
See CHG-001. After the change, `resolvectl status` no longer lists 192.168.172.5, and lookups succeed through pfSense.

## Lessons
- A failed ping does not prove a server is down. Test the actual service.
- A "before" measurement should reproduce the symptom, or no improvement should be claimed.
