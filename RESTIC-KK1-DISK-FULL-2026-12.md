# Restic Repo Fills kk1 — Scratch Data in the Backup Source — 2026-12

Incident date: 2026-12-03 (detected and resolved the same day).
Affects: off-site restic backup (`truenas` → `kk1`), see `RESTIC-BACKUP.md`.

- **Source host:** `truenas` — `/mnt/tank/storage/important`
- **Repo host:** `kk1` (Oracle Cloud, WireGuard hub, `sftp:aba@10.99.0.1:/data`)
- **Status:** resolved — 93.55 GiB reclaimed, kk1 back to 51% used, scratch excluded going forward

---

## 1. Summary

kk1's root volume (194G, which also holds the restic repo) filled up.
The cause was a `scratch` directory of throwaway temporary files that had
been created inside `important`, the one dataset the nightly job backs up.
restic did exactly what it was told: the 2026-12-02 snapshot picked up the
scratch contents, and the next nightly run kept uploading until kk1 ran
out of space and the backup failed.

Nothing was wrong with restic, the repo, or the WireGuard path. The fix
was entirely about scope:

1. Remove scratch from the one snapshot that contained it (`restic rewrite`).
2. Delete the now-unreferenced data plus the failed run's partial uploads
   (`restic prune`).
3. Exclude scratch from future runs.

---

## 2. Why the job couldn't recover by itself

`restic_backup.sh` only runs `forget --prune` **after a successful
backup**:

```bash
if restic backup ... "$SOURCE"; then
    log "backup OK"
else
    log "FAILED: restic backup"
    exit 1          # prune never reached
fi
restic forget --prune ...
```

With the disk full, every backup fails, the script exits before pruning,
and the space never comes back. Once the repo outgrows its disk, it
stays stuck until someone cleans it up by hand.

There was also no alert. Backup success/failure isn't wired into Uptime
Kuma or ntfy yet (already listed as an open caveat in
`RESTIC-BACKUP.md`). That gap is why this was found by looking at the
disk rather than by a notification.

### Contributing factor: a data loop through kk1

On 2026-12-01, kk1 got an NFSv4 automount of `important` over WireGuard.
That makes kk1 both a client of the backup source and the host holding
the backup repo. Anything written into `important` from kk1 is sent back
to kk1 by the next nightly backup, as restic data on its own root disk.
A scratch area on that mount therefore counts against kk1's disk twice:
once in the round trip, and again in every snapshot it lands in.

---

## 3. Recovery procedure

Run the restic commands **on TrueNAS as `aba`**, the user the cron jobs
run as. That way you get the same SSH key to kk1 and the same
`RESTIC_CACHE_DIR`. Don't use `sudo`.

### 3.1 Pause the jobs

System Settings → Advanced → Cron Jobs: untick **Enabled** on both
`restic backup - important` and `restic check - important`. Otherwise the
check job could start mid-cleanup and contend for the repo lock.

### 3.2 Free headroom on kk1

`prune` has to write a new index before it can delete anything, so a 100%
full disk can block the cleanup itself:

```bash
# on kk1
sudo journalctl --vacuum-size=100M
```

That freed 1.8G of archived journals, which was plenty. `apt clean`
failed because `apt-get` (unattended upgrades) held the lists lock. It
was probably stuck on the full disk, so it was left alone to finish
rather than killed. **Never delete the apt lock file.**

### 3.3 Never `rm` inside the repo

restic stores data in pack files that mix many source files together, and
the index refers to them by hash. Deleting anything under `/data` on kk1
by hand corrupts the repo. Space is reclaimed only through `forget` /
`rewrite` + `prune`.

### 3.4 Find which snapshots contain scratch

```bash
source /mnt/tank/storage/aba/scripts/restic.env
restic unlock
restic snapshots
restic ls 6eb3e59f /mnt/tank/storage/important/scratch | head
```

`restic ls latest | grep scratch` looks hung on a repo this size. It
walks every tree over SFTP before `grep` sees a match. Passing the path
to `ls` limits the walk to that subtree.

You also don't need to search all 12 snapshots. The timeline narrows it
down: scratch was created on 12-01 in the afternoon, after that day's
00:00 snapshot, and the 12-03 run never wrote a snapshot. So only
`6eb3e59f` (2026-12-02 00:00) could contain it.

### 3.5 Rewrite the affected snapshot

```bash
restic rewrite --exclude /mnt/tank/storage/important/scratch --forget 6eb3e59f
```

```
excluding /mnt/tank/storage/important/scratch
saved new snapshot 3d33003d
removed old snapshot 6eb3e59f
modified 1 snapshots
```

`rewrite` keeps everything else in the snapshot (metadata, timestamps,
all non-scratch content) and only drops the excluded path. That's better
than `forget`ting the whole 12-02 snapshot, which would have thrown away
a day of good data.

### 3.6 Prune with minimal write overhead

```bash
restic prune --max-unused unlimited
```

`--max-unused unlimited` deletes only packs that are **completely**
unused and doesn't repack partly-used ones, so prune needs almost no
free space. The scratch data and the failed run's partial uploads were
all in fully-unused packs anyway:

```
to repack:             9 blobs / 392.222 KiB
to delete:        160041 blobs / 93.550 GiB
remaining:        344130 blobs / 93.937 GiB
unused size after prune: 127.440 MiB (0.13% of remaining size)
removing 5850 old packs
```

The whole prune took under two minutes. Leftover unused space was
0.13%, so a follow-up normal `restic prune` to repack mixed packs wasn't
worth running.

### 3.7 Verify

```bash
# on kk1
df -h /
# /dev/sda1  194G   99G   96G  51% /
```

That matches kk1's usage right after the original full backup
(`RESTIC-BACKUP.md` §2), which confirms the extra space was all scratch.

---

## 4. Prevention: script changes

Two changes to `restic_backup.sh` (the full current script is in
`RESTIC-BACKUP.md` §3.2):

```bash
restic unlock 2>/dev/null || true          # was: restic unlock --remove-all

if restic backup --verbose --compression max \
     --exclude "$SOURCE/scratch" \
     --exclude-if-present .nobackup \
     "$SOURCE"; then
```

- **`--exclude "$SOURCE/scratch"`** expands to the same absolute path
  restic records for the backup source, so the pattern matches. A bare
  `scratch` would match any directory with that name at any depth.
- **`--exclude-if-present .nobackup`** lets you exclude any directory by
  dropping an empty marker file in it (`touch <dir>/.nobackup`), with no
  script edit needed next time.
- **`unlock` without `--remove-all`.** `--remove-all` deletes *every*
  lock, including one held by a job that's still running. Backup runs at
  00:00 and the check at 03:00, so a backup that runs long (an unexpected
  large upload, like this one) could have its lock removed by the check
  job mid-run. Plain `unlock` removes only stale locks.

After the change, re-enable both cron jobs and confirm after the next
run:

```bash
restic ls latest /mnt/tank/storage/important/scratch    # should print nothing
```

---

## Honest caveats

- **This was found by looking, not by an alert.** A failed backup and a
  full off-site disk both went unnoticed until someone checked. Wiring
  the script's exit code to a Kuma Push monitor or healthchecks.io, plus
  a disk-usage check on kk1, would have caught this the same night.
  That's the real fix; the exclude only handles this one case.
- **The exclude is a patch, not the design fix.** Scratch space
  shouldn't live inside the backup dataset at all. The cleaner layout is
  a separate dataset (e.g. `tank/storage/scratch`) with its own NFS
  share for kk1, so nothing depends on an exclude rule staying in sync
  with where people put things.
- **kk1's disk has no headroom guard.** The repo and the OS share one
  194G volume, so a runaway backup can fill the root filesystem of the
  WireGuard hub itself. A dedicated block volume for `/data`, or at
  least a quota-style alert, would keep a backup problem from turning
  into a VPN-hub problem.
- The exact split of the 93.55 GiB between the 12-02 snapshot's scratch
  content and the 12-03 run's partial uploads wasn't measured before
  pruning.

---

## Quick reference

| Item                | Value                                                        |
| ------------------- | ------------------------------------------------------------ |
| Symptom             | kk1 root volume full; nightly restic backup failing          |
| Root cause          | Temp `scratch` dir inside the backed-up `important` dataset   |
| Why it stuck        | Script prunes only after a successful backup                  |
| Affected snapshot   | `6eb3e59f` (2026-12-02) → rewritten as `3d33003d`             |
| Headroom on kk1     | `journalctl --vacuum-size=100M` (freed 1.8G)                  |
| Remove from snapshot| `restic rewrite --exclude <path> --forget <id>`               |
| Reclaim space       | `restic prune --max-unused unlimited` (93.55 GiB, <2 min)     |
| After               | kk1 `/` 51% used, 96G free                                    |
| Prevention          | `--exclude "$SOURCE/scratch"`, `--exclude-if-present .nobackup` |
| Lock handling       | `restic unlock` (not `--remove-all`)                          |
| Never               | `rm` inside the repo; delete the apt lock file                |
| Open items          | backup alerting; scratch to its own dataset; kk1 disk guard   |
