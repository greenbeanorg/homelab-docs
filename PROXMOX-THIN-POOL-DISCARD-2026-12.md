# Getting Space Back from a Proxmox Thin Pool — 2026-12

**Status: fixed on `wu`. The setting is in place on `swearengen` and `garrett`, and applies
at each VM's next cold start.**

The router VM's disk was 89% allocated in the thin pool: about 114 GB of 128 GB. The router
itself was using 8.2 GB. The difference was old deleted data that the pool had never been
told it could drop. One disk option and one command took it to 8.9%.

| | Before | After |
| --- | --- | --- |
| Router VM's disk (128 GB) | 89% | 8.9% |
| Pi-hole container's disk (8 GB) | 36% | 23% |
| `wu`'s whole pool | 14.8% | 8.7% |

It came up while planning to move the router to a smaller drive
([ROUTER-HOST-REBUILD-2026-12.md](ROUTER-HOST-REBUILD-2026-12.md)). The router's compressed
backup for that move was 7.8 GB.

---

## 1. Why it happens

When a guest deletes a file, its filesystem marks those blocks as free in its own records.
The thin pool underneath can't see that. It still holds the old data and counts it as used.

The guest can tell the storage with a **discard** (also called TRIM or UNMAP). In Proxmox, a
VM's disk **ignores** discards unless the disk has `discard=on`. So two things are needed:

1. **The disk passes discards on:** `discard=on`.
2. **The guest sends them:** `fstrim.timer` on most Linux systems, `autotrim=on` on ZFS.

With only one of the two, nothing is freed, and nothing complains.

---

## 2. Spotting it

Compare what the pool thinks with what the guest thinks:

```bash
lvs pve                    # on the Proxmox host: Data% for each disk
df -h                      # in a Linux guest
zpool list                 # in a ZFS guest
```

A large gap is space you can get back.

---

## 3. The fix

Running `zpool trim` first changed nothing, because the disk didn't have `discard=on` and
QEMU dropped the requests.

```bash
# 1. On the host: repeat the VM's existing disk line with discard=on added
qm config 100 | grep scsi0
qm set 100 --scsi0 local-lvm:vm-100-disk-0,iothread=1,discard=on,size=128G

# 2. Restart it from the host. A reboot from inside the guest isn't enough
qm reboot 100

# 3. In the guest
zpool set autotrim=on zroot && zpool trim zroot      # ZFS
fstrim -av                                           # Linux

# 4. On the host, watch it fall
lvs pve/vm-100-disk-0
```

The trim runs in the background. Checking every so often showed 48.6%, 22.3%, 18.9%, then
8.9%, where it stopped.

**Containers don't need the option.** The host mounts their filesystem itself, so it can trim
them directly:

```bash
pct fstrim 1000            # 6.2 GiB trimmed
```

---

## 4. Checking the other hosts

This lists every VM disk without `discard=on`:

```bash
for h in swearengen garrett wu; do
  echo "== $h"
  ssh root@$h 'for id in $(qm list | awk "NR>1{print \$1}"); do
    qm config $id | grep -E "^(scsi|virtio|sata|ide)[0-9]+:" \
      | grep -v -e discard=on -e media=cdrom \
      | sed "s/^/$id /"
  done'
done
```

It found 20:

| Disks | What was done |
| --- | --- |
| 16 on `swearengen` and `garrett` | `discard=on` set |
| 2 templates | Left alone, so set it on VMs cloned from them |
| 1 OpenBSD VM | Left alone. OpenBSD's filesystem doesn't send discards |
| 1 VM about to be retired | Left alone |

The change waits until QEMU starts fresh, so the VMs keep running as they are. A host reboot
counts. `qm pending <id>` shows what's waiting.

---

## 5. Known limits

- **New VMs need it too.** It's a setting on each disk, off by default. Every `qm create` or
  `qm set` for a new disk should include `discard=on`.
- **If Terraform manages a VM, change it there.** Otherwise the next apply sees a difference
  and may undo it.
- **A thin pool can still be overcommitted.** This lowers what's used. It doesn't stop the
  disks from adding up to more than the pool has.
- **The space on `swearengen` and `garrett` hasn't been measured** before and after.

---

## 6. Quick reference

| Need | Command |
| --- | --- |
| Allocation per disk | `lvs pve` |
| Does a disk pass discards? | `qm config <id> \| grep discard` |
| Turn it on | `qm set <id> --scsi0 <existing line>,discard=on`, then `qm reboot <id>` |
| Changes waiting for a restart | `qm pending <id>` |
| Trim a Linux guest now | `fstrim -av` |
| Trim a ZFS guest now | `zpool trim <pool>` |
| Trim a container | `pct fstrim <id>` on the host |
