# DNS — Redundant Pi-hole Resolvers

Network-wide DNS and ad/tracker filtering for the lab, served by **two
independent Pi-hole v6 instances** in deliberately different failure domains and
advertised to clients by **Kea DHCPv4** on the OPNsense edge router.

The goal is not load balancing. The goal is that patching, rebooting, or losing
either resolver — including the Proxmox host one of them lives on — does not
take the household off the internet.

- **Primary:** `pihole` — ODROID-XU4, Armbian, Pi-hole in Docker — **10.79.10.250**
- **Secondary:** `pihole2` — LXC 108 on `dority`, Pi-hole host install — **10.79.10.249**
- **DHCP:** Kea DHCPv4 on OPNsense hands out both Pi-holes on every client VLAN (20, 30, 40, 50, 60), with search domain `greenbean.org` on all but guest
- **Internal names:** `greenbean.org` and its reverse zones are **forwarded** to the authoritative pair ns1/ns2 — see [AUTHORITATIVE-DNS.md](https://github.com/greenbeanorg/homelab-docs/blob/main/AUTHORITATIVE-DNS.md). The Pi-holes hold no local records.
- **Upstreams:** local recursive, validating Unbound on each host — see [UNBOUND.md](https://github.com/greenbeanorg/homelab-docs/blob/main/UNBOUND.md)
- **Enforcement:** OPNsense redirects plain DNS aimed anywhere else to the primary, and blocks encrypted DNS — see [DNS-ENFORCEMENT.md](https://github.com/greenbeanorg/homelab-docs/blob/main/DNS-ENFORCEMENT.md)
- **Date:** August 2026, revised December 2026

> **Revised December 2026.** Internal names moved off the Pi-holes to an authoritative
> PowerDNS + BIND pair ([AUTHORITATIVE-DNS.md](https://github.com/greenbeanorg/homelab-docs/blob/main/AUTHORITATIVE-DNS.md)).
> The Pi-holes keep filtering and recursion, and forward the internal zones. The local-zone
> sync described in earlier versions is retired ([§9](#9-local-zone-sync--retired)), the
> forwarding config is managed by Ansible, and several known limitations below are closed.

---

## 1. Design

Two decisions worth stating explicitly, because both are the kind of thing that
looks arbitrary later:

**Separate hardware, not two guests on one box.** The primary lives on a
standalone ODROID-XU4 that shares no PSU, no hypervisor, and no kernel with the
rest of the lab; the secondary is a guest on `dority`. `swearengen` — the busiest
host, and the one that actually gets rebooted for PVE updates — carries neither
resolver, so routine maintenance on it leaves both Pi-holes up.

**The secondary no longer shares a host with the router.** Until 2026-12-23 it ran
on `wu`, next to the OPNsense VM. It now runs on `dority`, together with the secondary
nameserver ns2, and `wu` runs only the router. Losing `dority` takes out both
secondaries at once, but the primaries are elsewhere: Pi-hole on the XU4 and ns1 on
`swearengen`. That was tested for real on 2026-12-24, when `dority` was off for 25
minutes during [the router host rebuild](https://github.com/greenbeanorg/homelab-docs/blob/main/ROUTER-HOST-REBUILD-2026-12.md)
and the primaries carried DNS. With the router down, the Pi-holes, ns1 and ns2 still
reach each other, because they share the MGMT subnet. Clients on other VLANs can't
reach them, since that traffic goes through the router. The pairing that actually
matters — both resolvers dying at once — requires two unrelated hosts to fail.

**Different install methods, not by choice.** The secondary predates the
primary — it was the original `curl | bash` host install, and the XU4 Docker
instance was seeded from its Teleporter export. Keeping both is a *liability*
(two upgrade paths, two ways for config to drift), not a feature. See [§7](#7-known-limitations).

**Recursive resolution per host, not a shared upstream.** Each Pi-hole runs its
own local Unbound rather than both forwarding to Quad9 or to one shared
resolver. A shared Unbound would put a single dependency underneath two
resolvers built specifically to not share one — the same reasoning as the
separate-hardware decision above, one layer down the stack. Full rationale,
install, and cutover procedure: [UNBOUND.md](https://github.com/greenbeanorg/homelab-docs/blob/main/UNBOUND.md).

**The router is not a resolver.** OPNsense answers no queries itself in this
design — it *advertises* the two Pi-holes and redirects stray DNS to the primary. Enabling
Unbound on OPNsense and pointing clients at the firewall would collapse both
resolvers into one failure domain and is explicitly avoided.

---

## 2. DHCP handoff (Kea DHCPv4)

> **Historical layout.** The subnet and pool below describe the flat network before VLAN
> segmentation ([VLAN-SEGMENTATION.md](https://github.com/greenbeanorg/homelab-docs/blob/main/VLAN-SEGMENTATION.md)).
> Today each VLAN's Kea subnet carries the same option-6 pair (`10.79.10.250, 10.79.10.249`)
> and, except guest, the `greenbean.org` domain. The mechanics — one option-6 row, generated
> config, renewal behaviour — are unchanged.

OPNsense → **Services → Kea DHCP → [DHCPv4] → Subnets**:

| Field  | Value                     |
| ------ | ------------------------- |
| Subnet | `10.x.x.0/24`             |
| Pools  | `10.x.x.201 - 10.x.x.239` |

Then, on that subnet, → **Options**:

| Field       | Value                    |
| ----------- | ------------------------ |
| Description | `DNS_1`                  |
| Set Code    | `domain server [6]`      |
| Set Data    | `10.x.x.250, 10.x.x.249` |

**The pool deliberately stops well short of the resolvers.** Dynamic leases
occupy `.201–.239`; both Pi-holes sit at `.249` and `.250`, in static space
above the pool, alongside the rest of the fixed infrastructure. Nothing Kea
hands out can ever collide with a resolver address. Keep it that way — if the
pool is ever widened, widen it *downward*, not up.

That leaves **39 dynamic leases**. Fine today, but it is a low ceiling for a
flat /24 with guests, phones, and IoT on it; if lease exhaustion ever shows up
as "some devices can't get on the wifi," this is the first place to look.

Both addresses go in **one** option-6 entry, comma-separated, in preference
order. Do not create a second option-6 row — a repeated code is not an
appended list, and behaviour when Kea sees a duplicate is not something to
rely on.

Kea's runtime config is **generated** from OPNsense's `config.xml` into
`/usr/local/etc/kea/kea-dhcp4.conf`. Never hand-edit that file; the next config
save overwrites it. Read it to confirm what was rendered:

```
# on OPNsense
grep -A3 domain-name-servers /usr/local/etc/kea/kea-dhcp4.conf
```

Leases are visible under **Services → Kea DHCP → Leases** in the UI, and on
disk as a CSV under `/var/db/kea/`.

Clients pick up the change on **lease renewal**, not immediately. Force it or
wait out the lease:

```
# Linux (systemd-networkd / NetworkManager)
sudo dhclient -r && sudo dhclient        # or: nmcli con up <name>
resolvectl status | grep -A2 'DNS Servers'

# Windows
ipconfig /release && ipconfig /renew && ipconfig /all | findstr /i "DNS Servers"
```

---

## 3. Primary — `pihole` on the ODROID-XU4

```
v26.8.1 for Odroid XU4 running Armbian Linux 6.6.143-current-odroidxu4
Packages:     Ubuntu stable (resolute)
Containers:   pihole
Memory usage: 11% of 1.94G      Usage of /: 25% of 7.0G
```

The board previously ran Ubuntu 22.04 with a **Hardkernel-provided kernel that
had been orphaned upstream** — no security updates, no path forward. It was
rebuilt on Armbian, which keeps the XU4 (armv7, Exynos5422) on a maintained
`6.6.x` kernel with an Ubuntu userland on top. That migration is its own
document: [ODROID-XU4.md](https://github.com/greenbeanorg/homelab-docs/blob/main/ODROID-XU4.md).

Pi-hole runs as a single container, **not** as a host install:

- `host` networking — Pi-hole binds :53 directly; no port-mapping games
- Image: the compose file in `/opt/pihole` tracks **`pihole/pihole:latest`**.
  Earlier versions of this document described a pinned tag; the running setup
  doesn't have one. Pi-hole ships date-based tags (`2026.07.2`), and `latest`
  on the network's primary resolver means a pull is an upgrade — so updates are
  only ever deliberate, with the running image tagged as a rollback first (below).
  Pinning is an open item ([§7](#7-known-limitations)).
- Web UI HTTPS-only on `443`, self-signed cert generated at first start
- Upstreams: local Unbound at `127.0.0.1#5335` — recursive and
  DNSSEC-validating, not forwarded to a third party. Build and cutover:
  [UNBOUND.md](https://github.com/greenbeanorg/homelab-docs/blob/main/UNBOUND.md).

```
aba@odroidxu4:~$ docker ps -a
CONTAINER ID   IMAGE                  COMMAND      STATUS                NAMES
abefc3caa26f   pihole/pihole:latest   "start.sh"   Up 2 days (healthy)   pihole
```

> **Gotcha — `FTLCONF_*` wins, silently.** Any `FTLCONF_*` environment variable
> in the compose file is re-applied on **every container start** and overrides
> whatever is in the imported config or set in the web UI. A setting changed in
> the UI will appear to work and then silently revert on the next
> `docker compose up`. If a setting must persist, either set it in the
> environment or keep it out of the environment entirely — never both.
> The compose file sets only upstreams, listening mode and web-server settings;
> the forwarding keys are deliberately **not** in the environment, so Ansible can
> manage them through `pihole-FTL --config`.

**Routine update** (this is the primary resolver — see [§7](#7-known-limitations) before running it unattended):

```
sudo apt update && sudo apt -y dist-upgrade && sudo apt -y autoremove
cd /opt/pihole
docker exec -w /etc/pihole pihole pihole-FTL --teleporter          # export lands on the volume
docker tag "$(docker inspect pihole --format '{{.Image}}')" pihole/pihole:rollback-$(date +%F)
docker compose pull && docker compose up -d
sleep 15 && docker compose logs --tail=30
dig +short @127.0.0.1 example.com                 # smoke test
dig +short @127.0.0.1 dnssec-failed.org            # expect empty — Unbound still validating
dig +short @127.0.0.1 ns1.greenbean.org            # expect 10.79.10.53 — forwarding intact
[ -f /var/run/reboot-required ] && echo "REBOOT REQUIRED"
```

Then, from the Ansible control node, confirm the forwarding config survived
(`--check` must report `changed=0`) and that every internal answer is unchanged —
the full procedure is in [AUTHORITATIVE-DNS.md §7.4](https://github.com/greenbeanorg/homelab-docs/blob/main/AUTHORITATIVE-DNS.md#74-pi-hole-configuration-and-updates).
Rollback: `docker tag pihole/pihole:rollback-<date> pihole/pihole:latest && docker compose up -d`.

---

## 4. Secondary — `pihole2` LXC

Ubuntu 24.04 LXC (VMID **108**) on `dority`, Pi-hole installed by the official
script (`curl -sSL https://install.pi-hole.net | bash`) directly on the
container OS.

```
root@dority:~# pct list
VMID       Status     Lock         Name
108        running                 pihole2
```

- Moved from `wu` (where it was CT 1000) on 2026-12-23 by backup and restore, keeping its
  address and MAC
- Same four blocklists and the same forwarding config as the primary (no
  local records). Upstream is its
  **own** local Unbound instance, not a shared one — see the rationale in
  [§1](#1-design) and the build in
  [UNBOUND.md](https://github.com/greenbeanorg/homelab-docs/blob/main/UNBOUND.md)
- Updated with `pihole -up` plus normal `apt` maintenance — **a different
  upgrade path from the primary**, which is the drift risk called out in
  [§7](#7-known-limitations)
- Unprivileged LXC; if this container is ever rebuilt, confirm it still binds
  :53 on both UDP and TCP before declaring it healthy

---

## 5. Keeping the two in parity

**Blocklists are declared in Ansible** since 2026-12-21. `ansible/pihole-lists.yml` in
[homelab-automation](https://github.com/greenbeanorg/homelab-automation) sets the same lists on
both Pi-holes, so change them there ([DNS-ENFORCEMENT.md §6](https://github.com/greenbeanorg/homelab-docs/blob/main/DNS-ENFORCEMENT.md#6-blocklists-as-code)).

For everything else, the primary is the source of truth, and parity is maintained by
**Teleporter** export/import, not by hand-editing both:

1. Primary web UI → **Settings → Teleporter → Export** (downloads a `.zip`)
2. Secondary web UI → **Settings → Teleporter → Import**, select the archive
3. Re-run gravity on the secondary and compare counts against the primary
4. Re-assert the forwarding config, which Ansible owns: run the `pihole_forwarding`
   role with `--check` against the secondary; it must report `changed=0`. If it
   doesn't, run it without `--check` (see [AUTHORITATIVE-DNS.md](https://github.com/greenbeanorg/homelab-docs/blob/main/AUTHORITATIVE-DNS.md))

Blocklists currently in use on both (HaGeZi):

| List              | Purpose                                           |
| ----------------- | ------------------------------------------------- |
| Multi PRO         | Main ads/tracking/telemetry list                  |
| TIF (full)        | Threat intelligence feeds — malware, phishing, C2 |
| spam-tlds-adblock | Blanket block on abuse-heavy TLDs                 |
| DoH-only          | Names of encrypted-DNS servers                    |

TIF was stepped up from **medium** to **full** to offset the malware/phishing
blocking lost when [Unbound](https://github.com/greenbeanorg/homelab-docs/blob/main/UNBOUND.md)
replaced Quad9 as upstream — see [§7](#7-known-limitations). HaGeZi's own docs
flag the full TIF list as needing ≥1GB RAM; confirmed safe on the XU4 (232MB /
1.94GB container usage, 1.7GB free at the host level, no swap in use). A
companion newly-registered-domains list (`nrd-1m.txt`) was considered and
deliberately **not** added — it flags freshly registered domains on sight,
which is a poor fit for a household that registers its own domains regularly.

Combined gravity: **~2.3 million domains** (before the DoH list was added), identical on
both hosts. If the two counts diverge, re-run the lists playbook rather than adding lists
by hand on one side.

> **Gotcha — `pihole -q` lies about HaGeZi.** HaGeZi ships ABP-style rules
> (`||domain^`), and `pihole -q` matches **exactly** by default, so a blocked
> domain will come back "not found". Always use `--partial`:
>
> ```
> pihole -q --partial doubleclick.net     # finds it
> pihole -q doubleclick.net               # false negative
> ```
>
> Confirm with an actual query instead of trusting the lookup:
> `dig +short @10.79.10.250 stats.g.doubleclick.net` → `0.0.0.0`

Internal names are no longer part of parity: neither Pi-hole holds local
records, and both forward the same zones to the same two servers.

---

## 6. Static-host resolver audit

Redundancy is only real for hosts that know about both resolvers. Kea covers
every leasing client; **every statically addressed host is on its own**, and
those are disproportionately the ones that matter — hypervisors, storage, the
router itself. A `.249` outage previously took down hosts configured years
apart with a single nameserver and no record of which.

This section is the procedure. The outstanding-work note lives in [§7](#7-known-limitations).

> **Status, December 2026.** The Proxmox hosts, the DNS containers and other plain-glibc
> guests are now covered by an Ansible role that also sets `options timeout:1 attempts:2`
> (a dead first resolver costs about 1 s per lookup instead of 5 s), and `garrett`, found with
> a single nameserver, was fixed. Appliances (TrueNAS, the switches, IPMI) still need the
> manual check below.

### Building the host list

Anything on the LAN that is **not** in the Kea lease table is static by
definition. Diff the two:

```
# on OPNsense — what DHCP knows about
awk -F, 'NR>1 {print $2}' /var/db/kea/*.csv | sort -u

# everything actually answering on the wire (repeat per VLAN)
nmap -sn 10.79.10.0/24 | awk '/Nmap scan report/ {print $NF}' | tr -d '()' | sort -u
```

Anything in the second list and not the first needs checking by hand. The
primary Pi-hole's **query log client list** is a useful cross-check — it shows
what is actually resolving, including hosts that ping silently.

### Where the setting hides, per platform

| Where           | What to check                                                                 |
| --------------- | ----------------------------------------------------------------------------- |
| Proxmox hosts   | `/etc/resolv.conf`, or Datacenter → Node → DNS in the web UI                  |
| VMs / LXCs      | anything given a static address at build time — check the guest, not the host |
| TrueNAS SCALE   | Network → Global Configuration → Nameservers                                  |
| OPNsense        | System → Settings → General → DNS servers                                     |
| MikroTik CRS310 | `/ip dns print`                                                               |
| Appliances      | printers, IPMI/BMC, APs, IoT hubs — each carries its own independent config   |

### ⚠️ `/etc/resolv.conf` is frequently a lie

On any host running `systemd-resolved`, `/etc/resolv.conf` is a symlink to a
stub and hand edits are **silently reverted on reboot** — the real
configuration lives in netplan or NetworkManager. Auditing with `cat` will
produce a list of hosts that look correct and aren't.

```
resolvectl status | grep -A3 'DNS Servers'      # what is actually in effect
```

Use that as the check, and fix through netplan/NetworkManager rather than the
file.

### ⚠️ Stagger the order across hosts

Because option 6 order is not failover ([§7](#7-known-limitations)), most
resolver stacks try the first entry and fall back only after a timeout — so a
dead primary yields *slow but working* resolution fleet-wide, which is harder
to diagnose than an outright failure because nothing errors.

Listing `.249` first on a minority of static hosts means a primary outage
degrades only part of the fleet, and the difference between the two groups is
itself a diagnostic signal.

### Verification

For each host, confirm **both** resolvers are listed and **both** answer from
that host — reachability is per-host, not global:

```
dig +short @10.79.10.250 example.com
dig +short @10.79.10.249 example.com
```

Record the result per host. A host that lists both but can only reach one is
still a single point of failure, and looks fine from the resolver side.

> **This audit is the motivating case for the planned Ansible `common` role.**
> Resolver configuration managed fleet-wide means the next renumber —
> including retiring the flat `10.x.x.0/24` — is a variable change and a
> playbook run rather than another manual sweep with the same class of misses.
> (Done for resolver options in December 2026: the `resolv_options` role in
> `homelab-automation`.)

---

## 7. Known limitations

**Option 6 is not failover.** DHCP hands clients an ordered *list*; what
happens when the first entry stops answering is entirely up to the client's
stub resolver. Windows, systemd-resolved, Android, and embedded devices all
behave differently — some retry the second server in under a second, some hang
for the full timeout on every query, some cache the first server until the
interface bounces. Expect a degraded-but-working experience during a primary
outage, not a seamless one.

**Static hosts bypass DHCP entirely.** Proxmox nodes, TrueNAS, the CRS310, the
Mac, and anything else with a hand-configured address never see option 6. An
outage on `.249` previously took down hosts that had been configured with a
single nameserver. **The full static-host audit — confirming every manually
configured host lists both resolvers — is outstanding for appliances.** Linux
hosts and containers are now managed by Ansible (see [§6](#6-static-host-resolver-audit)).
The procedure is [§6](#6-static-host-resolver-audit).

**Two install methods, two upgrade paths.** Docker on the primary, host install
on the secondary. Nothing enforces version parity; they can drift a release
apart without anything alerting. Converging the secondary onto the same Docker
pattern is the standing fix, not yet done. In practice both are updated together,
one after the other, and versions compared (both core 6.7 / web 6.6.2 / FTL 6.9.1
after the December 2026 update).

**The primary's image tracks `:latest`.** A pull is an upgrade. Updates are
deliberate and keep a rollback tag ([§3](#3-primary--pihole-on-the-odroid-xu4)),
but pinning a date-based tag in the compose file would make the running version
explicit and reviewable. Open.

**Never update both at once.** A `dist-upgrade` on the XU4 with a kernel change
means a reboot of the network's primary resolver. Update one, verify the other
is answering, then update the second.

**~~The local zone was hand-maintained.~~ Closed, December 2026.** Internal
names live on the authoritative pair, sourced from the Ansible inventories (in
git) and a web UI; the Pi-holes only forward. See
[AUTHORITATIVE-DNS.md](https://github.com/greenbeanorg/homelab-docs/blob/main/AUTHORITATIVE-DNS.md).

**~~Monitoring covers up/down, not correctness.~~ Closed.** Prometheus blackbox
probes query each Pi-hole for a known internal record and check the *answer*,
and separate probes ask ns1 and ns2 directly for the zone's SOA. The direct
probes matter: Pi-hole's cache optimizer serves expired answers for up to an
hour while it retries upstream, so a probe *through* a Pi-hole stayed green
during a total outage of both authoritative servers in failure testing.

**Recursive resolution traded one risk for another.** Moving off Quad9 to
per-host Unbound ([UNBOUND.md](https://github.com/greenbeanorg/homelab-docs/blob/main/UNBOUND.md))
removes a third party from every query, but each resolver can now fail in a
way Pi-hole's own health check won't see — a stale DNSSEC trust anchor or
corrupt root hints leaves the container reporting healthy while nothing
resolves. Periodic re-verification (`dig dnssec-failed.org` expecting
`SERVFAIL`, on both hosts) is the mitigation; there is no equivalent automatic
check for this today.

Quad9's threat-intelligence blocking was offset by stepping HaGeZi TIF from
medium to full ([§5](#5-keeping-the-two-in-parity)) rather than left as a gap.
That is not a like-for-like replacement — TIF is reputation-based and reactive
by nature, the same category of coverage Quad9 provided, but a different feed
with different latency to new threats. A newly-registered-domains list would
close more of the remaining gap but was deliberately left out; see
[§5](#5-keeping-the-two-in-parity).

---

## 8. Rebuild from nothing

If both resolvers are gone, DNS for the whole LAN is gone with them. Restore
order:

1. **Unbreak the network first.** On OPNsense, temporarily set option 6 to
   `9.9.9.9` so clients resolve while you work. The lab loses filtering and
   internal `greenbean.org` names — that's acceptable for an hour.
2. **Rebuild the secondary** (fastest path — an LXC from template, then the
   install script). Install Unbound and validate it standalone
   ([UNBOUND.md §2–4](https://github.com/greenbeanorg/homelab-docs/blob/main/UNBOUND.md))
   **before** importing config — a resolver pointed at a not-yet-working
   Unbound is worse than one still on `9.9.9.9`. Import the most recent
   Teleporter archive, then flip the upstream. Run the `pihole_forwarding`
   role against it, so internal zones forward to ns1/ns2.
3. **Point option 6 at the secondary only**, renew a client, confirm
   resolution and internal names (`dig ns1.greenbean.org`).
4. **Rebuild the primary** (Armbian image → Docker → compose file with the
   image → Teleporter import → `pihole_forwarding` role). Same order: Unbound
   installed and validated standalone first, upstream flipped only after it passes.
5. **Restore option 6 to `.250, .249`** and verify both independently before
   walking away.

Keep a current Teleporter export off-box — it is in the restic set, but a copy
you can reach without working DNS is worth more.

⚠️ **Statically configured hosts do not recover with the rest of the LAN.**
Step 1 changes option 6, which reaches leasing clients only. Anything with a
hand-configured resolver keeps pointing at the dead addresses until it is
touched individually — see [§6](#6-static-host-resolver-audit).

---

## 9. Local zone sync — retired

**Retired December 2026. Do not run `pihole_vlan_sync.py` or `pihole_repave.py`.**
Earlier versions of this document pushed ~20 local A records to both Pi-holes from
`inventory.yaml`. Internal names now come from the authoritative pair, and the
Pi-holes must hold **no** local records: Pi-hole answers local records *before*
forwarding, so re-creating them would silently shadow the authoritative zone with a
stale list. The `pihole_forwarding` Ansible role keeps `dns.hosts` empty and reports
drift if anything adds a record.

Where the jobs went:

| Was | Now |
|---|---|
| `inventory.yaml` → Pi-hole local records | Ansible inventories + `dns/extra-hosts.yml` → `pdns-sync.py inventory` → ns1 |
| Records clicked into the Pi-hole UI | PowerDNS-Admin |
| Two resolvers kept in step by script | One authoritative source, transferred to the secondary over TSIG |

Still true for any script that writes through the Pi-hole API:

> **Gotcha — Pi-hole app passwords can't do destructive API calls (open
> upstream bug).** Confirmed against v6.4.3: a session authenticated with a
> generated **app password** can `GET` fine but gets `403` on every
> `PUT`/`DELETE`, even with **Permit destructive actions via API** enabled in
> Settings. The same write succeeds instantly with the plain **admin
> password** (`pihole setpasswd`). The retired sync scripts used the admin
> password via `PIHOLE_PW_<host>` env vars for that reason, not a scoped app
> password — a real tradeoff (broader credential in a script). Re-check against
> the current Pi-hole release before relying on either behaviour.

---

## Quick reference

|                                      |                                                                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Primary resolver                     | `pihole` / `odroidxu4` — `10.79.10.250`, Docker container `pihole`                                                          |
| Secondary resolver                   | `pihole2` — `10.79.10.249`, LXC 108 on `dority` (`pct enter 108`)                                                           |
| DHCP subnet / pool                   | per VLAN; see [VLAN-SEGMENTATION.md](https://github.com/greenbeanorg/homelab-docs/blob/main/VLAN-SEGMENTATION.md)                                                         |
| DHCP option                          | OPNsense → Kea DHCP → DHCPv4 → Subnets → Options → code **6**, data `10.79.10.250, 10.79.10.249`                              |
| Rendered Kea config                  | `/usr/local/etc/kea/kea-dhcp4.conf` (generated — do not edit)                                                             |
| Test a resolver                      | `dig +short @10.79.10.250 example.com`                                                                                      |
| Test blocking                        | `dig +short @10.79.10.250 stats.g.doubleclick.net` → `0.0.0.0`                                                              |
| Search blocklists                    | `pihole -q --partial <domain>` (`--partial` is mandatory for HaGeZi)                                                      |
| What a host *actually* resolves with | `resolvectl status \| grep -A3 'DNS Servers'` (not `cat /etc/resolv.conf`)                                                 |
| List DHCP-known hosts                | `awk -F, 'NR>1 {print $2}' /var/db/kea/*.csv \| sort -u` (on OPNsense)                                                     |
| Primary container logs               | `cd /opt/pihole && docker compose logs --tail=50`                                                                         |
| Secondary version/update             | `pihole -v` / `pihole -up`                                                                                                |
| Rebuild gravity                      | `pihole -g` (or `docker exec pihole pihole -g` on the primary)                                                            |
| Change blocklists                    | `ansible/pihole-lists.yml` in homelab-automation, then run it                                                             |
| Config sync (other settings)         | Web UI → Settings → Teleporter (export primary → import secondary)                                                        |
| Is stray DNS redirected?             | `dig @9.9.9.9 pi.hole +short` → `10.79.10.250`                                                                            |
| Internal names                       | Forwarded to ns1/ns2 — [AUTHORITATIVE-DNS.md](https://github.com/greenbeanorg/homelab-docs/blob/main/AUTHORITATIVE-DNS.md); test `dig +short @10.79.10.250 ns1.greenbean.org` → `10.79.10.53` |
| Forwarding config (check / apply)    | `ansible-playbook -i ansible/inventory/dns.yml ansible/dns.yml --limit pihole --check` (drop `--check` to apply)          |
| Old local-zone scripts               | Retired — do not run ([§9](#9-local-zone-sync--retired))                                                                  |
| Upstream (both)                      | `127.0.0.1#5335` — local Unbound, not Quad9. Build/cutover: [UNBOUND.md](https://github.com/greenbeanorg/homelab-docs/blob/main/UNBOUND.md) |
| Test DNSSEC validation               | `dig @127.0.0.1 -p 5335 dnssec-failed.org` → `SERVFAIL`, no `ad` flag                                                     |
| Client renew (Linux)                 | `sudo dhclient -r && sudo dhclient`                                                                                       |
| Client renew (Windows)               | `ipconfig /release && ipconfig /renew`                                                                                    |
| Emergency upstream                   | Set option 6 to `9.9.9.9` on OPNsense                                                                                     |
