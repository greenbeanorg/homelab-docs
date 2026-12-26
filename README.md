# homelab-docs

Runbooks for a multi-site homelab, written the way I'd want them if someone else
had to take over at 2am. Each one records what was built, why, what broke, and
how to rebuild it.

**Portfolio: [greenbean.org](https://greenbean.org)** · **Code: [homelab-automation](https://github.com/greenbeanorg/homelab-automation)**

## Start here

| Project | What happened |
| --- | --- |
| **[Router host rebuild](ROUTER-HOST-REBUILD-2026-12.md)** | New drive, fresh install and a RAM swap under the live router. Planned at 1 to 2 hours, done in 6.5 minutes |
| **[Internal DNS](AUTHORITATIVE-DNS.md)** | Losing one of two nameservers broke lookups in testing. After the fix, 69 of 69 were answered |
| **[Rolling patches](ROLLING-PATCH-CANARY-2026-12.md)** (lab) | The first server was broken on purpose. The run stopped there, with 0 of 453 requests failed |
| **[The "bridge bug" that wasn't](SWEARENGEN-VMBR0-INTRA-BRIDGE-FORWARDING-BUG-2026-09.md)** | A wrong diagnosis, how it was caught, and the real cause |
| **[Storage migration](TRUENAS.md)** and **[backups](RESTIC-BACKUP.md)** | An mdadm RAID5 array replaced with ZFS RAIDZ1 (4 × 10 TB). Important data is backed up off-site, with scheduled verification |
| **[vSphere HA](VSPHERE-NESTED-LAB.md)** (lab) | A host was hard-stopped. The failure was detected in 18 s and the VM restarted on the other host |

---

## All runbooks

### Automation

| Runbook | What it covers |
| --- | --- |
| [ROLLING-PATCH-CANARY-2026-12](ROLLING-PATCH-CANARY-2026-12.md) | Rolling patches behind HAProxy with a canary, tested by breaking the canary on purpose |
| [LAB-POWER-CYCLE-ANSIBLE-2026-12](LAB-POWER-CYCLE-ANSIBLE-2026-12.md) | Powering a nested HA lab off and on in dependency order, with quorum and storage checks |
| [TERRAFORM-PROXMOX-FIRST-APPLY-2026-09](TERRAFORM-PROXMOX-FIRST-APPLY-2026-09.md) | First Terraform run against Proxmox: certificate, hostname and API token permission problems |

### Networking and DNS

| Runbook | What it covers |
| --- | --- |
| [ROUTER-HOST-REBUILD-2026-12](ROUTER-HOST-REBUILD-2026-12.md) | Rebuilding the host under the live router with a rehearsed cutover and a 6.5-minute outage |
| [AUTHORITATIVE-DNS](AUTHORITATIVE-DNS.md) | PowerDNS and BIND for internal names: built by Ansible, failure-tested, with tested restores |
| [DNS-ENFORCEMENT](DNS-ENFORCEMENT.md) | Forcing all DNS through the Pi-holes with the OPNsense API, live tests and automatic back-out |
| [DNS](DNS.md) | The two Pi-holes, how clients reach them, and how DHCP resolver lists really fail |
| [UNBOUND](UNBOUND.md) | A validating recursive resolver on each Pi-hole, replacing Quad9 |
| [PIHOLE-DOCKER](PIHOLE-DOCKER.md) | First build of the primary Pi-hole in Docker on Armbian |
| [ODROID-XU4](ODROID-XU4.md) | Moving the DNS host from an abandoned vendor kernel to maintained Armbian |
| [VLAN-SEGMENTATION](VLAN-SEGMENTATION.md) | Splitting a flat network into VLANs across the switches, router, hypervisors and Wi-Fi |
| [WIREGUARD](WIREGUARD.md) | Hub-and-spoke VPN between two sites through a cloud host, with no inbound ports at home |

### Storage and backups

| Runbook | What it covers |
| --- | --- |
| [TRUENAS](TRUENAS.md) | Replacing an mdadm RAID5 array with ZFS on TrueNAS SCALE |
| [RESTIC-BACKUP](RESTIC-BACKUP.md) | Off-site backups to a cloud host over WireGuard, with a tested restore and phone alerts |
| [RESTIC-KK1-DISK-FULL-2026-12](RESTIC-KK1-DISK-FULL-2026-12.md) | **Resolved.** A scratch directory filled the backup host; 93.5 GiB reclaimed and the cause fixed |
| [PROXMOX-THIN-POOL-DISCARD-2026-12](PROXMOX-THIN-POOL-DISCARD-2026-12.md) | Why an 8 GB router VM took up 114 GB, and the fix that cut the pool from 89% to 8.9% |
| [SMART-DOCTOR](SMART-DOCTOR.md) | Baseline health checks for the NAS drives |
| [NVME-HEALTH-CHECK](NVME-HEALTH-CHECK.md) | A short health report for the Proxmox hosts' NVMe drives |

### Monitoring and power

| Runbook | What it covers |
| --- | --- |
| [MONITORING](MONITORING.md) | Prometheus, Alertmanager and Grafana, with generated targets and an alert if alerting itself stops |
| [UPTIME-KUMA](UPTIME-KUMA.md) | Uptime Kuma monitors defined in YAML and synced by a script |
| [UPS](UPS.md) | Three UPSes, two NUT servers, and shutdown in the right order |
| [TRUENAS-UPS-REPORTING](TRUENAS-UPS-REPORTING.md) | Fixing the blank TrueNAS UPS page when the UPS is on another host |
| [TRUENAS-NETDATA-NUT-REMOTE-UPS-2026-09](TRUENAS-NETDATA-NUT-REMOTE-UPS-2026-09.md) | Pointing Netdata's UPS collector at a remote NUT server |

### Troubleshooting

| Runbook | What it covers |
| --- | --- |
| [VM-OR-HYPERVISOR-2026-12](VM-OR-HYPERVISOR-2026-12.md) | A slow VM on a healthy-looking host: finding CPU contention and a forgotten disk limit (lab) |
| [SWITCH-LINK-FAULTS-2026-11](SWITCH-LINK-FAULTS-2026-11.md) | **Resolved.** One in five frames from the internet arriving corrupt, traced to a single switch port |
| [SWEARENGEN-VMBR0-INTRA-BRIDGE-FORWARDING-BUG-2026-09](SWEARENGEN-VMBR0-INTRA-BRIDGE-FORWARDING-BUG-2026-09.md) | **Resolved, and a correction.** A "bridge bug" that was really a guest with a /32 prefix |
| [SWEARENGEN-USB-CONTROLLER-HANG-2026-09](SWEARENGEN-USB-CONTROLLER-HANG-2026-09.md) | **Resolved.** A full hypervisor hang traced to a USB controller shared with the UPS |
| [PVE-HARDWARE-WATCHDOG](PVE-HARDWARE-WATCHDOG.md) | Moving hosts to a hardware watchdog after a silent lockup. Done on two hosts; `wu` is next |
| [SWEARENGEN-MCE-RAS-2026-09](SWEARENGEN-MCE-RAS-2026-09.md) | **Open.** Investigating corrected CPU errors on the main Proxmox host |
| [PIHOLE-KUMA-AUTH-OUTAGE](PIHOLE-KUMA-AUTH-OUTAGE.md) | A monitoring check that used up Pi-hole's API sessions, and its replacement |

### Virtualization and labs

| Runbook | What it covers |
| --- | --- |
| [VSPHERE-NESTED-LAB](VSPHERE-NESTED-LAB.md) | Two-host vSphere 8 cluster: vMotion, HA failure test, and migration to Proxmox |
| [PROXMOX-HA-NESTED-LAB-2026-12](PROXMOX-HA-NESTED-LAB-2026-12.md) | Proxmox HA cluster broken on purpose, with failover timed from the logs |
| [VMWARE-TO-PROXMOX-ROCKY-2026-12](VMWARE-TO-PROXMOX-ROCKY-2026-12.md) | Moving a Rocky Linux VM from ESXi by hand, including the boot failure and recovery |
| [TRIXIE-PVE8-TO-PVE9-UPGRADE-2026-12](TRIXIE-PVE8-TO-PVE9-UPGRADE-2026-12.md) | In-place Proxmox 8.4 to 9.3 upgrade |
| [KEA-DHCP-HA](KEA-DHCP-HA.md) | Hot-standby DHCP pair with a scripted, timed failover test |
| [KEA-DHCP-LAB](KEA-DHCP-LAB.md) | ISP-style relayed DHCP with option 82, load-tested to about 2,700 leases/s |
| [KEA-MCP-SERVER](KEA-MCP-SERVER.md) | A read-only server that lets an AI assistant query the DHCP lab, with an allowlist and audit log |
| [CEPH-LAB-FOUNDATION](CEPH-LAB-FOUNDATION.md) | Three-node Ceph cluster with quorum tested. Disk failure and recovery are still to come |
| [PVE-CLUSTER-DESIGN-2026-10](PVE-CLUSTER-DESIGN-2026-10.md) | **Not built.** Design for clustering the standalone Proxmox hosts |

### Other

| Runbook | What it covers |
| --- | --- |
| [PLEX-LXC-GPU-MIGRATION](PLEX-LXC-GPU-MIGRATION.md) | Moving Plex from a VM to a container with GPU transcoding |
| [NETBOX](NETBOX.md) | A record of addresses, hardware, guests and cables, compared with the live network every day |
| [XWIKI-RHEL10](XWIKI-RHEL10.md) | The internal wiki on RHEL 10: Tomcat, PostgreSQL and nginx with SELinux enforcing, and a tested restore |
| [WIKI-REBUILD-2026-12](WIKI-REBUILD-2026-12.md) | Design for rebuilding the wiki server from Git and a backup, with recovery targets set before the test |
| [CPU-GOVERNOR-POWERSAVE](CPU-GOVERNOR-POWERSAVE.md) | Keeping the CPU governor on `powersave` across the Proxmox hosts |

---

## How these are written

I use Claude heavily as a pair-programming, debugging and writing assistant, and
it drafts most of these documents. I decide what to build, run it on my own
hosts, test it, break it on purpose, and commit the result. The timings and test
results come from those runs.

## Conventions

Every doc follows the same shape: a summary block up top, numbered sections, a
"known limitations" or "caveats" section where the honest tradeoffs go, and a
**Quick reference** table at the end for the things you actually look up at 2am.

Sanitization is enforced by a pre-commit hook rather than by memory:

| Rule |
| --- |
| Internal RFC1918 addresses are published as-is — the plan is `10.79.<VLAN>.0/24`, so the third octet is the VLAN |
| Public IPs, WAN / ISP / ONT details never committed |
| Secrets referenced as `${VAR}` or `<placeholder>`, never literals |
| MAC addresses never committed |

Some older runbooks still use the masked form (`10.x.x.N`).

The hook lives at [`scripts/pre-commit`](scripts/pre-commit) and blocks commits
containing hardcoded credentials, private keys, tokens, MAC addresses, or staged
`.env` files. Private addresses are allowed in this repo by
[`.sanitizerc`](.sanitizerc) (`ALLOW_PRIVATE_IPS=1`); public-IP and ISP hygiene
is by review, not by the hook. Install it after cloning — git hooks aren't
carried by a clone:

```bash
cp scripts/pre-commit .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit
```

