# homelab-docs

Production-style runbooks for a multi-site homelab: Proxmox across two sites,
ZFS storage on TrueNAS SCALE, OPNsense edge routing over XGS-PON fiber, verified
off-site backups, and a containerized service stack.

**Start with the featured projects at [greenbean.org](https://greenbean.org)** —
this repo is the full catalog.

These are working documents, not tutorials. Each one records what was actually
built, why the approach was chosen, what broke along the way, and how to rebuild
it from nothing.

---

## Runbooks

### System Automation
| Doc | Covers |
| --- | --- |
| [homelab-automation](https://github.com/greenbeanorg/homelab-automation) (separate repo) | The code behind many of these runbooks: Ansible for DNS, firewall policy and patching, the Prometheus/Grafana stack, backups, Kea DHCP HA, and a Terraform + Ansible build of a k3s cluster running a small web app |
| [ROLLING-PATCH-CANARY-2026-12.md](ROLLING-PATCH-CANARY-2026-12.md) | Rolling OS patches behind HAProxy with Ansible: one canary, then growing batches, with a load-balancer drain and a health check per server. Tested by breaking the canary on purpose: the run stopped at one server with 0 of 453 requests failed, and a pre-check then cut detection from 36 s to 2.5 s |
| [TERRAFORM-PROXMOX-FIRST-APPLY-2026-09.md](./TERRAFORM-PROXMOX-FIRST-APPLY-2026-09.md) | First Terraform + Proxmox LXC provisioning pass from dority; covers cert/hostname drift and API token permission scoping gotchas |
| [LAB-POWER-CYCLE-ANSIBLE-2026-12.md](LAB-POWER-CYCLE-ANSIBLE-2026-12.md) | Ansible playbooks that power a nested Proxmox HA lab off and on in dependency order, with quorum and NFS checks. Measured at 1 m 06 s down and 2 m 43 s up |

### System Troubleshooting
| Doc | Covers |
| --- | --- |
| [SWEARENGEN-MCE-RAS-2026-09.md](SWEARENGEN-MCE-RAS-2026-09.md) | Swearengen Memory / MCE / RAS Investigation — 2026-09
| [TRUENAS-NETDATA-NUT-REMOTE-UPS-2026-09.md](TRUENAS-NETDATA-NUT-REMOTE-UPS-2026-09.md) | Netdata’s nut_ups collector was failing against the remote NUT server. Disabled the redundant collector and used Netdata’s working nut collector with the remote UPS endpoint configured directly.
| [PIHOLE-KUMA-AUTH-OUTAGE.md](PIHOLE-KUMA-AUTH-OUTAGE.md) | Pi-hole v6 session-auth outage — root cause, Push monitor migration, session-leak fix |
| [SWEARENGEN-VMBR0-INTRA-BRIDGE-FORWARDING-BUG-2026-09.md](SWEARENGEN-VMBR0-INTRA-BRIDGE-FORWARDING-BUG-2026-09.md) | Resolved — and a correction. Same-host VM-to-VM TCP failure originally diagnosed as a kernel/QEMU bridge bug; actual cause was a guest configured with a /32 prefix, sending all replies via the gateway. Documents why ping worked while TCP did not, why a dual-tap capture cannot distinguish "dropped by the bridge" from "forwarded elsewhere", and why the routing workaround succeeded for the wrong reason. |
| [SWEARENGEN-USB-CONTROLLER-HANG-2026-09.md](SWEARENGEN-USB-CONTROLLER-HANG-2026-09.md) | **Resolved.** Root-cause runbook for a full hypervisor hang on swearengen (i5-10600K/48GB, primary Proxmox host) traced to a wedged USB controller shared between the UPS and other USB peripherals. Fix was moving the UPS off swearengen entirely — see UPS.md. Watchdog section corrected 2026-12-04 — see PVE-HARDWARE-WATCHDOG.md.
| [PVE-HARDWARE-WATCHDOG.md](PVE-HARDWARE-WATCHDOG.md) | Moving the Proxmox hosts from softdog to the Intel iTCO hardware watchdog. Triggered by a silent hard lockup on garrett. Covers why softdog can't recover a hard lockup, PVE's watchdog-mux running with or without HA, the module blacklist, a missing trailing newline that silently voided the config, and a systemd RuntimeWatchdogSec setting that had been locking watchdog-mux out on swearengen for a month. Done on two hosts; `wu` was rebuilt since and is next |

### Monitoring
| Doc | Covers |
| --- | --- |
| [MONITORING.md](MONITORING.md) | Prometheus/Alertmanager/Grafana for 21 hosts: targets generated from the Ansible inventories, alerts for DNS, UPSes, temperatures, disks and backups, SERVERS→MGMT segmentation, Watchdog dead-man's switch |
| [UPTIME-KUMA.md](UPTIME-KUMA.md) | Declarative availability monitoring — monitors defined in YAML and reconciled into Uptime Kuma by a Python script, so the monitor set is version-controlled rather than click-configured |

### Networking
| Doc | Covers |
| --- | --- |
| [VLAN-SEGMENTATION.md](VLAN-SEGMENTATION.md) | Migration of greenbean.org from a flat 10.x.x.N/24 to a segmented VLAN network on 10.79.x.x. Covers the CRS310, a new TL-SG108E access switch, OPNsense, both Proxmox hosts, and the EAP610 AP.
| [DNS.md](DNS.md) | Redundant Pi-hole resolvers in separate failure domains, advertised by Kea DHCPv4 option 6 — address-space layout, Teleporter parity, the static-host audit procedure, and the failure modes DHCP resolver lists actually have |
| [AUTHORITATIVE-DNS.md](https://github.com/greenbeanorg/homelab-docs/blob/main/AUTHORITATIVE-DNS.md) | PowerDNS primary and BIND secondary for internal names behind the Pi-holes: built by Ansible, TSIG transfers, records from the inventories, failure-tested failover, direct probes, tested backups |
| [DNS-ENFORCEMENT.md](DNS-ENFORCEMENT.md) | Forcing all client DNS through the Pi-holes with an Ansible role over the OPNsense API: redirect plain DNS, block DNS over TLS and HTTPS, read back what the firewall stored, test with live traffic, and back out on failure. Includes the API that answered "saved" while dropping a field |
| [ROUTER-HOST-REBUILD-2026-12.md](ROUTER-HOST-REBUILD-2026-12.md) | Rebuilding the Proxmox host under the live OPNsense router with a rehearsed cutover: the new NVMe built and tested in advance inside a VM through PCI passthrough, the live router cloned and test-booted in isolation, a self-checking cutover script, and an untouched rollback drive. Planned at 1 to 2 hours, done in 6.5 minutes |
| [ODROID-XU4.md](ODROID-XU4.md) | Rebuilding the DNS host off an orphaned Hardkernel vendor kernel onto maintained Armbian — why a release upgrade was rejected, U-Boot's fixed-filename boot flow, and the eMMC reflash with a rollback path |
| [PIHOLE-DOCKER.md](PIHOLE-DOCKER.md) | First-build procedure for the primary Pi-hole container on bare Armbian — freeing :53 from systemd-resolved, armhf image constraints, compose layout, and the initial Teleporter import |
| [UNBOUND.md](UNBOUND.md) | Per-host recursive, DNSSEC-validating resolver replacing Quad9 as upstream on both Pi-holes — install, validation, cutover, and rollback |
| [WIREGUARD.md](WIREGUARD.md) | Multi-site overlay network — hub-and-spoke WireGuard through a cloud instance so neither residential endpoint needs inbound reachability, with subnet routing to a second site and full-tunnel roaming clients |

### Storage
| Doc | Covers |
| --- | --- |
| [RESTIC-BACKUP.md](RESTIC-BACKUP.md) | Restic off-site backup
| [RESTIC-KK1-DISK-FULL-2026-12.md](RESTIC-KK1-DISK-FULL-2026-12.md) | **Resolved.** A temporary scratch directory inside the backup source filled the off-site repo host. Covers why the nightly job couldn't recover by itself (prune only runs after a successful backup), removing data from one snapshot with `restic rewrite`, reclaiming 93.5 GiB with a low-space `prune`, and the exclusion and lock-handling changes made afterwards
| [NVME-HEALTH-CHECK.md](NVME-HEALTH-CHECK.md) | A script to briefly check the health of proxmox hosts nvme drives
| [TRUENAS.md](TRUENAS.md) | 30 TB storage migration — mdadm RAID5 → TrueNAS SCALE / ZFS RAIDZ1, with PCIe SATA controller passthrough, pool and dataset design, and dual SMB/NFS shares under a unified identity |
| [SMART-DOCTOR.md](SMART-DOCTOR.md) | Using smartmontools to establish a base health for the 4 x 10TB NAS drives.
| [TRUENAS-UPS-REPORTING.md](TRUENAS-UPS-REPORTING.md) | Why the TrueNAS reporting page stays blank when NUT runs in netclient mode (NAS-132924) — the charts.d module that assumes a local `upsd`, a config override that fixes it without touching the immutable rootfs, and an init script to survive OS upgrades |
| [UPS.md](UPS.md) | Three UPSes on two small NUT servers (a Pi 2B and an ODROID-C5), with ordered shutdowns for every Proxmox host, the NAS and the primary Pi-hole |
| [PROXMOX-THIN-POOL-DISCARD-2026-12.md](PROXMOX-THIN-POOL-DISCARD-2026-12.md) | Why a router VM using 8 GB took up 114 GB of a Proxmox thin pool, and the disk option plus trim that took it from 89% to 8.9%, with a script to find the same problem on every host |

### Labs
| Doc | Covers |
| --- | --- |
| [CEPH-LAB-FOUNDATION.md](CEPH-LAB-FOUNDATION.md) | A three-node Ceph cluster on Proxmox VMs, built with `cephadm`: three monitors, one OSD per host, and quorum tested by hard-stopping a node. Covers a bootstrap failure caused by the virtual CPU type and a Ceph health warning that turned out to be a time server that never answered. OSD failure and recovery are still to come |
| [KEA-DHCP-LAB.md](KEA-DHCP-LAB.md) | ISP-style relayed DHCPv4 — a central Kea 3.0 LTS server on Rocky Linux 9 (SELinux enforcing, firewalld) that never serves its own link, reached only through an OPNsense relay adding giaddr and option 82. Circuit-id reservations, PostgreSQL lease backend, the Kea HTTP API with `lease_cmds` / `stat_cmds`, and a `perfdhcp` load test that found saturation at ~2,700 leases/s and proved the limit was CPU, not queue depth — plus an honest write-up of the outage a passing config test caused |
| [KEA-MCP-SERVER.md](KEA-MCP-SERVER.md) | A read-only MCP server that lets an AI assistant query the Kea lab — Python on the official MCP SDK 2.x, used from Claude Code over stdio, with three tools: lease lookup that decodes option 82 circuit-id and remote-id from the lease's stored relay info, pool utilization that reports the out-of-pool-reservation caveat alongside the numbers, and service health. Open-source Kea cannot authorize individual API commands, so read-only is enforced by a five-command allowlist in code, a firewalld zone that admits one host to the API, and a JSON-lines audit log of every call — plus the firewalld source-binding precedence problem that blocked SSH on the way in |
| [KEA-DHCP-HA.md](KEA-DHCP-HA.md) | Hot-standby Kea DHCPv4 pair: clone, HA config, relay to both peers, scripted failover test with measured timings |
| [VSPHERE-NESTED-LAB.md](VSPHERE-NESTED-LAB.md) | A two-host vSphere 8 cluster nested on Proxmox, evaluation mode only — virtual hardware ESXi actually has drivers for, one CPU model across Comet Lake and Kaby Lake hosts so vMotion works without EVC, VCSA deployed by the CLI installer from a JSON template with prompted passwords, inventory and a distributed switch built with `govc`. Shared-nothing vMotion, then an NFSv3 datastore from a disposable Rocky Linux server and shared-storage vMotion at zero packet loss; vSphere HA tested by hard-stopping a host — failure detected in 18 s, VM restarted on the survivor, with NFSv3 lock expiry traced as most of the restart time. Templates and linked clones, a cold VMware → Proxmox migration with the native ESXi importer, and the nested limits that don't move: an XSAVE guest panic that can't be fixed one layer down, and no EVC mode on nested hosts |
| [PROXMOX-HA-NESTED-LAB-2026-12.md](PROXMOX-HA-NESTED-LAB-2026-12.md) | A nested Proxmox HA cluster, built and then broken on purpose: shared NFS storage, watchdog fencing, and a move from three nodes to two plus a QDevice. A killed node cost a VM about 2 m 30 s, or 3 m 16 s when that node was also the HA master, with the logs showing where the time went |
| [VMWARE-TO-PROXMOX-ROCKY-2026-12.md](VMWARE-TO-PROXMOX-ROCKY-2026-12.md) | Moving a Rocky Linux 9 VM from ESXi to Proxmox by hand: disk copy and import with timings, an initramfs with no virtio driver, recovery through the rescue entry, a network profile tied to the old interface name, and how to prevent both before the move |
| [TRIXIE-PVE8-TO-PVE9-UPGRADE-2026-12.md](TRIXIE-PVE8-TO-PVE9-UPGRADE-2026-12.md) | A desktop PC turned standalone Proxmox host, installed on the end-of-life 8.4 on purpose and upgraded in place to 9.3.1 — bringing 8.4 current first, CPU microcode from `non-free-firmware`, a `pve8to9` FAIL on the systemd-boot meta-package fixed only after confirming the machine boots through shim and GRUB, Trixie repos in deb822 `.sources` format with per-repo `Signed-By`, and a 599-package upgrade in 3 m 56 s. Includes an honest write-up of a chrony `Type=notify` failure between the upgrade and the reboot: three causes ruled out, one left unproven, resolved by the reboot |

### Design proposals
| Doc | Covers |
| --- | --- |
| [PVE-CLUSTER-DESIGN-2026-10.md](PVE-CLUSTER-DESIGN-2026-10.md) | **Not built.** Joining three standalone Proxmox hosts into a cluster: where the third vote comes from, why the router stays out of HA, why local ZFS replication was chosen over Ceph and NFS, and a phased plan with backups first |

### Additional projects
| Doc | Covers |
| --- | --- |
| [NETBOX.md](NETBOX.md) | NetBox, PostgreSQL, and Valkey through Docker Compose.
| [NETBOX-INVENTORY.md](NETBOX-INVENTORY.md) | Netbox python inventory script fed by a simple yaml
| [Plex VM → LXC + GPU Passthrough](PLEX-LXC-GPU-MIGRATION.md) | Migrating Plex from a VM to an LXC with Intel QuickSync hardware transcoding — BIOS iGPU gotchas, multi-GPU device confusion, LXC/NFS limitations, and a corrupted-database recovery
| [CPU-GOVERNOR-POWERSAVE.md](CPU-GOVERNOR-POWERSAVE.md) | CPU Governor: Enforcing powersave Across Proxmox Hosts

---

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

