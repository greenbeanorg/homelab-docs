# Restic Off-Site Backup — TrueNAS → kk1 (Oracle Cloud), via WireGuard

Off-site backup of TrueNAS bulk storage using `restic`, targeting an SFTP repo
on the WireGuard hub (`kk1`, Oracle Cloud Ampere A1) over the overlay network
rather than the public internet.

- **Source host:** `truenas` (TrueNAS SCALE VM, VMID 1000)
- **Repo host:** `kk1` (Oracle Cloud, WireGuard hub, overlay `10.99.0.1`)
- **Status:** live — backup and check both scheduled, with phone alerts
- **Restore tested:** 2026-12-10, one 59 MB folder, identical to the source (§6)
- **Date:** built September 2026; alerts and restore test added December 2026

---

## 1. Why this replaced the previous setup

The original restic pipeline ran from `swearengen`, exporting Proxmox/OPNsense/
Home Assistant configs into a local staging directory and backing up *that*
directory to a remote VPS. It broke after the mdadm→ZFS migration (see
`TRUENAS.md`) and was never re-pointed.

Rather than repair the old pipeline in place, backups were rebuilt from
scratch, scoped narrowly, and moved to run directly from TrueNAS:

- **TrueNAS is the actual data source** — running the job there removes a
  hop (swearengen no longer needs to be in the path at all) and one less
  thing that can silently break the chain.
- **The old `/data` repo on kk1 predated the ZFS migration** and was not
  trusted — renamed aside (`/data.old-YYYY-MM-DD`) rather than deleted
  outright, and a fresh repo was `restic init`'d in its place.
- **The public-IP repo target was replaced with the WireGuard overlay
  address** (`10.99.0.1`) — traffic now stays inside the existing
  hub-and-spoke tunnel, so the SFTP/SSH endpoint on kk1 never needs to be
  reachable from the open internet, and restic's own encryption sits on
  top of the tunnel encryption.
- **Scope was narrowed on purpose.** The old script backed up five
  different hosts' configs; this one backs up a single TrueNAS dataset
  (`/mnt/tank/storage/important`). Proxmox/OPNsense/Home Assistant config
  export was left as separate work (see Honest caveats for where it stands).

---

## 2. Repo location & connection

```
RESTIC_REPOSITORY="sftp:aba@10.99.0.1:/data"
```

`10.99.0.1` is kk1's WireGuard overlay address (the hub, per the existing
hub-and-spoke VPN topology). SSH key auth is already in place from TrueNAS to
kk1; no password prompt.

**Capacity — checked, currently fine.** kk1's root volume (`/dev/sda1`, 194G)
sat at 51% used / 95G free after the first full backup landed (108.166 GiB
added, 92.757 GiB stored post-compression). No dedicated block volume was
needed. Revisit if `important` grows substantially — `restic stats` gives
current repo size; `df -h` on kk1 gives headroom.

---

## 3. Scripts

All under `/mnt/tank/storage/aba/scripts/` on TrueNAS — deliberately kept on
the pool, not in `/etc` or `/root`, since TrueNAS SCALE manages its own OS via
boot environments and anything dropped outside the pool is not guaranteed to
survive an upgrade. Same reasoning applies to scheduling (§5).

Since 2026-12-11 both scripts also source `restic_metrics.sh`, which logs each
run and records its result for Prometheus (§7). The listings below leave that
out; the backup, prune and check commands didn't change.

### 3.1 `restic.env`

```bash
export RESTIC_REPOSITORY="sftp:aba@10.99.0.1:/data"
export RESTIC_PASSWORD_FILE="/mnt/tank/storage/aba/.config/restic/password"
export RESTIC_CACHE_DIR="/mnt/tank/storage/aba/.cache/restic"
```

`RESTIC_CACHE_DIR` is deliberately on the pool, not `/var/cache` — the boot
pool is small and reserved for the OS; cache contents are regenerable, but
there's no reason to spend boot-pool space on them.

Password file permissions: `chmod 600`.

### 3.2 `restic_backup.sh`

```bash
#!/bin/bash
set -uo pipefail

source /mnt/tank/storage/aba/scripts/restic.env
[[ ! -r "$RESTIC_PASSWORD_FILE" ]] && { echo "ERROR: RESTIC_PASSWORD_FILE missing or unreadable"; exit 1; }
mkdir -p "$RESTIC_CACHE_DIR"

SOURCE=/mnt/tank/storage/important

log() { printf '%s %s\n' "$(date '+%F %T')" "$*"; }

restic unlock 2>/dev/null || true

if restic backup --verbose --compression max \
     --exclude "$SOURCE/scratch" \
     --exclude-if-present .nobackup \
     "$SOURCE"; then
    log "backup OK"
else
    log "FAILED: restic backup"
    exit 1
fi

restic forget --prune --keep-daily 7 --keep-weekly 4 --keep-monthly 6
log "done"
```

**Exclusions (added 2026-12).** `$SOURCE/scratch` is excluded, and any
directory containing an empty `.nobackup` file is skipped. `unlock` no
longer uses `--remove-all`, so it can't delete a lock held by a job that's
still running. Background in `RESTIC-KK1-DISK-FULL-2026-12.md`: a scratch
directory inside `important` filled kk1's disk.

Retention (`--keep-daily 7 --keep-weekly 4 --keep-monthly 6`) is deliberately
lighter than the old swearengen script's config-backup policy
(`--keep-daily 30 ... --keep-within 90d`) — that policy suited fast-changing,
small configs; this is a slower-moving bulk dataset, where weekly/monthly
coverage matters more than 30 days of near-identical dailies.

### 3.3 `restic_check.sh`

```bash
#!/bin/bash
set -uo pipefail

source /mnt/tank/storage/aba/scripts/restic.env
[[ ! -r "$RESTIC_PASSWORD_FILE" ]] && { echo "ERROR: RESTIC_PASSWORD_FILE missing or unreadable"; exit 1; }

log() { printf '%s %s\n' "$(date '+%F %T')" "$*"; }

log "starting restic check"

if restic check --read-data; then
    log "restic check OK"
    exit 0
else
    log "restic check FAILED"
    exit 1
fi
```

`--read-data` actually re-reads and verifies backed-up data from the repo, not
just repo metadata — the only way to be sure a backup is real and not just
"restic said done."

---

## 4. Testing sequence used

1. Renamed old `/data` on kk1 aside, created a fresh empty one.
2. `source restic.env && restic init` from TrueNAS — confirmed against the
   new WireGuard-only target.
3. `restic snapshots` — confirmed empty/healthy fresh repo.
4. `restic backup --dry-run --verbose --compression max` against the full
   source dataset — validated paths/permissions without writing or touching
   kk1's disk.
5. First real backup run by hand (not the wrapper script) inside a long-lived
   session to survive an SSH drop across a run long enough to outlast a home
   WAN uplink: 257,649 files / 122.115 GiB scanned, all new, 6h11m,
   108.166 GiB added / 92.757 GiB stored (~14% compression).
6. `restic_check.sh` run against the fresh repo — `restic check --read-data`,
   5,630 packs, **no errors found** (52m34s — re-reads all data from kk1 over
   the WAN link, so this is the slow, thorough check, not a quick one).
7. `restic_backup.sh` (the actual wrapper, not the raw command) run by hand
   to confirm the script itself works end-to-end — env sourcing, password
   file check, unlock, backup, forget/prune, under the account cron will
   run as. Second run found the parent snapshot and completed incrementally
   in 16 seconds (8 files changed, rest unmodified) — confirms steady-state
   nightly runtime will be seconds, not hours.
8. Both scripts wired into TrueNAS's Cron Job UI (System Settings → Advanced
   → Cron Jobs) — not a hand-edited `crontab -e`, for the same
   boot-environment survival reasoning as §3.

### Dry-run performance note

The initial dry-run estimated ~51 minutes for the full dataset.
`zpool iostat tank 2` during the run showed 1–2.7K read IOPS at only
80–170MB/s bandwidth — small, scattered reads rather than large sequential
ones, meaning the run was **disk-seek-bound on the RAIDZ1 array**, not
CPU/hashing-bound. Concluded not worth tuning (`--read-concurrency`,
`GOMAXPROCS`) for a one-time full scan — confirmed correct in practice: the
second (incremental) run took 16 seconds, since restic's change-detection
means every subsequent backup only re-reads files that actually changed.

---

## 5. Scheduling

Scheduled through **TrueNAS's own Cron Job UI**, not a hand-edited
`crontab -e` — the same boot-environment survival reasoning as §3.
`restic_backup.sh` runs on the primary (daily) schedule; `restic_check.sh`
runs separately and less frequently (weekly) and offset from the backup time
so the two don't overlap and fight over the repo lock.

| Job | Schedule |
| --- | --- |
| `restic_backup.sh` | Daily, 00:00 |
| `restic_check.sh` | Sunday, 03:00 |

---

## 6. Restoring

`restic check --read-data` proves the repo is readable. It doesn't prove the
files come back, so that was tested separately.

**Test, 2026-12-10.** One folder was restored next to the live data and compared
with the original. Run on TrueNAS as `aba`, without `sudo`:

```bash
F=/mnt/tank/storage/important/Hohenwald
( source /mnt/tank/storage/aba/scripts/restic.env
  restic restore latest --no-lock --target /mnt/tank/storage/aba/restore-test --include "$F" )
diff -r "$F" "/mnt/tank/storage/aba/restore-test$F" && echo "RESTORE TEST PASSED: identical"
rm -r /mnt/tank/storage/aba/restore-test
```

| | Result |
| --- | --- |
| Snapshot | `d125ad49` |
| Restored | 58.684 MiB in 2 s |
| `diff -r` against the source | Identical |

- **Restore to a separate folder, never over the live data.** `--target` does
  that, and restic recreates the full path underneath it.
- **Use a folder that hasn't changed since the snapshot,** or `diff` reports
  real edits as failures.
- **`du` can mislead.** The copy showed 16M against 59M for the source, because
  ZFS compressed it. `du --apparent-size` compares the real sizes.

**What this doesn't prove:** how long a full restore takes. That would be more
than 100 GB coming back over the internet, and it hasn't been tried.

---

## 7. Alerts

On 2026-12-03 a backup failed because kk1's disk was full, and nothing said so
([RESTIC-KK1-DISK-FULL-2026-12.md](RESTIC-KK1-DISK-FULL-2026-12.md)). The jobs
now report to Prometheus, and these alerts reach a phone:

| Alert | Fires when |
| --- | --- |
| `ResticJobFailed` | The last backup or check failed |
| `ResticBackupStale` | No good backup for 26 hours |
| `ResticCheckStale` | No good check for 8 days |
| `ResticPruneFailed` | Old snapshots couldn't be pruned |
| `ResticBackupMetricsMissing`, `ResticCheckMetricsMissing` | A job stopped reporting |

The two "stale" alerts matter most, because they also catch a job that never ran.

**Tested** by running the real backup script with a fake `restic` that fails.
`ResticJobFailed` reached the phone in about 2 minutes, and `ResticBackupStale`
followed. The setup is in [MONITORING.md](MONITORING.md), section 4.5.

---

## Honest caveats

- **Config backups are only partly rebuilt.** The wiki server, the office UPS
  server and NetBox have nightly jobs that copy their data into `important`, and
  Home Assistant writes its own backups there. The OPNsense config was copied by
  hand on 2026-12-24. There is no scheduled OPNsense or Proxmox export yet.
- **`important/homeassistant` is its own ZFS dataset.** It still has to be
  confirmed in a restic snapshot.
- **The restore test is manual** and has been run once. A monthly run with its
  own alert would be better.
- **An empty backup would look like a success.** If the source path were wrong or
  everything were excluded, no alert would fire.
- **A pre-existing rootfs-style mirror of `swearengen`** (`/etc`, `/root`,
  live-patch state, SSL cert bundles) was found living inside
  `important/backup/swearengen/` — origin and freshness unconfirmed as of
  this writing; may be a stale leftover from an earlier, unrelated backup
  approach. Not investigated yet; flagged here so it isn't lost track of.
- Retention values (`7/4/6`) are a starting guess, not derived from any
  actual RPO requirement — revisit once real usage patterns on `important`
  are observed over a few months.

---

## Quick reference

| Item              | Value                                                |
| ----------------- | ----------------------------------------------------- |
| Source            | `truenas` — `/mnt/tank/storage/important`             |
| Repo              | `sftp:aba@10.99.0.1:/data` (kk1, via WireGuard)       |
| Scripts           | `/mnt/tank/storage/aba/scripts/` (pool, not `/etc`)   |
| Env file          | `restic.env`                                          |
| Password file     | `~/.config/restic/password` (chmod 600)               |
| Cache dir         | `~/.cache/restic` (pool, not boot pool)               |
| Retention         | 7 daily / 4 weekly / 6 monthly                        |
| Exclusions        | `$SOURCE/scratch`, any dir with `.nobackup`           |
| Scheduling        | TrueNAS Cron Job UI — live                            |
| First backup      | 122.115 GiB scanned, 92.757 GiB stored, 6h11m         |
| Incremental       | ~16s for a typical daily delta                        |
| Integrity check   | `restic check --read-data` passed, 0 errors           |
| Restore test      | 58.684 MiB, identical to the source (2026-12-10, §6)  |
| Alerts            | Failed, stale, missing or prune failure → phone (§7)  |
| Open items        | Scheduled restore test; full-restore time; OPNsense and Proxmox export; confirm `important/homeassistant`; swearengen rootfs origin |
