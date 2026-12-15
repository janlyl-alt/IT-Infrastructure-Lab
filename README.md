# IT-Infrastructure-Lab

Personal lab work from my IT Infrastructure / System Administration OJT preparation. Everything here is self-built and self-documented on my own VMware Workstation Pro homelab — not production work or professional work experience.

## Lab overview

[lab-environment.md](./lab-environment.md) — the full network topology: a pfSense-routed network (VMnet3) with an Ubuntu Server and a Windows Server, built and run on one physical machine.

## Incidents

- [INC-001-dns-lookup-timeout.md](./incidents/INC-001-dns-lookup-timeout.md) — diagnosed an intermittent DNS resolution fault on the Ubuntu Server

## Changes

- [CHG-001-remove-stale-dns.md](./changes/CHG-001-remove-stale-dns.md) — the change that resolved it, with backup, verification, and rollback plan

## In progress

- Active Directory Domain Services on the Windows Server: role installed, domain promotion not yet done
- A second troubleshooting case: why the host machine can't ping its own lab network adapter

Entries get added here only once they're done and verified — nothing goes in before it's real.
