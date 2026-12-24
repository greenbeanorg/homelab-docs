# Moving a Rocky Linux VM from ESXi to Proxmox by Hand — 2026-12

**Status: complete, 2026-12-18. Lab VM.**

Proxmox has an import wizard for ESXi, and
[VSPHERE-NESTED-LAB.md](VSPHERE-NESTED-LAB.md) covers it. This is the manual route:
copy the disk, import it, attach it. It's what you need when the wizard can't reach
the source, and it shows what the wizard hides.

Two things break on an Enterprise Linux guest, and neither is a fault in the copy:

1. **It doesn't boot**, because the initramfs has no driver for the new disk
   controller.
2. **It comes up on the wrong IP address**, because the network profile is tied to
   the old interface name.

Checks on the running VM predicted both, and they were left in on purpose to see the
failures and recover from them. Section 6 is how to avoid both.

| Step | Time |
| --- | --- |
| Copy 16 GB from ESXi | 3 m 29 s (78.4 MB/s) |
| Import to qcow2 | 2 m 49 s |
| Total outage, both failures included | 23 m 52 s |

The outage includes stopping to study each failure, so it isn't a target. The copy
and import times are the useful numbers.

---

## 1. The VM

| | On ESXi | On Proxmox |
| --- | --- | --- |
| Name | `mig-rocky01` | VM 302 |
| OS | Rocky Linux 9.9, LVM root on XFS | Same |
| Firmware | UEFI, Secure Boot on | OVMF, pre-enrolled keys |
| Disk controller | VMware Paravirtual (`vmw_pvscsi`) | VirtIO SCSI single (`virtio_scsi`) |
| NIC | `vmxnet3`, seen as `ens34` | VirtIO, seen as `ens18` |
| MAC and address | `10.79.60.72`, static | Both kept |
| Size | 1 vCPU, 2 GB, 16 GB thin disk | Same |

---

## 2. Before: predict the breaks

Read-only, while the VM still runs on ESXi:

```bash
lsmod | grep -E 'vmw_pvscsi|vmxnet3'
sudo lsinitrd | grep -E 'pvscsi|virtio'                                      # normal boot image
sudo lsinitrd /boot/initramfs-0-rescue-*.img | grep -E 'pvscsi|virtio_scsi'  # rescue image
sudo grep -rHE 'interface-name|mac-address' /etc/NetworkManager/system-connections/
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS; mokutil --sb-state
```

| Found | What it means |
| --- | --- |
| Normal initramfs: `vmw_pvscsi`, no `virtio_scsi` | It won't find its disk on Proxmox |
| Rescue initramfs: both drivers | There's a way back in |
| Profile has `interface-name=ens34` and no MAC | It won't match the new NIC |

**Why Rocky and not Ubuntu?** dracut on Enterprise Linux builds a *host-only*
initramfs, with drivers for the hardware it sees at build time. An Ubuntu VM moved the
same week had a generic one, so it booted, and only its network broke.

---

## 3. Copy, import, attach

Create VM 302 first with matching firmware, no disk, and the **source VM's MAC** on its
NIC. Check that the source has no snapshots.

**1. Test the path with the small descriptor file**, before any downtime:

```bash
# on the Proxmox node
mkdir -p /mnt/pve/nfs-lab/staging-302
scp root@10.79.60.61:/vmfs/volumes/datastore1/mig-rocky01/mig-rocky01.vmdk /mnt/pve/nfs-lab/staging-302/
cat /mnt/pve/nfs-lab/staging-302/mig-rocky01.vmdk
```

`parentCID=ffffffff` confirms there's no snapshot chain. `RW 33554432` is the size in
512-byte sectors: 17,179,869,184 bytes, which the copied data file has to match exactly.

**2. Power off the source, confirm it, then copy the data.** The outage starts here.

```bash
ssh -t aba@10.79.60.72 'sudo poweroff'
ssh root@10.79.60.61 'vim-cmd vmsvc/power.getstate $(vim-cmd vmsvc/getallvms | grep mig-rocky01 | cut -d" " -f1)'
# on the Proxmox node, only once it says "Powered off"
scp root@10.79.60.61:/vmfs/volumes/datastore1/mig-rocky01/mig-rocky01-flat.vmdk /mnt/pve/nfs-lab/staging-302/
ls -ls /mnt/pve/nfs-lab/staging-302/
```

**3. Import**, pointing at the descriptor and not the flat file:

```bash
qm disk import 302 /mnt/pve/nfs-lab/staging-302/mig-rocky01.vmdk nfs-lab --format qcow2
qm config 302 | grep unused
```

**4. Attach**, using the name `unused0` printed:

```bash
qm set 302 --scsi0 nfs-lab:302/vm-302-disk-0.qcow2 --boot order=scsi0
```

- `scp` sends empty space as real zeros, so the staged file takes the full 16 GB. The
  import made it sparse again: 2.7 GB used.
- Don't guess the volume name. `disk-1` seemed likely, because the EFI disk was already
  `disk-0`. But that one is `.raw`, so the `.qcow2` became `disk-0` too.

---

## 4. Break 1: no root disk

GRUB and the kernel loaded, then the boot sat at `Starting dracut initqueue hook...` for
about three minutes, and ended in an emergency shell with warnings that
`/dev/mapper/rlm-root` didn't exist.

**GRUB loading is the clue.** The firmware had just read that disk, so the disk, the copy
and the import were all fine. The fault had to be in what Linux could see:

```bash
cat /proc/partitions                          # empty: no disk at all
cat /sys/bus/virtio/devices/*/modalias        # d00000008: the SCSI controller is there
ls /usr/lib/modules/*/kernel/drivers/scsi/    # vmw_pvscsi, no virtio_scsi
```

The controller was there. Its driver wasn't.

**Fix.** `reboot -f`, pick the `0-rescue` entry in GRUB, log in, and rebuild the normal
image:

```bash
echo 'add_drivers+=" virtio_scsi virtio_blk virtio_net "' | sudo tee /etc/dracut.conf.d/virtio.conf
sudo cp -a /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r).img.vmware
sudo dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
sudo lsinitrd /boot/initramfs-$(uname -r).img | grep virtio_scsi    # must be listed before rebooting
sudo reboot
```

- The spaces inside the quotes matter: dracut joins these lists as plain text.
- The config file, not only the rebuild, is what makes later kernel updates include the
  drivers.
- Afterwards, `cat /proc/cmdline` has to name the normal kernel. Booting rescue again
  looks like success too.

---

## 5. Break 2: up, but at the wrong address

The VM answered SSH, at `10.79.60.102`. No profile matched `ens18`, so NetworkManager
created a default one and took a DHCP lease. The prediction had been no address at all.

That's worse than being down. The server looks healthy, while DNS, firewall rules and
monitoring all point at an address nobody is using. A check after a migration has to
confirm the **expected** IP, not just that something answers.

**Fix.** Match on the MAC, which was kept, instead of the name, which depends on the
hypervisor:

```bash
sudo nmcli con modify ens34 connection.id lan connection.interface-name "" 802-3-ethernet.mac-address <mac>
sudo nmcli con up lan          # an SSH session on the old address ends here
```

---

## 6. Doing it without the breaks

Make both changes **while the VM is still on VMware**:

1. Add `/etc/dracut.conf.d/virtio.conf` and rebuild the initramfs.
2. Match the network profile on the MAC.
3. Reboot on VMware, to prove neither change did any harm.
4. Check `lsinitrd` for `virtio_scsi`. If it isn't there, the VM isn't ready to move.

With that done and the commands scripted, this VM should take 7 to 8 minutes. That's an
estimate from the copy and import times. This order hasn't been run end to end.

---

## 7. Checked afterwards

The guest agent went in last, and it only appears after a full stop and start, which also
made it a cold-boot test of both fixes:

```bash
qm set 302 --agent enabled=1 && qm shutdown 302 --timeout 120 && qm start 302
```

| Check | Result |
| --- | --- |
| Address | `10.79.60.72` on `ens18` |
| Profile | `lan`, with no leftover default connection |
| Secure Boot / SELinux | Enabled / Enforcing |
| Guest agent | Answering |
| Failed units | 0 |

**Rollback:** shut down VM 302 and start the original, which was never changed. They share
an IP and MAC, so never run both. Anything written after the cutover is lost, so agree on
a deadline before starting.

---

## 8. Lessons

- **The dracut shell asked for no password**, although root was locked on this VM. Treat
  access to a hypervisor's console as root access to its guests.
- **`grep 'virtio|pvscsi'` without `-E` finds nothing**, because it searches for a literal
  `|`. A bad pattern looks exactly like a clean result.
- **Most of the outage was avoidable work.** The disk was moved in under seven minutes.
  The rest was fixing things that could have been fixed the day before.

---

## 9. Quick reference

| Symptom | Cause | Fix |
| --- | --- | --- |
| Stops at the dracut initqueue, then an emergency shell | No `virtio_scsi` in the initramfs | Boot `0-rescue`, add the drivers, `dracut -f` |
| No rescue entry | — | Boot the installer ISO in rescue mode, `chroot`, then the same fix |
| Up, but on a DHCP address | Profile tied to the old interface name | Match on the MAC |
| `volume ... does not exist` when attaching | Guessed the disk name | Use the name `unused0` shows |
| Agent doesn't answer after enabling it | The VM was only rebooted | Full stop and start |
