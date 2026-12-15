# CHG-001: Remove stale DNS server from systemd-resolved

**Type:** Lab simulation (not workplace experience)
**Status:** Completed
**Executed:** 2026-11-01, started 05:17 PHT (UTC+8)
**Approval:** Lab mentor (simulated)
**System:** Ubuntu VM, `/etc/systemd/resolved.conf`

## Purpose
Stop DNS lookups from depending on an unreachable server (192.168.172.5).

## Change
Commented out `DNS=192.168.172.5` and `Domains=cplab.com` with `#`, then ran `sudo systemctl restart systemd-resolved`.
Commenting was chosen over deleting so the original lines stay visible and easy to restore.

## Backup
- File copy: `/etc/systemd/resolved.conf.bak-20261101` (made with `cp -p`; same size and timestamp as the original)
- VMware snapshot `pre-CHG-001`: taken 

## Impact and risk
Risk: Low. The change does not touch the domain join, the server was already unreachable, and rollback is one file copy.
The VM is a member of `cplab.com`, so names inside that domain will not resolve. They already did not, because the domain controller does not answer.
DNS paused for a few seconds during the restart.

## Verification (actual results)
- Active lines in the file: only `[Resolve]`
- `resolvectl status`: Global section lists no DNS server and no ` cplab.com`; `ens33` still lists 192.168.2.1
- `nslookup example.org` returned addresses with no error
- 'diff /etc/systemd/resolved.conf /etc/systemd/resolved.conf.bak20261101' returned the difference between the resolved.conf and the backup which have #.
## Limits
- The "before" test did not reproduce the timeout (0.321 s, no error), so no measured speed improvement is claimed.
- The rollback has not been tested yet.

## Rollback
1. `sudo cp -p /etc/systemd/resolved.conf.bak-20261101 /etc/systemd/resolved.conf`
2. `sudo systemctl restart systemd-resolved`
3. `resolvectl status` should list 192.168.172.5 again
