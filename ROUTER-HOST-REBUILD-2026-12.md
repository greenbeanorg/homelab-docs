# Rebuilding the Router's Proxmox Host with a Rehearsed Cutover — 2026-12

**Status: complete. Cut over on 2026-12-24.**

`wu` is the small Proxmox host that runs the OPNsense router VM. Everything
in the house depends on it: internet, DHCP and routing between VLANs. It
needed a fresh install on a smaller drive, and its RAM was wanted elsewhere.

The first plan did all the work during the outage and allowed 1 to 2 hours.
The one actually used built and tested the replacement in advance, inside a VM
on another host, so the outage was only the hardware swap.

| | First plan | What happened |
| --- | --- | --- |
| Proxmox install, updates, config | During the outage | The day before, router up |
| Router VM restore | During the outage | Beforehand, router up |
| First boot of the restored router | During the outage | Tested the day before, isolated |
| Routing outage | 1 to 2 hours, estimated | 6.5 minutes, measured by Prometheus |
| Way back | Old drive | Old drive, untouched |

- **Hosts:** `wu` (ODROID-H3, router), `dority` (HP EliteDesk 800 G4 Mini)
- **Drives:** `wu` moved from a 2 TB NVMe to a 256 GB NVMe
- **RAM:** `wu`'s 2x16 GB went to `dority`; `dority`'s 2x8 GB went to `wu`

---

## 1. The idea

The new drive was already sitting in `dority`'s second M.2 slot. Passed
through to a VM as a PCI device, it behaves like the drive in a real machine:

```text
dority (Proxmox)
  └── VM 995 "wu-build"  ← new NVMe passed through as a PCI device
        └── Proxmox, installed as "wu"
              └── VM 100 opnsense, restored from the live router
```

Proxmox could be installed, updated and configured on the real drive while the
old router kept working. On the day, the drive just moved to its new machine.

**Why PCI passthrough and not a raw disk:** both installs use a volume group
called `pve`. With a raw disk, `dority`'s own LVM could see the second one.
Passed through as a PCI device, the drive disappears from the host.

Before anything else, check that the drive is alone in its IOMMU group, and
that it isn't the one the host runs on:

```bash
for n in /sys/class/nvme/nvme*; do
  a=$(cat $n/address)
  g=$(basename "$(readlink /sys/bus/pci/devices/$a/iommu_group)")
  echo "== $(basename $n) | $(cat $n/model) | $a | IOMMU group $g"
  for d in /sys/kernel/iommu_groups/$g/devices/*; do lspci -nns "$(basename $d)"; done
done
```

---

## 2. Building the replacement

```bash
qm create 995 --name wu-build --ostype l26 --machine q35 --bios ovmf \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=0 \
  --cpu host --cores 4 --memory 6144 --balloon 0 \
  --scsihw virtio-scsi-single --net0 virtio,bridge=vmbr0 \
  --ide2 local:iso/proxmox-ve_9.3-1.iso,media=cdrom \
  --hostpci0 0000:01:00.0,pcie=1 \
  --boot 'order=hostpci0;ide2' --onboot 0
```

- **Match the firmware.** `wu` boots UEFI, so the VM uses OVMF.
- **Install with a temporary address** (`10.79.10.99`). The real `wu` was
  still using its own.
- **Turn off network interface name pinning** in the installer. With it on,
  the ports are named `nic0` and `nic1`, and the old
  `/etc/network/interfaces` no longer matches.
- **Check for the UEFI fallback loader**, `EFI/BOOT/BOOTX64.EFI`. The boot
  entry created during the install lives in the VM's firmware, so the real
  machine has to find the drive without it.

The rest was carried over from the old host: users, SSH keys, NUT client
config, the monitoring API token and the CPU governor unit. node_exporter went
on with the same Ansible play as every other host, pointed at the temporary
address:

```bash
ansible-playbook -i inventory.yml site.yml --limit wu -e ansible_host=10.79.10.99
```

---

## 3. Copying the live router

The backup streams from the old host to the new one through the admin box.
The router stays up throughout.

```bash
set -o pipefail
F=/var/lib/vz/dump/vzdump-qemu-100-$(date +%Y_%m_%d-%H_%M_%S).vma.zst
ssh root@10.79.10.10 'vzdump 100 --mode snapshot --compress zstd --stdout' \
  | ssh root@10.79.10.99 "cat > $F && zstd -t $F"
```

| Step | Measured |
| --- | --- |
| Backup, 128 GB disk with 13 GB used | 5 m 30 s |
| Archive size | 7.9 GB |
| Restore | 31 s |

A plain restore keeps the VM's network cards as they were. That matters for
the WAN: the ISP ties its DHCP lease to the MAC address.

**One setting had to change on the copy.** The VM still had its original
installer ISO attached. That file doesn't exist on the new host, and a VM
won't start while its config points at a missing ISO:

```bash
qm set 100 --delete ide2
qm set 100 --boot order=scsi0
```

---

## 4. Test-booting a router's clone safely

The copy has the live router's addresses. With a working link it would have
fought the real one for the whole network. It was isolated twice over: both
virtual cables unplugged, and both cards on a bridge with no ports.

```bash
ip link add vmbr1 type bridge && ip link set vmbr1 up
qm set 100 --memory 3072 \
  --net0 virtio=<lan-mac>,bridge=vmbr1,link_down=1 \
  --net1 virtio=<wan-mac>,bridge=vmbr1,link_down=1
qm start 100
```

The guest agent works without a network, so the result could still be checked:

```bash
qm guest exec 100 -- /usr/local/sbin/opnsense-version
qm guest exec 100 -- /sbin/ifconfig vtnet1     # right MAC, "no carrier"
```

A fresh restore then replaced the test copy, so none of the test settings
could reach production.

---

## 5. Making it repeatable

The final copy had to be made on the morning itself, so the whole sequence
went into one script: copy, restore, apply the host's real network settings,
verify. It ends with twelve pass/fail checks, including:

- the router VM is stopped, set to start at boot, and has its full memory
- no ISO attached, and no `link_down` left over from the test
- both cards on the right bridges, with the right VLAN trunk and WAN MAC
- the network config is identical to the old host's
- the SSH host key matches the old host, so nothing warns after the swap
- the UEFI fallback loader is there

A failed copy stops the script before the restore, so the previous good copy
survives. The script was tested against simulated hosts, then run twice for
real. The second run was the cutover copy.

The script is
[`router-host/router-host-refresh.sh`](https://github.com/greenbeanorg/homelab-automation/blob/master/router-host/router-host-refresh.sh)
in homelab-automation. The published copy reads the network cards' settings from the
live router instead of having the WAN MAC written into it.

---

## 6. The cutover

1. Run the script a last time and shut down the build VM.
2. Power off `dority`. Take out the new NVMe and its RAM.
3. On `wu`: shut down the router VM, then the host. **The outage starts.**
4. Swap the NVMe and the RAM. Label the old drive and set it aside untouched.
5. Power on `wu`. The router VM starts by itself. **The outage ends.**
6. Put `wu`'s old RAM in `dority` and start it.

The internet returned on the first boot, with the same public address. The
secondary Pi-hole and nameserver on `dority` were off for 25 minutes; the
primaries carried DNS until then.

**Checked afterwards**

| Check | Result |
| --- | --- |
| Interface names and MACs on `wu` | Same as before |
| WAN lease | Same address, no wait |
| Packet loss, `wu` to the internet | 0% |
| Speed test | 370 / 320 Mbit/s on a 300/300 plan |
| RAM on both hosts | Expected sizes, 2667 MT/s |
| Secondary Pi-hole and nameserver | Both answering |

### Way back

Put the old drive back and power on. It was never modified, and either RAM kit
works. It stays unwiped until the new install has run for about a week.

This covers a bad drive, boot or restore. It wouldn't help with a missing WAN
lease, which was the one risk that couldn't be tested in advance.

---

## 7. What didn't go to plan

**`dority` failed its first start after the RAM swap.** The power light was
solid white with no picture. The next start worked, at 2667 MT/s with all 32 GB
present. Its journal has no record of the failed attempt, so it stopped before
Linux loaded. The likely cause is the firmware adjusting to the new RAM, but
that isn't proven. A memory test is still to do.

**The old drive nearly went into `dority` the same day,** to save opening it
twice. That would have put two `pve` volume groups in one machine, and the
rollback drive at risk. It stayed out. Rename or wipe the old group before the
two drives ever share a host.

**The build VM was a leftover hazard.** It still passed through PCI address
`0000:01:00.0`. With that NVMe removed, addresses can shift, and the host's own
drive could take that slot. Starting the VM could then have pulled the disk
out from under the host. It was deleted the same day.

---

## 8. Lessons

1. **Move the work out of the window.** The outage only needs the steps that
   can't be done while the service is up.
2. **Rehearse on the real drive.** Installing to the actual NVMe meant the
   thing tested was the thing deployed.
3. **Isolate a clone twice.** One wrong flag shouldn't be able to take the
   network down.
4. **Script the last-minute steps and let the script judge them.** Pass or
   fail beats reading config by eye.
5. **Write down the way back first,** including what it doesn't fix.
6. **Clean up passthrough VMs as soon as the device leaves.**

---

## 9. Still open

- [ ] Memory test on `dority`
- [ ] Hardware watchdog on `wu`, held back to limit changes on the day
      ([PVE-HARDWARE-WATCHDOG.md](PVE-HARDWARE-WATCHDOG.md))
- [ ] After about a week: wipe the old 2 TB drive and add it to `dority`
