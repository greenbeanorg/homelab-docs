# NetBox: a network record that is checked every day

NetBox holds the addresses, VLANs, hardware, guests, cables and UPS power for the home
network. It is loaded from files in Git, the Ansible inventories and the live Proxmox hosts,
and a daily check alerts when the record and reality differ.

| | |
|---|---|
| **Status** | Running. Built and tested 2026-12-25 |
| **Host** | `ellsworth` (10.79.20.111, Fedora 44, Docker), port 8000 |
| **Version** | NetBox 4.7.8, PostgreSQL 18, Valkey 9.1, images pinned by digest |
| **Holds** | 39 guests, 20 machines and devices, 7 VLANs, 9 prefixes, plus cables and power |
| **Code** | [homelab-automation](https://github.com/greenbeanorg/homelab-automation): role `ansible/roles/netbox`, loaders in `netbox/` |

Related: [MONITORING.md](MONITORING.md) (probes and alerts),
[AUTHORITATIVE-DNS.md](AUTHORITATIVE-DNS.md) (uses the same inventories),
[VLAN-SEGMENTATION.md](VLAN-SEGMENTATION.md) (the network it describes).

---

## 1. Why it was rebuilt

The first install, in August 2026, was filled once from a hand-written YAML file and then
left alone. A read-only look at it in December found:

- **It had been down for almost four months and nothing noticed.** The containers stopped on
  August 30, had no restart policy, and nothing was monitoring them.
- **It described a network that no longer existed:** the old flat address range, no VLANs, and
  hosts that had since been retired or renamed.
- **24 of its 32 machines had no address.**
- **The database, cache and token secrets were the shipped example values,** and Docker
  published the port past the host firewall.
- **There was no backup.**

Its change log showed nothing had ever been entered by hand, so there was nothing to migrate.
It was rebuilt from scratch.

The lesson behind the new design: a record nobody checks goes stale without anyone seeing it.
So the check matters as much as the data.

---

## 2. Design

```
network.yml, hosts.yml, cables.yml ─┐
Ansible inventories ────────────────┼─► loaders on merrick ─► NetBox on ellsworth
live Proxmox hosts (read-only) ─────┘       │
                                            │
                     drift check, daily 08:00 ─► healthchecks.io ─► phone
```

| Question | Decision |
|---|---|
| Who owns what? | NetBox records prefixes, VLANs, hardware and cabling. Ansible keeps host config, DNS and monitoring targets |
| Why doesn't NetBox drive DNS and monitoring? | They already work from Git, with review and CI. Making them depend on a database on one VM would add a failure point |
| What identifies a host? | Its short name. VMIDs are not unique across standalone Proxmox hosts: 961 was a different guest on two of them |
| What counts as accurate? | Name, Proxmox host, running or stopped, and address with prefix length all match |
| Can the sync delete? | No. It lists leftovers for a person to remove |
| What does an unreachable Proxmox host mean? | "Not checked", never "its guests are gone" |

---

## 3. Install

```bash
ansible-playbook netbox.yml --check --diff -K     # from ansible/ on the control node
ansible-playbook netbox.yml -K
```

- **Secrets** are five random 64-character values in a gitignored `secrets.yml`. The role
  refuses to run if one is missing. The admin account is created by hand, so its password is
  in no file.
- **The web app uses host networking,** so firewalld's rules apply to it. Only the admin
  machines and the monitoring host are allowed in. The rules are added before the containers
  start.
- **PostgreSQL and both Valkeys listen on `127.0.0.1` only.**
- **The health check allows 15 minutes for a first start.** Creating the tables took over 5
  minutes here, and the shipped limit is 90 seconds. The worker waits for the web app to be
  healthy, so a short limit can leave it created but never started.

---

## 4. Loading the data

| Loader | Reads | Loads |
|---|---|---|
| `load-network.py` | `network.yml` | Site, VLANs, prefixes, DHCP ranges, gateways |
| `load-hosts.py` | `hosts.yml`, the Ansible inventories, the Proxmox API | Machines, guests, interfaces, addresses |
| `load-cables.py` | `cables.yml`, the Proxmox API for card names | Switch ports, cables, UPS outlets |

```bash
./load-hosts.py            # show what would change
./load-hosts.py --apply    # write, then read everything back
```

Run them in that order the first time. With `--apply`, a loader ends by comparing everything
again and prints `PASS` only if nothing is left to change.

- **The NetBox account cannot delete.** That is a permission in NetBox, not a promise in the
  script. The Proxmox account is read-only (`PVEAuditor`).
- **Addresses are taken in order of trust:** what the guest itself reports, then its Proxmox
  config, then Ansible. If the guest and Ansible disagree, the loader prints `CONFLICT` and
  leaves the address alone.
- **Descriptions, comments and tags are never overwritten,** so notes made in NetBox are safe.

The loaders were tested against a real NetBox with faults planted in it. That found bugs an
earlier mock had missed, including one where VLANs lost their site.

---

## 5. The drift check

`drift-check.sh` runs all three loaders with `--check` every morning from a systemd timer, and
sends the output to healthchecks.io. A run takes about 35 seconds.

| Alerts on | Doesn't alert on |
|---|---|
| Anything new, gone, moved, renamed or re-cabled | A guest that was only started or stopped. It is recorded |
| An address that disagrees with Ansible | A running guest in no inventory. It is noted in the output |
| A Proxmox host that can't be checked | |
| NetBox being down, or the check not running | |

It never fixes drift. Something unexpected may be a mistake, and copying it into the record
would hide it.

---

## 6. Monitoring

Prometheus probes the login page every 30 seconds. **A plain page check is not enough:** NetBox
caches its settings in Valkey, so the login page still returned `200` with PostgreSQL stopped.

The probe sends a made-up session cookie. NetBox has to look it up in the database, so the
request fails when the database is down. It needs no account and writes nothing.

```yaml
netbox_login:
  prober: http
  timeout: 15s
  http:
    preferred_ip_protocol: ip4
    headers:
      Cookie: sessionid=blackboxprobe00000000000000000000
    fail_if_body_not_matches_regexp: ['name="username"']
```

---

## 7. Backup and restore

`host-backup.sh` dumps the database every night and sends it to the NAS with the config and
uploaded media. Seven days are kept, and the off-site backup picks them up from there.

`netbox-restore-test.sh` restores a dump into a throwaway PostgreSQL with no network, then
compares it with the live database: rows in every table, plus triggers, functions, indexes,
constraints and extensions. Schema objects are included because a restore can finish without
errors and still be missing some. The NetBox 4.7.1 release notes describe 4.7.0 dumps that
could restore without some of their triggers.

---

## 8. Tests

All on 2026-12-25:

| Test | Result |
|---|---|
| Unlisted VM created on a Proxmox host | Named by the drift check; phone alert within a minute of the run |
| Address changed by hand in NetBox | Named by the drift check; phone alert within a minute of the run |
| PostgreSQL stopped for 5 minutes | Phone alert before the restart. All five containers healthy 30 seconds after it |
| Restore from the NAS copy | Identical to the live database, triggers included |
| Access from machines not on the list | Refused. The databases can't be reached from other hosts |

---

## 9. Known limitations

- **The router's and switches' own settings are not checked.** While collecting the DHCP ranges
  for NetBox, four of the five DHCP networks turned out not to be handing out both Pi-holes.
  That was found by reading the config, and this check would not have caught it.
- **Four guests have no guest agent,** so their addresses come from Ansible unconfirmed.
- **Some switch details are missing:** VLAN settings on four ports of the sunroom switch, and
  port numbers on the small office switch.
- **healthchecks.io alerts only when a check goes from up to down.** New drift while the check
  is already red sends nothing, so it has to be cleared promptly.
- **The probe does not cover the worker container,** which runs background jobs.
- **A restore over the live database has not been rehearsed,** only into a test one.

---

## Quick reference

Run the loaders from `netbox/` in `homelab-automation` on `merrick`.

| Task | How |
|---|---|
| See what differs | `./drift-check.sh` |
| New, moved or resized guest | `./load-hosts.py`, then `--apply` |
| New machine | Edit `hosts.yml`, then `./load-hosts.py --apply` |
| New VLAN or DHCP range | Edit `network.yml`, then `./load-network.py --apply` |
| Moved cable | Delete the old cable in NetBox, edit `cables.yml`, then `./load-cables.py --apply` |
| Remove something | Take it out of the file, delete it in NetBox, then `./drift-check.sh` |
| Container status | `sudo docker ps -a --filter name=netbox-app` on `ellsworth` |
| Back up now | `sudo systemctl start host-backup.service` on `ellsworth` |
| Upgrade | Back up, change the tag and digest in `ansible/roles/netbox/defaults/main.yml`, run the playbook, run the drift check |
