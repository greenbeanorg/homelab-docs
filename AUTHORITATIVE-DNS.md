# Internal authoritative DNS: PowerDNS + BIND behind Pi-hole

Internal names for `greenbean.org` and its reverse zones are served by a pair of
authoritative servers — PowerDNS as primary, BIND as secondary — instead of hand-kept
local records on each Pi-hole. The Pi-holes stay in front of every client for filtering and
forward the internal zones to the pair. Records come from the Ansible inventories and a web
UI, every component is built and configured by Ansible, and the whole path was failure-tested
before it was trusted.

Built and tested December 2026. Related: [DNS.md](DNS.md) (the Pi-hole pair and how clients
reach it), [UNBOUND.md](UNBOUND.md) (recursion for everything else),
[PIHOLE-DOCKER.md](PIHOLE-DOCKER.md) (the primary Pi-hole container).

---

## 1. Why

Before this, each Pi-hole held its own list of ~100 local records, kept in step by a sync
script. Discovery (a read-only export of both Pi-holes, Unbound, Kea and the firewall, kept as
a baseline) found what that model produces over time:

- **Drift between the two Pi-holes.** `mikrotik` existed only on the secondary;
  `kea1.greenbean.org` only on the primary; a short `kea1` was stale on both.
- **Inconsistent reverse records.** The two Pi-holes gave different PTR answers for four
  addresses, and six addresses had two names with no rule for which one the PTR used.
- **No single owner.** A sync script added records but never removed stale ones.

Discovery also turned up three DHCP/firewall faults that had nothing to do with the records
(DHCP handing out a gateway that ran no DNS service, a VLAN with no DNS option, a guest
VLAN firewall rule still naming old addresses). Those were fixed first, on their own.

Goals: one authoritative source, a secondary in a different failure domain, records owned by
code where possible, no change to the public zone, and failure behaviour that is measured
rather than assumed.

---

## 2. Architecture

```
clients ──► Pi-hole x2 (filtering)        10.79.10.250 (XU4, Docker)   10.79.10.249 (LXC on dority)
              │
              ├─ greenbean.org + 3 reverse zones ──► ns1 10.79.10.53  PowerDNS 5.1, SQLite   (LXC 104, swearengen)
              │                                     ns2 10.79.10.54  BIND 9 secondary       (LXC 105, dority)
              └─ everything else ─────────────────► Unbound (local recursive resolver, as before)

PowerDNS-Admin (ellsworth 10.79.20.111:9191) ──API──► ns1 ──NOTIFY + AXFR/IXFR, TSIG──► ns2
```

| | ns1 (primary) | ns2 (secondary) |
|---|---|---|
| Software | PowerDNS Authoritative 5.1 (PowerDNS repo), SQLite backend | BIND 9 (Debian 13 package) |
| Host | Debian 13 LXC 104 on swearengen | Debian 13 LXC 105 on dority (on wu until 2026-12-23) |
| Size | 1 core, 512 MB | 1 core, 512 MB |
| Address | 10.79.10.53 (MGMT, untagged) | 10.79.10.54 (MGMT, untagged) |

**Zones:** `greenbean.org`, `79.10.in-addr.arpa`, `0.99.10.in-addr.arpa` (WireGuard overlay),
`1.168.192.in-addr.arpa` (remote site). The public `greenbean.org` stays at FreeDNS
(afraid.org), unchanged; the internal zone is a superset that also carries the public names.

---

## 3. Design decisions

1. **Same zone name inside and out (split horizon).** Internal clients get the internal
   `greenbean.org`; the internet gets the public one. Internal names didn't move to a
   subdomain, so nothing that already used them had to change. Consequence: the internal zone
   must also contain every public name, or those names would vanish at home. A sync job copies
   them in (§7.3).
2. **Source of truth split by record.** The Ansible inventories own host A and PTR records,
   marked in PowerDNS with a comment (`managed-by: inventory`). The public-name sync owns its
   copies (`managed-by: public-sync`). Everything else — aliases, one-offs — belongs to the web
   UI. Each sync only touches records it marked, and reports a CONFLICT instead of overwriting
   anything else.
3. **Forwarding with dnsmasq `server=` lines, not `revServers`.** Each Pi-hole forwards the
   four zones to both servers through `misc.dnsmasq_lines` (8 `server=` lines). Unbound was
   ruled out as the forwarder: it answers `10.in-addr.arpa` itself and enforces a minimum TTL
   that would delay edits.
4. **`all-servers` on both Pi-holes.** Found necessary in failure testing (§6.1): without it,
   one dead authoritative server broke internal DNS through the Pi-holes.
5. **Placement on MGMT, in different physical hosts.** The Pi-holes are on MGMT; with the
   servers on SERVERS every internal lookup would route through OPNsense, which runs on `wu`.
   Same-subnet keeps internal names working when the router is down — when they matter most.
6. **Everything in the DNS path is configured by IP.** No component needs a name to find
   another, so there is no boot-order loop. Proxmox hosts keep a public resolver as their third
   nameserver.
7. **Recursion off on both servers.** They answer only for their zones.
8. **Transfers need TSIG.** ns1 allows AXFR only to ns2 with the `ns1-ns2` key (hmac-sha256);
   NOTIFY is signed too. ns2 allows no transfers.
9. **API restricted by PowerDNS itself.** `webserver-address` on ns1's own address,
   `webserver-allow-from` lists only the UI host and the Ansible control node, plus an API key.
   (Firewalls alone weren't enough: the CLIENTS VLAN can reach all of MGMT.)
10. **TTL 300 everywhere except NS**, and SOA minimum 300, so an edit or a deletion is visible
    within five minutes.
11. **The UI lives on a Docker host, apart from DNS.** A UI problem cannot affect resolution.

### Traps found during design

- **`www` is a CNAME to GitHub Pages.** An authoritative server returns only the CNAME, and
  dnsmasq doesn't chase it, so `www` would break at home. The public-name sync flattens
  off-zone CNAMEs into the target's A/AAAA records internally.
- **Pi-hole local records beat forwarding.** Cutover means emptying `dns.hosts`, not just adding
  forwarding — a half-done cutover answers from stale local records.
- **Short names need the search domain.** Clients only resolve `ns1` (not
  `ns1.greenbean.org`) if DHCP or their static config gives them `greenbean.org` as search
  domain.

---

## 4. Build

All in the `homelab-automation` repo: playbook `ansible/dns.yml`, inventory
`ansible/inventory/dns.yml`, secrets in a gitignored `ansible/group_vars/all/secrets.yml`.

| Play / role | What it does |
|---|---|
| `pve_lxc` | Creates the two Debian 13 containers on their Proxmox hosts (refuses to touch a VMID that belongs to another guest), installs Python |
| `pdns_primary` | PowerDNS from the PowerDNS repo (pinned over Debian's), SQLite schema, `pdns.conf`, TSIG key and the four zones via the API, TSIG-ALLOW-AXFR per zone |
| `bind_secondary` | BIND, the TSIG key, `named.conf.options` / `.local` with the four secondary zones, `named-checkconf` before restart |
| `pdns_admin` | PowerDNS-Admin (`pda-legacy` image) on ellsworth with host networking; `.env` templated with `no_log` and `diff: false` |
| `pihole_forwarding` | The Pi-hole side: `misc.dnsmasq_lines` built from the zone list × both servers, `dns.piholePTR=NONE`, `dns.hosts=[]`, `dns.revServers=[]`, `misc.etc_dnsmasq_d=false` |
| `resolv_options` | `options timeout:1 attempts:2` on glibc clients (§6.2) |

The zone list exists once, in `all.vars` of the inventory, and every role builds from it —
the server zones, the transfer config and the Pi-hole `server=` lines.

```bash
ansible-playbook -i ansible/inventory/dns.yml ansible/dns.yml --syntax-check
ansible-lint ansible/dns.yml
ansible-playbook -i ansible/inventory/dns.yml ansible/dns.yml --check --diff
ansible-playbook -i ansible/inventory/dns.yml ansible/dns.yml
```

### How the Pi-hole role stays idempotent

Pi-hole v6 rewrites its own `pihole.toml`, so templating the file would fight it. The role
reads each key with `pihole-FTL --config <key>`, compares the printed value with the wanted
one, and sets only what differs (`pihole-FTL --config <key> <json>`). A second run reports
`changed=0`; `--check` prints have/want for any drift. A running FTL applies the change
live — the generated `/etc/pihole/dnsmasq.conf` (what dnsmasq actually loads) changed within
seconds, without a restart. On the Docker Pi-hole the role reaches FTL with `docker exec`;
none of the managed keys is set through `FTLCONF_` environment variables, which would make
them read-only.

### Build gotchas

- **`pda-legacy` reads `BIND_ADDRESS` as `address:port`.** There is no separate port variable;
  without it gunicorn falls back to port 8000.
- **A `--diff` run printed the `.env` template once.** Template tasks for secret files need
  `no_log: true` and `diff: false`; the exposed secrets were rotated.
- **PowerDNS-Admin refuses weak secrets.** It won't start unless `SALT` is a real bcrypt salt
  (`$2b$12$…`) and `SECRET_KEY` is long enough.
- **TXT data needs double quotes** in PowerDNS; otherwise PowerDNS-Admin shows "Not in expected
  format".
- **PowerDNS-Admin stages edits** until *Apply Changes* (yellow banner) is clicked.
- **Transfers were slow at first.** ns1 checks serials every `xfr-cycle-interval` (default
  60 s); set to 10 so UI edits reach ns2 within seconds.
- **TSIG is an extra way in, not a requirement**, until `allow-axfr-ips` stops listing ns2.
  It now lists only `127.0.0.1/32`, so ns2 must sign.
- **Docker-published ports bypass firewalld.** The UI runs with host networking so firewalld
  rich rules (UI port 9191, admin machines only) actually apply.
- **The OPNsense rules UI won't take a typed port** for this case; it needs a port alias.

---

## 5. Migration

1. **Baseline.** Before any change, every internal name and every reverse record was queried
   against each Pi-hole and saved (`answers-249.txt`, `answers-250.txt`).
2. **Load the zones.** Host records from the inventories, public names from afraid.org, the
   rest imported once (`pdns-sync.py import`, create-only) and then owned by the UI.
3. **Approve the differences in advance.** `dns/expected-changes.txt` lists the changes the move
   was meant to make (three retired hosts, four PTRs moved to the chosen names).
4. **Compare.** `dns/compare.py` asks the new servers every baseline question and classifies each
   answer as *same*, *EXPECTED* or *MISMATCH*:

   ```bash
   python3 dns/compare.py --expect dns/expected-changes.txt --public \
       --server 10.79.10.249 ~/dns-baseline-2026-12-20/answers-249.txt
   # summary: 118 same, 10 EXPECTED   (exit 0)
   ```

   `--public` includes the public names; `--server` points it at a Pi-hole instead of the
   default ns1/ns2.
5. **Cut over one Pi-hole at a time,** secondary first: save its config, add the forwarding,
   empty its local records, compare, then the primary. Rehearsed rollback first (restore the
   saved config, check, re-apply).

**What the comparison caught.** During cutover, a half-done step (forwarding added, local
records not yet removed) showed up as PTR mismatches — the Pi-hole still answered from its own
records. Later, the primary's baseline turned out to lack `mikrotik` entirely: the old
hand-kept lists had drifted, and the new single source fixed it (now listed as an expected
change).

---

## 6. Failure testing

Method: a script on the control node asks a **new random name** in `greenbean.org` every
second at both Pi-holes and both servers (`dig +tries=1 +time=2`). Random names defeat the
Pi-hole cache, so a failure upstream can't hide. Markers in the log line up each test with its
results.

### 6.1 One authoritative server down broke DNS — fixed with `all-servers`

With ns1 stopped, **every forwarded query timed out on both Pi-holes for two minutes**, although
ns2 was healthy. dnsmasq sends each query to one server and leaves retries to the client, and it
stays on its preferred server. Real clients would have retried after about five seconds per
attempt.

Fix: `all-servers` in `misc.dnsmasq_lines` — dnsmasq sends every forwarded query to both
servers and uses the first reply. A/B proof with ns2 stopped: the Pi-hole without the fix
timed out 11 times; the one with it, 0 of 38. With both fixed, ns1 stopped 30 s and then ns2
stopped 30 s: 69 of 69 answered on both Pi-holes, no timeouts. An edit made while ns2 was down
reached it when it came back.

### 6.2 A dead Pi-hole cost glibc clients 5 seconds per lookup — fixed with `timeout:1`

Primary Pi-hole stopped for about 40 s:

- **systemd-resolved client:** 76 lookups, slowest 34 ms. It switches to the other server and
  stays there.
- **Plain glibc client** (Pi-holes listed in `/etc/resolv.conf`): every lookup during the outage
  took ~5010 ms — glibc's default timeout on the first nameserver.

Fix: `options timeout:1 attempts:2` on glibc clients (Proxmox hosts and the containers), applied
by the `resolv_options` role. Measured on the real `resolv.conf` with a dead first nameserver:
5.01 s → 1.00 s. `rotate` was rejected: with one server down it would cost a second on half of
*all* lookups, not only during a failover. Proxmox keeps the option line: a host DNS save
rewrites only `search` and `nameserver` lines, and in containers Proxmox writes only between its
`# --- BEGIN PVE ---` / `# --- END PVE ---` markers (tested through a container restart).

Test technique worth reusing: `unshare -m` plus a bind-mounted test `resolv.conf` with
`192.0.2.1` (a documentation address that never answers) as first nameserver times a failover
for one command without touching the real file.

### 6.3 Both authoritative servers down

Both stopped for 8.5 minutes: every forwarded internal query timed out through both Pi-holes
(dnsmasq sends no SERVFAIL, so clients wait out their own timeouts). Internet names kept
working throughout. Both servers came back with matching serials.

### 6.4 The existing DNS probe stayed green during a total outage

The monitoring probe at the time asked the **Pi-holes** for one internal name. Pi-hole's cache
optimizer (`dns.cache.optimizer`, 3600 s) serves an expired answer for up to an hour while it
retries upstream, so the probe never failed and **no alert fired** during the 8.5-minute outage.

Fix: probe the **authoritative servers directly** (§7.5). A probe through a cache measures the
cache.

---

## 7. Operations

### 7.1 Health at a glance

```bash
dig @10.79.10.53 greenbean.org SOA +short          # same serial from both
dig @10.79.10.54 greenbean.org SOA +short
dig @10.79.10.249 +short ns1.greenbean.org          # through each Pi-hole
dig @10.79.10.250 +short -x 10.79.10.53
python3 dns/compare.py --expect dns/expected-changes.txt --public \
    --server 10.79.10.250 ~/dns-baseline-2026-12-20/answers-250.txt
```

### 7.2 Adding or changing records

| Record | Where |
|---|---|
| Host with an Ansible inventory entry | Add it to the inventory, then `python3 dns/pdns-sync.py inventory` (dry run) and `--apply` |
| Device with no Ansible (switch, appliance) | `dns/extra-hosts.yml`, then the same sync |
| Alias, one-off, TXT | PowerDNS-Admin; choose a 5-minute TTL; click *Apply Changes* |
| Public name | At afraid.org, then add it to `dns/public-names.txt` (copied in within the hour) |

`pdns-sync.py` reads the inventories with `ansible-inventory`, refuses if one name has two
addresses, and adopts an existing record whose content already matches. It exits 1 on a
CONFLICT. A host's PTR can be turned off with `dns_ptr: false` when two names share an address.

**Removing a public name:** remove it from `public-names.txt` first (the sync deletes the
internal copy it owns), and only then at afraid.org. The other order makes the hourly sync fail
its lookup and alert every hour.

### 7.3 Public-name sync

`dns/public-sync.sh` runs `pdns-sync.py --apply public dns/public-names.txt` hourly from a
systemd timer on the control node. afraid.org refuses zone transfers, so the names are listed
by hand and looked up one by one at its authoritative server. The sync changes nothing if any
lookup fails, flattens off-zone CNAMEs, and lets internal names win. Each run pings a
healthchecks.io check with its output as the ping body; a non-zero exit pings `/fail`.

### 7.4 Pi-hole configuration and updates

The forwarding config lives in the `pihole_forwarding` role; run it with `--limit pihole`
(`--check` first). Updates go one Pi-hole at a time, secondary first:

1. Teleporter export (`pihole-FTL --teleporter`; on the Docker host with `docker exec -w
   /etc/pihole` so the zip lands on the volume).
2. Docker host only: copy `pihole.toml` aside and tag the running image
   (`docker tag <current image id> pihole/pihole:rollback-<date>`) — with `:latest`, the pull
   replaces the only reference to the old image.
3. Update (`pihole -up`, or `docker compose pull && docker compose up -d`).
4. Prove: `compare.py` identical to the reading before; the role in `--check` reports
   `changed=0` (the update kept the forwarding config); internal and internet names resolve.

### 7.5 Monitoring

| What | How |
|---|---|
| Each authoritative server | blackbox module `dns_auth_soa`: SOA for `greenbean.org`, recursion off, answer must name ns1; exposes `probe_dns_serial` |
| Alerts | `DNSAuthServerDown` (2 min, critical), `DNSAuthAllDown` (1 min, critical), `DNSSerialMismatch` (15 min, warning) |
| Host metrics | node_exporter on ns1 and ns2 (pinned release, hardened unit; the containers are unprivileged with `nesting=1`, which systemd's `ProtectSystem` needs) |
| Scheduled jobs | healthchecks.io checks for the backups and the public-name sync |

Tested: ns2 stopped → alert pending in 24 s → phone notification about three minutes after the
stop; resolved notification on recovery. Scrape targets are generated from the inventories
(`monitoring/gen-targets.py`), with a pre-commit check that blocks drift.

### 7.6 Backups and restore

`backup/dns-backup.sh` runs nightly from a systemd timer, before the NAS's offsite backup:

- **ns1:** `sqlite3 ".backup"` on ns1. The database is in WAL mode; a plain file copy can be
  torn or miss data still in the WAL.
- **PowerDNS-Admin:** Python's SQLite backup API inside the container (the host has no
  `sqlite3`).
- Each copy is checked before it is kept: `PRAGMA integrity_check` (opened with `immutable=1`,
  so no `-wal`/`-shm` files appear) and a row count on a key table — an empty database is valid
  SQLite but not a backup.
- Copies are pushed to the NAS through an SSH key restricted to `rrsync -wo -no-del` on one
  directory: it can add files there and nothing else — no shell, no reads, no deletes.

**Restore tested from the NAS copy:** a throwaway PowerDNS 5.1 container (bound to
`127.0.0.1:5353`) served the restored database, and `pdnsutil list-zone` was identical to ns1
for all four zones. PowerDNS-Admin started on its copy with `--network none` (its database
holds the ns1 API URL and key) and served its login page with the user and settings intact.

**Restore procedure:**

- ns1: rebuild with Ansible if needed; stop `pdns`; copy the newest backup to
  `/var/lib/powerdns/pdns.sqlite3` (owner `pdns`); start; ns2 re-transfers on NOTIFY.
- PowerDNS-Admin: stop the container; copy the backup into its volume as `powerdns-admin.db`;
  start. It needs the **original** `SALT` and `SECRET_KEY`: stored API keys are hashed with
  `SALT`, so a new one would invalidate them.

---

## 8. Lessons learned

- **Measure failover; don't assume it.** Two servers and two Pi-holes looked redundant on paper.
  One dead server still broke internal DNS (§6.1), and one dead Pi-hole still cost every glibc
  lookup five seconds (§6.2). Both fixes were one line; finding them took a test.
- **A probe through a cache tests the cache.** The Pi-hole probe stayed green through a total
  outage (§6.4). Probe the thing that can fail.
- **Approve expected differences before comparing.** Without an approved list, every intended
  change looks like a failure and real failures hide among them. With one, a single MISMATCH
  stands out — and twice it was real (a half-done cutover, and old drift between the Pi-holes).
- **Let the application own its config file.** Pi-hole rewrites `pihole.toml`; the role reads
  and sets values through `pihole-FTL --config` instead of templating the file.
- **Docker-published ports bypass the host firewall.** Use host networking (or bind to
  `127.0.0.1`) for anything firewalld is meant to protect.
- **Back up databases with the database's own tools**, then check the copy before trusting it.
- **Order matters when removing a name from two systems that sync.** Remove it where the sync
  reads from last.

---

## 9. Known limitations and next steps

- ns2 and the secondary Pi-hole both run on `dority`, so losing that host costs both secondaries
  at once. Each primary is on different hardware. ns2 moved there from `wu` on 2026-12-23, by
  backup and restore at the same address; afterwards its serial matched ns1 and a TSIG transfer
  succeeded.
- With both authoritative servers down, internal names fail after client timeouts rather than
  quickly (dnsmasq returns no SERVFAIL). Accepted: the alerts fire within minutes.
- With ns1 down, PowerDNS-Admin hangs about 30 s per request (its API connect timeout) and
  then shows an error; the sync scripts fail with an API error. Edits wait until ns1 is back.
- No DNSSEC on the internal zones.
- The NAS dataset holding the backups has no local snapshots yet; history comes from the
  offsite backup.
