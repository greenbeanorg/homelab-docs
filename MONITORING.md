# Monitoring — Prometheus, Alertmanager, Grafana

Fleet monitoring for the home site: metrics from every host, black-box probes of the
services people actually use, alerts to a phone, a dead-man's switch on the alerting
pipeline itself, and three dashboards. Built 2026-12-09/10, last revised 2026-12-24.

Config lives in [`greenbeanorg/homelab-automation`](https://github.com/greenbeanorg/homelab-automation):

| Path | What |
|---|---|
| `monitoring/` | Compose stack, Prometheus/Alertmanager/blackbox config, alert rules, Grafana provisioning |
| `monitoring/grafana/gen-homelab-overview.py` | Generator for the overview dashboard JSON |
| `monitoring/grafana/gen-fleet-dashboards.py` | Generator for the network and disk dashboards (§7.1) |
| `monitoring/gen-targets.py` | Generates the node_exporter target list from the inventories (§4.1) |
| `ansible/node-exporter/` | Inventory + playbook that rolls node_exporter out to the fleet |

---

## 1. Architecture

```
                          ┌──────────────────────── adams (10.79.20.112, VLAN 20) ───────────────────────┐
 node_exporter :9100 ───► │ Prometheus :9090 ──rules──► Alertmanager :9093 ──► alertmanager-ntfy ──► ntfy.sh ──► phone
 (22 hosts)               │      ▲   ▲   ▲                    │                                            │
 PVE API :8006 ─pve-exp──►│      │   │   │                    └── Watchdog ──► healthchecks.io ──► phone   │
 NUT (3 UPSes) ─nut-exp──►│      │   │   └── blackbox :9115 (HTTP / ICMP / DNS probes)                    │
                          │      └── Grafana :3000 (provisioned "Homelab Overview")                        │
                          └─────────────────────────────────────────────────────────────────────────────────┘
```

**Pull model.** Prometheus scrapes every target every 30 s. A failed scrape sets `up = 0`,
which means *scrape failing* — not necessarily *host down*. The exporter, a firewall rule or
the host itself can be the cause.

**Two views of health.** node_exporter answers "is the host healthy" (white-box); blackbox
probes answer "does the service work from where users sit" (black-box). Uptime Kuma on
`ellsworth` still runs alongside as an independent second opinion.

---

## 2. Host: `adams`

| Item | Value |
|---|---|
| VM | VMID 103 on `swearengen`, cloned from template 9001 (`debian13-cloud`) |
| Size | 2 vCPU (`cpu: host`), 4 GiB RAM, 32 GiB disk on `local-lvm` |
| Network | `vmbr0`, VLAN tag 20, static `10.79.20.112/24`, gw `10.79.20.1`, DNS `10.79.10.250` |
| OS | Debian 13, `docker.io` + `docker-compose` (v2), `qemu-guest-agent`, `prometheus-node-exporter` |
| Repo checkout | `~/homelab-automation` (clone of `master`; changes are made on `merrick` and pulled) |

Build (on `swearengen`):

```bash
qm clone 9001 103 --name adams --full --storage local-lvm
qm set 103 --memory 4096 --cores 2 --cpu host --agent 1 --net0 virtio,bridge=vmbr0,tag=20
qm resize 103 scsi0 32G
qm set 103 --ciuser aba --sshkeys /root/.ssh/authorized_keys \
  --ipconfig0 ip=10.79.20.112/24,gw=10.79.20.1 \
  --nameserver 10.79.10.250 --searchdomain greenbean.org
qm start 103
```

> The template's NIC is untagged — `--net0 ... tag=20` is what puts the VM on SERVERS.
> The template disk is 3 GiB; cloud-init grows the root filesystem to the resized disk on first boot.

---

## 3. The stack (`monitoring/docker-compose.yml`)

| Service | Image | Port | Purpose |
|---|---|---|---|
| prometheus | `prom/prometheus` | 9090 | Scrape, store (30 d retention), evaluate rules |
| alertmanager | `prom/alertmanager` | 9093 | Group, inhibit, silence, route |
| alertmanager-ntfy | `ghcr.io/alexbakker/alertmanager-ntfy` | internal only | Alertmanager webhook → ntfy |
| grafana | `grafana/grafana` | 3000 | Dashboards (provisioned from files) |
| blackbox | `prom/blackbox-exporter` | 9115 | HTTP / ICMP / DNS probes |
| pve-exporter | `prompve/prometheus-pve-exporter` | 9221 | Proxmox API → metrics |
| nut-exporter | `ghcr.io/druggeri/nut_exporter` | 9199 | UPS metrics from NUT on `pi2b` |

Every image is pinned by version and digest, and CI fails if one isn't. Pinning turned up
a stuck image: Grafana no longer updates `grafana/grafana-oss`, so `:latest` there had
stayed at 13.0.2 since June. The stack now runs 13.4.1 from `grafana/grafana`.

### Secrets (gitignored, created per host)

| File | Contents |
|---|---|
| `.env` | `GF_ADMIN_PASSWORD` |
| `pve.yml` | One module per Proxmox host with its API token (hosts are unclustered) |
| `alertmanager-ntfy/auth.yml` | The ntfy topic — on public ntfy.sh the topic name *is* the credential |
| `alertmanager/healthchecks-url` | healthchecks.io ping URL for the Watchdog (mode `0644`: Alertmanager runs non-root) |

Committed `*.example` files show the shape; the pre-commit hook enforces `<placeholder>`
values in them.

### Bring-up

```bash
cd ~/homelab-automation/monitoring
cp .env.example .env                                   # set Grafana admin password
cp alertmanager-ntfy/auth.yml.example alertmanager-ntfy/auth.yml   # set topic
read -rp "healthchecks ping URL: " HC && echo "$HC" > alertmanager/healthchecks-url && chmod 644 alertmanager/healthchecks-url
# pve.yml: see §4.2
docker compose up -d
```

---

## 4. What is scraped

### 4.1 node_exporter — 22 hosts

Targets are in `prometheus/targets/node.yml` (file service discovery — changes apply without a
reload). Each target sets `instance` to the hostname so dashboards and alerts read cleanly.

**The file is generated; don't edit it by hand.** `gen-targets.py` builds it from every host in
`ansible/node-exporter/inventory.yml`, plus hosts tagged `monitor: [node]` in
`dns/extra-hosts.yml` (those whose exporter was installed another way: OPNsense, TrueNAS, adams).
The same inventories feed DNS, so a new host is described once.

```bash
monitoring/gen-targets.py           # regenerate after changing an inventory
monitoring/gen-targets.py --check   # exit 1 with a diff if node.yml is stale
```

A pre-commit check runs `--check` and blocks a commit where the two disagree.

| Host | Address | OS / arch | Install method |
|---|---|---|---|
| swearengen, wu, dority, garrett | 10.79.10.5 / .10 / .20 / .25 | Proxmox (Debian) amd64 | Ansible, pinned upstream release |
| merrick, farnum, ellsworth | 10.79.20.80 / .110 / .111 | Debian, Debian, Fedora | Ansible |
| cochran | 10.79.20.113 | RHEL 10 | Ansible |
| adams | 10.79.20.112 | Debian | `apt install prometheus-node-exporter` |
| ns1, ns2 | 10.79.10.53 / .54 | Debian 13 LXC | Ansible |
| pi2b | 10.79.20.101 | Raspberry Pi OS armv7 | Ansible |
| odroidxu4, odroidc5 | 10.79.10.250 / .40 | ODROID boards (primary Pi-hole, office NUT server) | Ansible |
| kk1 | 10.99.0.1 (WireGuard) | Ubuntu arm64 (OCI) | Ansible |
| smith, langrishe, star, blazanov | 10.79.20.81–.84 | FreeBSD 15.1 (`role: skep`, not paged — §6.2) | Ansible → `pkg` |
| utter | 10.79.10.15 | OpenBSD | Ansible → `pkg_add` |
| opnsense | 10.79.10.1 | OPNsense 26.7 | `os-node_exporter` plugin |
| truenas | 10.79.20.20 | TrueNAS SCALE 25.10.7 | Custom app (`prom/node-exporter:v1.11.0`), see §4.5 |

**Version pinning.** Linux hosts get one upstream release (`ne_version` in `site.yml`,
currently 1.11.0 to match the FreeBSD/OPNsense packages) unpacked to
`/opt/node_exporter-<ver>` with `/usr/local/bin/node_exporter` symlinked to it. Upgrading the
fleet is a one-line change and one run; the previous version stays on disk for rollback. The
systemd unit runs as a dedicated system user with `NoNewPrivileges`, `ProtectSystem=strict`,
`ProtectHome`.

```bash
cd ~/git/homelab-automation/ansible/node-exporter
ansible -i inventory.yml all -m raw -a 'uname -sn'                  # reachability, works without Python
ansible-playbook -i inventory.yml site.yml --limit HOST --check --diff --ask-become-pass
ansible-playbook -i inventory.yml site.yml --ask-become-pass
```

Inventory notes: `merrick` uses `ansible_connection: local`; `swearengen`, `wu` and `farnum`
connect as `root`; `utter` uses `doas`. Fedora hosts get a firewalld rich rule admitting only
`10.79.20.112` to 9100.

**OPNsense plugin settings** (Services → Prometheus Exporter): listen `10.79.10.1:9100`;
collectors CPU, Execution, Filesystem, Load Average, Memory, Network Interface, Current Time,
NTP. With no collectors ticked the target still shows `up` but exports ~26 series — check
`curl -s http://10.79.10.1:9100/metrics | grep -c '^node_'` returns hundreds.

### 4.2 Proxmox API — `pve-exporter`

Per-guest CPU/memory/state and per-storage usage for all four hosts. Each host has a
read-only API user; created from `merrick` in one loop, writing straight into `pve.yml` on
`adams` so the secrets never hit a terminal:

```bash
pveum user add prometheus@pve --comment "Prometheus read-only"
pveum acl modify / --users prometheus@pve --roles PVEAuditor
pveum user token add prometheus@pve monitoring --privsep 0 --output-format json   # secret shown once
```

- `PVEAuditor` = read-only: least privilege for a monitoring account.
- `--privsep 0` = the token inherits the user's ACL (otherwise it needs its own).
- Removing and re-adding the token rotates it; the loop is safe to re-run.

The scrape job passes `__param_module` per target so each host uses its own token.

### 4.3 UPS — `nut-exporter`

One exporter reads all three UPSes ([UPS.md](UPS.md)): the sunroom UPS from `pi2b`, and both office
UPSes from `odroidc5`. Each Prometheus target names the NUT server and UPS to ask, and sets
`instance` (`pi2b-ups`, `office-apc`, `office-cyberpower`), so an alert says which one it's about.

The exporter only exports a short default variable
list; `NUT_EXPORTER_VARIABLES` in the compose file adds `battery.runtime`, `ups.load` and the
voltages. Without it the runtime panel shows *No data* even though `upsc` reports it.

### 4.4 Blackbox probes

| Job | Module | Targets |
|---|---|---|
| `blackbox_http` | `http_2xx` | `https://tasks.greenbean.org` (public, cert expiry), Plex `/identity`, Home Assistant, Uptime Kuma |
| `blackbox_http_wiki` | `xwiki_login` | The wiki's login page on `cochran`. Passes on 200 or 401, only if the login form is in the page |
| `blackbox_http_selfsigned` | `http_2xx_insecure` | Skep UI/API on smith, langrishe, star, blazanov `:8443` (labelled `role: skep`, not paged — §6.2) |
| `blackbox_icmp` | `icmp` | CRS310, EAP610, SG108E, nuttal (things without an exporter) |
| `blackbox_dns` | `dns_local` | Both Pi-holes, querying `swearengen.greenbean.org` and checking the answer is `10.79.10.5` |
| `blackbox_dns_auth` | `dns_auth_soa` | ns1 and ns2, asked directly for the zone's SOA. A probe through a Pi-hole can be answered from its cache during an outage |

- Blackbox runs as `nobody`; the compose file sets `net.ipv4.ping_group_range` so ICMP works
  unprivileged instead of running the container as root.
- The DNS probe validates the *answer*, not just that port 53 replies — it proves local records resolve.
- The app behind `tasks.greenbean.org` has been offline since 2026-12-14, so its alert is
  silenced for now.
- `tasks.greenbean.org` resolves to `kk1`'s public address, so the public probe tests the whole
  chain (DNS → kk1 → WireGuard → k3s ingress). A commented-out `blackbox_http_tasks_internal`
  job hits the ingress directly with the right `Host`/SNI so a failure can be split into
  "edge/tunnel" vs "k3s" once the ingress IP is filled in.

### 4.5 TrueNAS and restic backups

**Why.** On 2026-12-03 the nightly restic backup failed with `kk1`'s disk full and nothing
alerted (see `RESTIC-KK1-DISK-FULL-2026-12`). The backup scripts only printed to stdout, TrueNAS
runs cron jobs with output sent to `/dev/null`, and there is no outgoing mail — so a failed
backup, a failed check, or a job that never ran was silent.

**node_exporter on TrueNAS.** TrueNAS SCALE 25.10 runs apps on Docker, so the exporter is a
Custom App (Apps → Discover → ⋮ → Install via YAML); nothing is installed on the host OS.

```yaml
services:
  node-exporter:
    image: prom/node-exporter:v1.11.0        # pinned to the fleet version
    restart: unless-stopped
    network_mode: host                       # listens on 10.79.20.20:9100
    pid: host
    command:
      - --path.rootfs=/host
      - --collector.textfile.directory=/textfile
      - --collector.filesystem.mount-points-exclude=^/(dev|proc|run|sys|var/lib/docker/.+|mnt/\.ix-apps/.+)($|/)
    volumes:
      - /:/host:ro,rslave
      - /mnt/tank/storage/aba/metrics:/textfile:ro
```

- The host filesystem and the textfile directory are both mounted read-only.
- The ZFS collector exposes `node_zfs_zpool_state{zpool, state}` for `tank` and `boot-pool`.
- `adams` and TrueNAS are both on VLAN 20; no firewall rule is involved (verified: 9100 *refused*
  before the app existed, i.e. reachable).

**Restic jobs** (TrueNAS cron, user `aba`):

| Cron job | Script | Schedule |
|---|---|---|
| 1 | `/mnt/tank/storage/aba/scripts/restic_backup.sh` (backup, then `forget --prune`) | daily 00:00 |
| 2 | `/mnt/tank/storage/aba/scripts/restic_check.sh` (`check --read-data`) | Sunday 03:00 |

Repository: SFTP to `kk1` over WireGuard (10.99.0.1).

Both scripts source `restic_metrics.sh`, which:

- copies all output, restic's own included, to `/mnt/tank/storage/aba/logs/restic_<task>-YYYY-MM-DD.log`
  (still printed to stdout as before; logs older than 60 days are deleted);
- on exit, from an `EXIT` trap so every exit path is covered, writes
  `/mnt/tank/storage/aba/metrics/restic_<task>.prom` atomically — a hidden temp file in the same
  directory, then `mv` (rename is atomic; the textfile collector only reads `*.prom`). It uses
  `umask 022` rather than `chmod`, which the dataset's restricted NFSv4 ACL can refuse.

| Metric | Meaning |
|---|---|
| `restic_job_last_run_timestamp_seconds{task}` | Last finish time, success or not |
| `restic_job_last_success_timestamp_seconds{task}` | Last finish with exit code 0 (kept across failed runs) |
| `restic_job_last_exit_code{task}` | Exit code of the last run |
| `restic_job_last_duration_seconds{task}` | Wall-clock duration of the last run |
| `restic_prune_last_exit_code` | Exit code of the last `restic forget --prune` |

`task` is `backup` or `check`. The script changes are additive only: the backup, unlock,
exit-on-failure and prune commands and the scripts' exit codes are unchanged (dated `.bak-2026-12-11`
copies kept next to the originals).

**Prune behaviour (reported, not changed).** Prune only runs after a successful backup — the
failure branch exits first. But the script has `set -uo pipefail` without `-e`, and prune is not
the last command, so a failed prune still ends the script with exit 0. It is now recorded as
`restic_prune_last_exit_code` and alerted on (`ResticPruneFailed`).

**Restore test (2026-12-10).** Read-only against the repository (`--no-lock` writes no lock file):

```bash
F=/mnt/tank/storage/important/Hohenwald            # 59 MB, unchanged since the snapshot
( source /mnt/tank/storage/aba/scripts/restic.env
  restic restore latest --no-lock --target /mnt/tank/storage/aba/restore-test --include "$F" )
diff -r "$F" "/mnt/tank/storage/aba/restore-test$F" && echo "RESTORE TEST PASSED: identical"
rm -r /mnt/tank/storage/aba/restore-test
```

Result: 58.684 MiB restored from snapshot `d125ad49` in 2 s, `diff -r` identical. `du` showed
16M for the copy versus 59M for the source — on-disk size after ZFS compression on the target
dataset, not missing data (`du --apparent-size` compares logical size). Pick a folder with no
changes since the snapshot (`find "$F" -newermt '<snapshot time>' | wc -l` = 0) or the diff will
report legitimate differences.

---

## 5. Firewall — SERVERS → MGMT segmentation

Monitoring needed paths from VLAN 20 into the management network. Rather than keep the broad
"SERVERS to any" rule, MGMT was closed off and every path into it is now explicit
(Firewall → Rules → SERVERS; rules 1–3 are the pre-existing YoLink allow and IOT/GUEST blocks):

| # | Proto | Source | Destination | Port | Purpose |
|---|---|---|---|---|---|
| 4 | any | SERVERS net | **! `mgmt_net`** | any | SERVERS to anywhere except MGMT |
| 5 | TCP | 10.79.20.112 | `mgmt_net` | `monitoring_ports` | adams: node_exporter, PVE API and NUT |
| 6 | any | 10.79.20.80 | `mgmt_net` | any | merrick: Ansible/Terraform control node |
| 7 | TCP/UDP | SERVERS net | `pihole_servers` | 53 | DNS to the Pi-holes |
| 8 | TCP | `kuma_host` | `pihole_servers` | `web_ports` | Kuma `picheck.sh` → Pi-hole API |
| 9 | ICMP | `kuma_host` | `mgmt_net` | — | Kuma pings MGMT gear |
| 10 | ICMP | 10.79.20.112 | `mgmt_net` | — | adams: blackbox pings |

Aliases: `mgmt_net` = `10.79.10.0/24` (Network); `monitoring_ports` = 9100, 8006, 3493;
`web_ports` = 80, 443; `pihole_servers` = .250, .249; `kuma_host` = 10.79.20.111.
Because rule 4 never matches MGMT, the specific rules work in any order.

Verify after any change (only the last one should fail):

```bash
ping -c2 10.79.10.2                                          # from ellsworth
curl -sI -m5 https://api.anthropic.com | head -1             # from merrick: internet still works
dig +short @10.79.10.250 google.com                          # from adams
curl -sk -o /dev/null -w '%{http_code}\n' https://10.79.10.5:8006/   # from adams: 200
nc -zv -w3 10.79.10.5 22                                     # from adams: must time out
```

**Rollback:** set rule 4's destination back to `*`, untick Invert, Apply.

---

## 6. Alerting

### 6.1 Rules (`prometheus/rules/homelab.yml`)

| Alert | Expression (summary) | For | Severity |
|---|---|---|---|
| TargetDown | `up == 0` | 5m | critical — summary says *scrape failing* |
| ProbeFailed | `probe_success == 0` (except the direct DNS probes) | 3m | critical |
| DNSAuthServerDown | ns1 or ns2 fails its SOA check | 2m | critical |
| DNSAuthAllDown | both fail | 1m | critical |
| DNSSerialMismatch | ns1 and ns2 serve different zone serials | 15m | warning |
| DiskSpaceLow | < 15 % free (real filesystems only) | 15m | warning |
| TankSpaceLow | `tank` pool < 15 % free, against the pool's real size | 15m | warning |
| DiskWillFillIn24h | `predict_linear(avail[6h], 24h) < 0` | 30m | warning |
| UPSOnBattery | `network_ups_tools_ups_status{flag="OB"} == 1` | 1m | critical |
| UPSBatteryLow | charge < 50 % | 2m | critical |
| CertExpiringSoon | public cert < 14 days | 1h | warning |
| DiskWillFillIn7d | `predict_linear(avail[2d], 7d) < 0` and < 25 % free | 2h | warning |
| ResticBackupStale | `time() - restic_job_last_success_timestamp_seconds{task="backup"} > 26h` | 10m | critical |
| ResticCheckStale | same for `task="check"`, > 8 days | 1h | warning |
| ResticBackupMetricsMissing | `absent(...{task="backup"})` | 26h | critical |
| ResticCheckMetricsMissing | `absent(...{task="check"})` | 8d | warning |
| ResticJobFailed | `restic_job_last_exit_code != 0` | 1m | critical |
| ResticPruneFailed | `restic_prune_last_exit_code != 0` | 1m | warning |
| CPUHot | hottest CPU sensor > 85 °C | 10m | warning |
| HardDriveHot | hottest hard drive > 50 °C | 30m | warning |
| NVMeHot | > 75 °C | 10m | warning |
| ZfsPoolNotOnline | `node_zfs_zpool_state{state="online"} == 0` | 1m | critical |
| MemoryLow | available + reclaimable ZFS cache < 10 % of RAM, capped at 1 GiB | 30m | warning |
| ProcessKilledForMemory | `increase(node_vmstat_oom_kill[15m]) > 0` | — | warning |
| Watchdog | `vector(1)` — always firing | — | none |

The restic alerts are **age-based**: they fire whether a job failed, hung, or never started.
`ResticJobFailed` adds an immediate signal the morning after a failure; the "missing" rules use
the same windows so they do not fire before a job's first run. Rule logic is covered by
`prometheus/tests/backups_test.yml` (healthy series stays quiet; stale at 26 h / 8 d; failure;
absence; degraded pool):

```bash
docker compose exec prometheus promtool test rules /etc/prometheus/tests/backups_test.yml
```

**Memory rules (added 2026-12-25).** Both came from problems nobody had noticed: the wiki
server ran for at least 22 hours with about 200 MB available, and on 2026-12-20 the kernel on
TrueNAS killed a disk-monitoring tool left open in a terminal, which had grown to 2.6 GB.

- **`MemoryLow`** adds the ZFS cache (ARC), down to its minimum size, to `MemAvailable`. Linux
  leaves the cache out although ZFS gives it back, so a healthy NAS would look short.
- **The 1 GiB cap** keeps big hosts quiet: 10 % of 48 GB is plenty.
- **`ProcessKilledForMemory`** catches spikes too quick for a 30-minute rule. It also counts a
  container that hit its own limit, when the host may be fine.
- **Not covered:** `opnsense` and `utter`. The BSDs don't report `MemAvailable`.

Tested in `prometheus/tests/memory_test.yml`, including the wiki's real figures before and
after its fix.

**Disk rule guards.** All three disk rules skip Skep guest datasets — any mountpoint
`…/skep/<kind>/<uuid>` (jails, templates, VMs), which Skep creates, destroys and quota-limits;
the pool and `/zroot/skep/<kind>` themselves stay covered. The two trend rules also require the
filesystem to exist *now* (`and node_filesystem_avail_bytes{…}`), and the 7-day rule only warns
below 25 % free. Covered by `prometheus/tests/disk_test.yml` (slow fill on a full disk fires;
same rate on an empty disk, a removed filesystem and a Skep guest stay quiet; a control proves
the Skep test isn't vacuous).

**Disk rules on ZFS and on kk1.** Every ZFS dataset reports the pool's free space as its own,
so a filling `tank` fires `DiskSpaceLow` once per dataset — Alertmanager groups by
`alertname, instance`, so it arrives as one notification. `kk1` (194 GB root, 51 % used on
2026-12-10) trips `DiskSpaceLow` at about 165 GB used; `DiskWillFillIn7d` is the earlier warning
for a slow fill like the one that broke the backup on 2026-12-03.

**Tested 2026-12-10.** The real `restic_backup.sh` was run with a fake `restic` first in `PATH`
that always exits 1 (the real binary, the repository, unlock and prune were never touched):
`ResticJobFailed` reached the phone in ~2 min and `ResticBackupStale` after its 10-minute `for`.
The scheduled 00:00 run on 2026-12-11 succeeded (exit 0, 129 s, prune exit 0), and both alerts
resolved on their own — proving the cron path writes metrics end to end.

### 6.2 Routing (`alertmanager/alertmanager.yml`)

- Default receiver `ntfy`; grouped by `alertname, instance`; `group_wait 30s`,
  `group_interval 5m`, `repeat_interval 4h` (a still-firing alert re-notifies every 4 hours).
- **Inhibition:** a `TargetDown` suppresses `ProbeFailed` for the same instance — one page per
  broken box, not one per probe.
- **Skep lab nodes are never delivered.** smith, langrishe, star and blazanov are powered off
  for days at a time, so the first route sends `role="skep"` to `"null"` — a receiver with no
  integrations. They keep their dashboard rows, metrics and alert state; nothing reaches the
  phone. The node targets carry `role: skep` in `targets/node.yml`; the `:8443` probes get it
  from the `blackbox_http_selfsigned` job's static labels. Done in config rather than with a
  long silence so it is versioned and survives an Alertmanager rebuild. Verify:

  ```bash
  docker compose exec alertmanager amtool config routes test --config.file=/etc/alertmanager/alertmanager.yml role=skep alertname=TargetDown      # null
  docker compose exec alertmanager amtool config routes test --config.file=/etc/alertmanager/alertmanager.yml alertname=TargetDown instance=truenas  # ntfy
  ```

  To make a Skep node page again, remove the route or give that node a different `role`.
- **Watchdog** routes only to `healthchecks` (webhook `url_file` → healthchecks.io) with
  `repeat_interval 1m`. It never reaches ntfy.

### 6.3 Dead-man's switch

The Watchdog is always firing, so while Prometheus → rule evaluation → Alertmanager all work,
healthchecks.io gets a ping every one to two minutes. Check `greenbeanorg-alertmanager`: period
2 min, grace 5 min. (A 1-minute period kept flipping to "late", because Alertmanager only re-sends
on its own group interval.) If `adams`, `swearengen`, Prometheus or Alertmanager dies, the pings stop and
healthchecks.io notifies the phone from outside the house.

**Tested 2026-12-10:** `docker compose stop alertmanager` → notification after the grace
period → `docker compose start alertmanager` → recovery notice.

Uptime Kuma has its own switch: root cron on the ODROID-XU4 pings
`greenbeanorg-kuma-reachable` every 5 minutes only if Kuma's page loads.

Confirm pings are going out (successful webhooks are not logged):

```bash
curl -s localhost:9093/metrics | grep -E '^alertmanager_notifications(_failed)?_total\{.*webhook' | grep -v ' 0$'
# notifications_total should climb ~1/min; no failures
```

### 6.4 Silences

```bash
AM=--alertmanager.url=http://localhost:9093
docker compose exec alertmanager amtool silence add alertname=TargetDown --duration=4h --author=aba --comment="maintenance" $AM
docker compose exec alertmanager amtool silence add alertname=TargetDown --end=2026-12-10T17:00:00Z --author=aba --comment="until noon EST" $AM
docker compose exec alertmanager amtool silence query $AM
docker compose exec alertmanager amtool silence expire <ID> [<ID>...] $AM
```

A silence matching only `alertname` mutes every instance of that alert, real outages included.
Silences live in Alertmanager's state, not in git: use them for maintenance windows, and a route
(as for Skep, §6.2) for anything permanent. A blackbox alert's `instance` is the probe URL, not
the hostname, so silencing a host does not silence its probes — match both.

---

## 7. Dashboard — "Homelab Overview"

Provisioned from `grafana/provisioning/dashboards/json/homelab-overview.json` into the
**Homelab** folder; Grafana re-reads it every 30 s, so a `git pull` on `adams` deploys changes.
The JSON is generated by `grafana/gen-homelab-overview.py`. Regenerate on `merrick`:

```bash
cd ~/git/homelab-automation/monitoring/grafana
~/.venvs/dashgen/bin/python gen-homelab-overview.py provisioning/dashboards/json/homelab-overview.json /tmp/chk-rules.yml
```

- The first argument is the dashboard JSON (committed). The second is a scratch file: every panel
  query written as a recording rule, so `promtool check rules` can syntax-check them all — not
  committed.
- The banner needs `pyfiglet` from PyPI, in a venv. Debian's `python3-pyfiglet` (`+dfsg`) ships
  without non-free fonts, including the `ansi_shadow` font the banner uses (`FontNotFound`).
  One-time setup: `sudo apt install python3-venv`, then
  `python3 -m venv ~/.venvs/dashgen && ~/.venvs/dashgen/bin/pip install pyfiglet`.
- Multi-series panels aggregate `by (instance)` (e.g. the probe timeline uses
  `max by (instance) (probe_success)`), so a label change on a target does not split its row in
  two for the length of the time range.

Sections, top to bottom: ANSI banner with at-a-glance tiles (hosts, targets down, alerts firing
excluding Watchdog, probes failing, guests running) → WAN throughput, UPS load, UPS input voltage →
one row per UPS (power, battery, runtime, load, approximate watts) → temperatures (CPU per host,
hottest `tank` drive, hottest NVMe) → backups & storage tiles (time since last successful
backup and check, backup duration, prune result, `tank` pool state, `kk1` disk) → host table (OS, status, CPU/memory/root-disk LCD
gauges, load, uptime; host name links to Node Exporter Full) → Proxmox guests table →
Proxmox storage bars → 30-day disk-fill forecast → per-host CPU strip → probe timeline,
public cert expiry, per-Pi-hole DNS latency.

Design choices:

- Palette is the 16-colour VGA/ANSI set; status keeps its meaning (bright green / yellow /
  bright red). The two-series charts use ANSI cyan + purple, which pass a colour-blindness
  and contrast check on Grafana's dark surface where the bright variants did not.
- Stat tiles colour the *value*, not the background — calm when healthy, still red when not.
- Per-host CPU is a state timeline (one row per host, colour = load) instead of a 15-line chart.
- Memory uses `MemAvailable/MemTotal` on Linux with a `free+inactive/size` fallback for the BSDs.
- Grafana colours "No data" with a tile's base threshold colour, so an absent metric on a
  green-based tile looked healthy. Those tiles query `(...) or vector(-1)` and map `-1` to grey
  text ("not run yet" / "no data").
- Tables can't auto-size in Grafana; heights come from `HOST_ROWS` / `GUEST_ROWS` in the
  generator (sized with headroom). Bump them when the fleet grows past the headroom.
- `GF_PANELS_DISABLE_SANITIZE_HTML=true` lets the banner's inline colours render. Acceptable
  on a single-user, LAN-only Grafana; reconsider if it is ever exposed.
- `allowUiUpdates` is on: experiment in the UI, then export the JSON back into the repo — the
  file wins on the next reload.

### 7.1 Network and disk dashboards

`gen-fleet-dashboards.py` builds two more: **Homelab Network** and **Homelab Disks**. Node Exporter
Full shows one machine in depth. These show every host, VM and container on one page, to answer
"what's using the network?" or "what's filling up?". Machine figures come from node_exporter, guest
figures from the Proxmox API.

```bash
python3 gen-fleet-dashboards.py provisioning/dashboards/json /tmp/chk-fleet.yml
```

**ZFS needed a constant.** A ZFS dataset reports its own data plus the pool's free space as its
"size", so `DiskSpaceLow` can look healthy on every dataset while the pool runs out. The pool's real
size is written into the generator and the `TankSpaceLow` rule. Change both if the pool grows.

**Temperatures skip containers.** An LXC reports its host's sensors, so every reading and alert would
appear twice.

---

## 8. Operations

| Task | How |
|---|---|
| Add a host | Add it to `ansible/node-exporter/inventory.yml` with a `monitor_role`; collect its host key; run the playbook with `--limit`; run `monitoring/gen-targets.py`; commit both files; `git pull` on `adams` |
| Upgrade node_exporter | Bump `ne_version` in `site.yml`; `ansible-playbook ... --limit linux`; BSD/OPNsense follow their package repos |
| Change Prometheus config/rules | Edit on `merrick`, push; on `adams`: `git pull`, `promtool check config`, `curl -X POST localhost:9090/-/reload` |
| Change Alertmanager config | Same, then `amtool check-config` and `docker compose exec alertmanager wget -qO- --post-data= http://localhost:9093/-/reload` |
| Change the dashboard | Edit the generator, regenerate (§7), commit generator + JSON, push; `git pull` on `adams` |
| Check every node target | `curl -s localhost:9090/api/v1/targets \| python3 -c 'import sys,json; [print(t["health"].ljust(8), t["labels"]["instance"]) for t in json.load(sys.stdin)["data"]["activeTargets"] if t["labels"]["job"]=="node"]'` |
| Validate before reload | `promtool check config`, `promtool check rules`, `amtool check-config` (inside the containers) |

---

## 9. Lessons learned

**Rules pointing at an interface network with no subnet are silently skipped.** The first
segmentation attempt used OPNsense's "MGMT network". The `MGMT` interface was an unfinished
VLAN 10 assignment with no address — 10.79.10.0/24 actually lives on `LAN` (`vtnet0`). Every
rule referencing "MGMT network" was dropped with no GUI error: the inverted catch-all vanished
(SERVERS lost internet) and the Kuma ICMP rule vanished (pings to the switch dropped). Live View
showed traffic leaving on `LAN`, which gave it away. Fix: an explicit `mgmt_net` network alias.
Rules should reference aliases, not interface networks, when the interface layout is in flux.

**Rolling back an inverted rule means restoring the destination, not just unticking Invert.**
Unticking left "SERVERS → MGMT only" — the opposite of the original — and cut internet entirely
until the destination went back to `*`.

**Live View is the tool for "it broke after a firewall change".** Filter on `action contains
block` and the source subnet, make the change, run the tests. It turned up two unplanned
dependencies: adams' blackbox ICMP (needed its own rule) and a forgotten Pulse dashboard on
`ellsworth` polling the PVE API every few seconds (retired — Prometheus covers it).

**OPNsense drops packets to closed local ports.** `net.inet.tcp.blackhole=2` is the default, so
connecting to a port nothing is listening on *times out* rather than being refused. A timeout
to the firewall's own address can mean "service not running", not "firewall blocking" — check
`sockstat -4l` first.

**`up == 0` means scrape failing.** With node_exporter not yet deployed, Prometheus reported
hosts "down" that Kuma showed healthy. Alert wording now says *scrape failing*.

**Ansible `raw` shows no progress.** On `blazanov`, `pkg` had to rebuild its catalogue (~40 MB
at ~100 kB/s) and the play looked hung for minutes. Run slow package steps by hand once, or
pre-run `pkg update`, when a host's catalogue is stale.

**`--check` can't create the directory a later task unpacks into.** The release-directory task
is marked `check_mode: false` so dry runs get all the way through.

**Never export a `job` (or `instance`) label from your own metrics.** The first version of the
restic metrics used `{job="backup"}`. Prometheus sets `job` on every scrape (`job="node"` here)
and, with the default `honor_labels: false`, renames a clashing exposed label to `exported_job`.
The rule without a label filter (`ResticJobFailed`) worked; the ones selecting `{job="backup"}`
— including the most important, `ResticBackupStale` — silently matched nothing. Renamed to
`task`. The failure test caught it; the unit tests could not, because they feed synthetic series
that never pass through a scrape.

**`predict_linear` keeps judging filesystems that no longer exist.** The first night,
`DiskWillFillIn7d` fired for a Skep jail dataset on `langrishe`: it filled from empty in minutes
when the jail was created (−225 GiB/day over its short life) and was destroyed soon after. A
range vector (`[2d]`) still contains a vanished series' old samples, so the alert would have kept
firing on a dataset that was gone for up to two days. Fix: `and node_filesystem_avail_bytes{…}`
(only series with a current sample), plus excluding Skep guest datasets and a 25 %-free guard on
the 7-day rule.

**Adding a label to a target changes its series and its alerts.** Tagging the Skep probes
`role: skep` started new series; the old unlabelled ones were returned alongside them until
marked stale, and any alert on them resolved (one last "resolved" push) while the relabelled
alert took the new route. Expect that after relabelling anything that is currently alerting.
Also: a static config block has exactly one `labels:` map — merge a new label into it rather
than adding a second `labels:` key, which is invalid YAML and caught by `promtool check config`
or a reviewed `git diff`.

**ntfy on Android needs instant delivery.** Pushes arrived only on unlock: Adaptive Battery had
demoted the rarely-opened app, and Firebase delivery was deferred by Doze. Fix: battery
*Unrestricted* plus the topic's *Instant delivery in doze mode* (persistent connection).

---

## 10. Known limitations / next

- **Same failure domain.** Prometheus (`adams`) and Kuma (`ellsworth`) both run on `swearengen`.
  The Watchdog covers detection, but the long-term plan is to move Kuma to `kk1` as an external
  vantage point (home WAN, tunnel and public-site checks).
- Rotate the `greenbeanorg-kuma-reachable` check UUID.
- Not scraped yet: the k3s VMs on `garrett`, `hearst` (often stopped), `nuttal`/HAOS.
- Skep nodes are deliberately not paged (§6.2). While they are powered off the dashboard's
  "Targets down" and "Probes failing" tiles still count them.
- TrueNAS: `tank/storage/aba`, `tank/storage/data` and `tank/storage/important` report
  `node_filesystem_device_error` (permission denied — their NFSv4 ACLs block the exporter's
  unprivileged user). No alert is affected: they share pool space that `/mnt/tank` reports.
  Fixing it would mean running the exporter as root; not worth it for duplicate numbers.
- Restic: the restore test is manual (one run, 2026-12-10). A scheduled monthly restore with its
  own success metric and staleness alert would follow the same pattern.
- Restic: a backup that "succeeds" but backs up nothing (wrong source path, everything excluded)
  is not detected; a snapshot size/file-count metric would cover it.
- TrueNAS node_exporter is outside Ansible: version bumps are a YAML edit in the TrueNAS app.
- `DNS_Servers` and `pihole_servers` aliases are duplicates; consolidate onto one.
- The zombie site is deliberately out of scope — it gets its own monitoring stack (planned).
