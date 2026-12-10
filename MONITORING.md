# Monitoring — Prometheus, Alertmanager, Grafana

Fleet monitoring for the home site: metrics from every host, black-box probes of the
services people actually use, alerts to a phone, a dead-man's switch on the alerting
pipeline itself, and one overview dashboard. Built 2026-12-09/10.

Config lives in [`greenbeanorg/homelab-automation`](https://github.com/greenbeanorg/homelab-automation):

| Path | What |
|---|---|
| `monitoring/` | Compose stack, Prometheus/Alertmanager/blackbox config, alert rules, Grafana provisioning |
| `monitoring/grafana/gen-homelab-overview.py` | Generator for the overview dashboard JSON |
| `ansible/node-exporter/` | Inventory + playbook that rolls node_exporter out to the fleet |

---

## 1. Architecture

```
                          ┌──────────────────────── adams (10.79.20.112, VLAN 20) ───────────────────────┐
 node_exporter :9100 ───► │ Prometheus :9090 ──rules──► Alertmanager :9093 ──► alertmanager-ntfy ──► ntfy.sh ──► phone
 (15 hosts)               │      ▲   ▲   ▲                    │                                            │
 PVE API :8006 ─pve-exp──►│      │   │   │                    └── Watchdog ──► healthchecks.io ──► phone   │
 NUT (pi2b) ─nut-exp─────►│      │   │   └── blackbox :9115 (HTTP / ICMP / DNS probes)                    │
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
| grafana | `grafana/grafana-oss` | 3000 | Dashboards (provisioned from files) |
| blackbox | `prom/blackbox-exporter` | 9115 | HTTP / ICMP / DNS probes |
| pve-exporter | `prompve/prometheus-pve-exporter` | 9221 | Proxmox API → metrics |
| nut-exporter | `ghcr.io/druggeri/nut_exporter` | 9199 | UPS metrics from NUT on `pi2b` |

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

### 4.1 node_exporter — 15 hosts

Targets are in `prometheus/targets/node.yml` (file service discovery — edits apply without a
reload). Each target sets `instance` to the hostname so dashboards and alerts read cleanly.

| Host | Address | OS / arch | Install method |
|---|---|---|---|
| swearengen, wu, garrett | 10.79.10.5 / .10 / .25 | Proxmox (Debian) amd64 | Ansible, pinned upstream release |
| merrick, farnum, ellsworth | 10.79.20.80 / .110 / .111 | Debian, Debian, Fedora | Ansible |
| adams | 10.79.20.112 | Debian | `apt install prometheus-node-exporter` |
| pi2b | 10.79.20.101 | Raspberry Pi OS armv7 | Ansible |
| kk1 | 10.99.0.1 (WireGuard) | Ubuntu arm64 (OCI) | Ansible |
| smith, langrishe, star, blazanov | 10.79.20.81–.84 | FreeBSD 15.1 | Ansible → `pkg` |
| utter | 10.79.10.15 | OpenBSD | Ansible → `pkg_add` |
| opnsense | 10.79.10.1 | OPNsense 26.7 | `os-node_exporter` plugin |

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

Per-guest CPU/memory/state and per-storage usage for all three hosts. Each host has a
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

Reads NUT on `pi2b` (UPS `cyberpower`). The exporter only exports a short default variable
list; `NUT_EXPORTER_VARIABLES` in the compose file adds `battery.runtime`, `ups.load` and the
voltages. Without it the runtime panel shows *No data* even though `upsc` reports it.

### 4.4 Blackbox probes

| Job | Module | Targets |
|---|---|---|
| `blackbox_http` | `http_2xx` | `https://tasks.greenbean.org` (public, cert expiry), Plex `/identity`, Home Assistant, Uptime Kuma |
| `blackbox_http_selfsigned` | `http_2xx_insecure` | Skep UI/API on smith, langrishe, star, blazanov `:8443` |
| `blackbox_icmp` | `icmp` | CRS310, EAP610, SG108E, TrueNAS, nuttal (things without an exporter) |
| `blackbox_dns` | `dns_local` | Both Pi-holes, querying `swearengen.greenbean.org` and checking the answer is `10.79.10.5` |

- Blackbox runs as `nobody`; the compose file sets `net.ipv4.ping_group_range` so ICMP works
  unprivileged instead of running the container as root.
- The DNS probe validates the *answer*, not just that port 53 replies — it proves local records resolve.
- `tasks.greenbean.org` resolves to `kk1`'s public address, so the public probe tests the whole
  chain (DNS → kk1 → WireGuard → k3s ingress). A commented-out `blackbox_http_tasks_internal`
  job hits the ingress directly with the right `Host`/SNI so a failure can be split into
  "edge/tunnel" vs "k3s" once the ingress IP is filled in.

---

## 5. Firewall — SERVERS → MGMT segmentation

Monitoring needed paths from VLAN 20 into the management network. Rather than keep the broad
"SERVERS to any" rule, MGMT was closed off and every path into it is now explicit
(Firewall → Rules → SERVERS; rules 1–3 are the pre-existing YoLink allow and IOT/GUEST blocks):

| # | Proto | Source | Destination | Port | Purpose |
|---|---|---|---|---|---|
| 4 | any | SERVERS net | **! `mgmt_net`** | any | SERVERS to anywhere except MGMT |
| 5 | TCP | 10.79.20.112 | `mgmt_net` | `monitoring_ports` | adams: node_exporter + PVE API |
| 6 | any | 10.79.20.80 | `mgmt_net` | any | merrick: Ansible/Terraform control node |
| 7 | TCP/UDP | SERVERS net | `pihole_servers` | 53 | DNS to the Pi-holes |
| 8 | TCP | `kuma_host` | `pihole_servers` | `web_ports` | Kuma `picheck.sh` → Pi-hole API |
| 9 | ICMP | `kuma_host` | `mgmt_net` | — | Kuma pings MGMT gear |
| 10 | ICMP | 10.79.20.112 | `mgmt_net` | — | adams: blackbox pings |

Aliases: `mgmt_net` = `10.79.10.0/24` (Network); `monitoring_ports` = 9100, 8006;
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
| ProbeFailed | `probe_success == 0` | 3m | critical |
| DiskSpaceLow | < 15 % free (real filesystems only) | 15m | warning |
| DiskWillFillIn24h | `predict_linear(avail[6h], 24h) < 0` | 30m | warning |
| UPSOnBattery | `network_ups_tools_ups_status{flag="OB"} == 1` | 1m | critical |
| UPSBatteryLow | charge < 50 % | 2m | critical |
| CertExpiringSoon | public cert < 14 days | 1h | warning |
| Watchdog | `vector(1)` — always firing | — | none |

### 6.2 Routing (`alertmanager/alertmanager.yml`)

- Default receiver `ntfy`; grouped by `alertname, instance`; `group_wait 30s`,
  `group_interval 5m`, `repeat_interval 4h` (a still-firing alert re-notifies every 4 hours).
- **Inhibition:** a `TargetDown` suppresses `ProbeFailed` for the same instance — one page per
  broken box, not one per probe.
- **Watchdog** routes only to `healthchecks` (webhook `url_file` → healthchecks.io) with
  `repeat_interval 1m`. It never reaches ntfy.

### 6.3 Dead-man's switch

The Watchdog is always firing, so while Prometheus → rule evaluation → Alertmanager all work,
healthchecks.io gets a ping every minute. Check `greenbeanorg-alertmanager`: period 1 min,
grace 5 min. If `adams`, `swearengen`, Prometheus or Alertmanager dies, the pings stop and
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

---

## 7. Dashboard — "Homelab Overview"

Provisioned from `grafana/provisioning/dashboards/json/homelab-overview.json` into the
**Homelab** folder; Grafana re-reads it every 30 s, so a `git pull` on `adams` deploys changes.
The JSON is generated by `grafana/gen-homelab-overview.py` (needs `pyfiglet` for the banner).

Sections, top to bottom: ANSI banner → at-a-glance tiles (hosts, targets down, alerts firing
excluding Watchdog, probes failing, guests running, UPS power/battery/runtime) → WAN
throughput, UPS load, UPS input voltage → host table (OS, status, CPU/memory/root-disk LCD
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
- Tables can't auto-size in Grafana; heights come from `HOST_ROWS` / `GUEST_ROWS` in the
  generator (sized with headroom). Bump them when the fleet grows past the headroom.
- `GF_PANELS_DISABLE_SANITIZE_HTML=true` lets the banner's inline colours render. Acceptable
  on a single-user, LAN-only Grafana; reconsider if it is ever exposed.
- `allowUiUpdates` is on: experiment in the UI, then export the JSON back into the repo — the
  file wins on the next reload.

---

## 8. Operations

| Task | How |
|---|---|
| Add a host | Add to `ansible/node-exporter/inventory.yml` + `prometheus/targets/node.yml`; collect its host key; run the playbook with `--limit` |
| Upgrade node_exporter | Bump `ne_version` in `site.yml`; `ansible-playbook ... --limit linux`; BSD/OPNsense follow their package repos |
| Change Prometheus config/rules | Edit on `merrick`, push; on `adams`: `git pull && curl -X POST localhost:9090/-/reload` |
| Change Alertmanager config | Same, then `docker compose restart alertmanager` |
| Change the dashboard | Edit the generator, regenerate, push; `git pull` on `adams` |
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

**ntfy on Android needs instant delivery.** Pushes arrived only on unlock: Adaptive Battery had
demoted the rarely-opened app, and Firebase delivery was deferred by Doze. Fix: battery
*Unrestricted* plus the topic's *Instant delivery in doze mode* (persistent connection).

---

## 10. Known limitations / next

- **Same failure domain.** Prometheus (`adams`) and Kuma (`ellsworth`) both run on `swearengen`.
  The Watchdog covers detection, but the long-term plan is to move Kuma to `kk1` as an external
  vantage point (home WAN, tunnel and public-site checks).
- **Kuma's dead-man's switch** moves from the XU4 to the ODROID-C5 once the C5 is installed in
  the office for UPS/NUT duty, so it no longer shares a switch with `swearengen`.
- Rotate the `greenbeanorg-kuma-reachable` check UUID.
- Not scraped yet: TrueNAS (ICMP only — no native node_exporter on SCALE), the k3s VMs on
  `garrett`, `hearst` (often stopped), `nuttal`/HAOS.
- `DNS_Servers` and `pihole_servers` aliases are duplicates; consolidate onto one.
- The zombie site is deliberately out of scope — it gets its own monitoring stack (planned).
