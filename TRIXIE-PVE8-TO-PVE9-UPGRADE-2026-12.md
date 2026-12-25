# trixie: Bare-Metal Proxmox VE 8.4 Install and In-Place Upgrade to 9.3 — 2026-12

**Status: Done.** `trixie` runs Proxmox VE 9.3.1 on kernel 7.0.14-34-pve.
The post-upgrade `pve8to9 --full` run reports 0 warnings and 0 failures, and
time sync is confirmed.

> **The host was retired on 2026-12-15,** the day after the upgrade. The PC went back
> to Windows and now runs lab VMs under Hyper-V. The upgrade notes below still apply to
> any Proxmox 8 host, and are written as they were at the time.

`trixie` is a new standalone Proxmox host built from a desktop PC that was
mostly sitting powered off. Proxmox VE 8 reached end of life on 2026-08-31,
so installing 8.4 on purpose only made sense as a practice upgrade: install
the old major version, bring it fully current, run the vendor's pre-upgrade
checker, fix what it flags, switch the repositories, upgrade, and check
everything again. No guests were placed on the host until it was on 9.

- **Host:** `trixie` — Ryzen 7 7800X3D, 64 GB DDR5, ASRock B650 PG Lightning,
  `10.79.30.30` (temporary, on VLAN 30; moving to the MGMT VLAN later)
- **Disks:** PVE on a 1 TB SATA SSD (ext4/LVM, single disk). The 2 TB NVMe
  keeps its existing Windows install as a dual-boot fallback.
- **Path:** PVE 8.4-1 ISO → 8.4.21 → 9.3.1
- **Upgrade time:** `apt dist-upgrade` of 599 packages took **3 m 56 s**
- **Related:** [PVE-HARDWARE-WATCHDOG.md](PVE-HARDWARE-WATCHDOG.md),
  [PVE-CLUSTER-DESIGN-2026-10.md](PVE-CLUSTER-DESIGN-2026-10.md)

---

## 1. Before the install

### 1.1 RGB lighting off

The desktop sits in a bedroom, so the lighting had to go before it could run
around the clock. The motherboard and its ARGB headers (including the CPU
cooler fans) were turned off with ASRock's Polychrome utility on the existing
Windows install (`ASRock Utility\ASRRGBLED`).

⚠️ G.Skill's documentation says DDR5 lighting settings are **not stored on
the memory module** and revert on a cold boot. A full power-off (PSU switch
off) followed by a boot is the real test of whether the board re-applies
"off" at power-on.

### 1.2 Install media

The 8.4-1 ISO came from the official Proxmox download page. Its SHA256 was
checked against the published value before use:

```text
d237d70ca48a9f6eb47f95fd4fd337722c3f69f8106393844d027d28c26523d8  proxmox-ve_8.4-1.iso
```

The installer ran from a Ventoy 1.1.19 stick in normal mode. Proxmox ISOs have
a history of trouble with Ventoy. The one that matters after an apparently
successful install is a Ventoy boot parameter (`rdinit=/vtoy/vtoy`) left
behind in the installed GRUB config, which hangs the next boot at "Loading
initial ramdisk". The check came back clean:

```bash
grep -r vtoy /etc/default/grub.d/ ; echo "rc=$?"     # rc=1 = no match
```

### 1.3 Disk choice

The installer target was the SSD, chosen by model and size. The NVMe holding
Windows was left alone.

---

## 2. Install and first-boot fixes

### 2.1 Address change: interfaces *and* hosts

The first address chosen, `10.79.30.100`, turned out to be the first address
of the VLAN 30 DHCP pool. Kea does not ping an address before handing it out,
so that would have caused a duplicate address later. The host was moved to
`10.79.30.30`.

On Proxmox, changing a node's IP means editing **two** files:
`/etc/network/interfaces` and `/etc/hosts`. The cluster filesystem (pmxcfs)
finds the node's own IP by resolving its hostname, so a stale `/etc/hosts`
breaks the web UI and `pve-cluster` in ways that are hard to trace back.

```bash
grep trixie /etc/hosts      # 10.79.30.30 trixie.greenbean.org trixie
hostname -i                 # 10.79.30.30
```

### 2.2 Repositories

A fresh install points at the enterprise repositories, which return 401
without a subscription. Both enterprise lines (`pve-enterprise.list`,
`ceph.list`) were commented out and the no-subscription repo added. The
Ceph line has to go too: a 401 from any repo makes `apt update` report an
error.

```text
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
```

### 2.3 Bring 8.4 fully current

`pve8to9` requires the latest 8.4 before it will pass the version check.
Proxmox updates always use `full-upgrade` (`dist-upgrade`), never
`apt upgrade`. Plain `upgrade` will not install new packages, and PVE
updates regularly pull in new dependencies and kernel packages. Skipping
them leaves a half-updated hypervisor while apt reports success.

| | Before | After |
| --- | --- | --- |
| pve-manager | 8.4.0 | 8.4.21 |
| running kernel | 6.8.12-9-pve | 6.8.12-9-pve (until reboot) |
| installed kernels | 6.8.12-9 | 6.8.12-9, 6.8.12-43 |

The upgrade **installed** 6.8.12-43, but the system was still **running**
6.8.12-9 until the reboot. That gap between installed and running is exactly
what a patch report has to show in a "needs reboot" column. The
`proxmox-kernel-6.8` meta-package always depends on the newest 6.8 build, and
the previous kernel stays installed as the boot-menu fallback.

### 2.4 CPU microcode

The Debian lines in `/etc/apt/sources.list` only listed `main contrib`. Adding
`non-free-firmware` made `amd64-microcode` installable. Its files go into the
**early** initramfs, so they load before the kernel starts. After the reboot:

```text
6.8.12-43-pve
microcode: Current revision: 0x0a60120c
```

There was no `updated early from ... to ...` line. That means the package had
nothing newer for this CPU, and the running revision came from the BIOS. On
consumer Ryzen, AMD ships most microcode through motherboard BIOS (AGESA)
updates, so **BIOS updates are the real microcode patch path on this
hardware**. A patching plan for desktop-class hosts has to include them.

---

## 3. Pre-upgrade check: `pve8to9 --full`

First run: 35 passed, 6 skipped, 0 warnings, **1 failure**.

```text
FAIL: systemd-boot meta-package installed. This will cause problems on upgrades
of other boot-related packages. Remove 'systemd-boot'
```

### 3.1 Why it matters

In Debian 13, `systemd-boot` is split into `systemd-boot-efi`,
`systemd-boot-tools`, and a `systemd-boot` meta-package. The meta-package has
hooks that can install systemd-boot as the bootloader during an upgrade. That
silently changes how the machine boots, and you find out at the next reboot.
The PVE 8.1–8.4 ISOs installed this meta-package on every system, whether or
not systemd-boot was in use. The Proxmox upgrade guide says to remove it
unless systemd-boot was set up manually.

### 3.2 Confirm the bootloader before removing anything

```bash
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
efibootmgr -v | grep -iE 'BootCurrent|grub|shim|systemd'
proxmox-boot-tool status
```

```text
UEFI
BootCurrent: 0001
Boot0001* proxmox  HD(2,GPT,...)/File(\EFI\proxmox\shimx64.efi)
E: /etc/kernel/proxmox-boot-uuids does not exist.
```

The machine boots through UEFI → shim → GRUB, and `proxmox-boot-tool` is not
in use (as expected for a single-disk ext4/LVM install). Nothing boots through
systemd-boot, so the meta-package was safe to remove:

```bash
apt remove systemd-boot     # removal list: systemd-boot only
```

The second run: 36 passed, 0 warnings, 0 failures.

### 3.3 Other output that looks like an error but isn't

| Line | Meaning |
| --- | --- |
| `error reading cached package status in '/var/lib/pve-manager/pkgupdates'` | The daily update-check cache doesn't exist yet on a fresh install. The checker ran its own check and passed. |
| `SKIP: could not get dkms status` | No DKMS modules installed. On hosts with out-of-tree drivers (ZFS via DKMS, NVIDIA, vendor NICs) this check matters a lot. |
| `du: cannot access '/var/lib/rrdcached/db/pve2-vm'` | No VMs yet, so there's no VM metrics data to measure. |

---

## 4. Switch the repositories to Trixie (deb822)

PVE 9 runs on Debian 13, whose apt prefers the deb822 `.sources` format. Each
repository becomes a block with its own `Signed-By` field. That ties each
repo to one specific key, where the old one-line format trusted every key in
`trusted.gpg.d` for every repo.

Back up first and confirm both keyrings exist:

```bash
mkdir -p /root/apt-backup-pve8 && cp -a /etc/apt/sources.list /etc/apt/sources.list.d /root/apt-backup-pve8/
ls -l /usr/share/keyrings/proxmox-archive-keyring.gpg /usr/share/keyrings/debian-archive-keyring.gpg
```

`/etc/apt/sources.list.d/debian.sources`:

```text
Types: deb
URIs: http://deb.debian.org/debian/
Suites: trixie trixie-updates
Components: main contrib non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: http://security.debian.org/debian-security/
Suites: trixie-security
Components: main contrib non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

`/etc/apt/sources.list.d/proxmox.sources`:

```text
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

Remove the old Bookworm files and check the result before upgrading anything:

```bash
rm /etc/apt/sources.list.d/pve-enterprise.list /etc/apt/sources.list.d/ceph.list
: > /etc/apt/sources.list          # emptied, not deleted
apt update
apt policy | grep -E 'trixie|bookworm'
```

Every repo reported `n=trixie`, there were no `bookworm` lines and no
`NO_PUBKEY` errors, and `apt update` reported 599 upgradable packages
(Debian 13.8). A leftover `bookworm` line would have produced a
mixed-release system halfway through the upgrade.

---

## 5. The upgrade

Run it inside `tmux`, so a dropped SSH session can't kill apt halfway through
the upgrade:

```bash
tmux new -s upgrade
time apt dist-upgrade
```

```text
real    3m55.742s
user    1m27.431s
sys     0m43.287s
```

How to answer the prompts: **if you never edited a config file, take the
package maintainer's version (`Y`)**. If you did edit it, press `D` to see the
diff before deciding. Answer **Yes** to "Restart services without asking".
Stop on any prompt that doesn't fit those two rules.

### 5.1 Post-upgrade, pre-reboot check

```bash
dpkg --audit        # no output = no half-configured packages
pve8to9 --full
```

Two warnings:

| Warning | Meaning |
| --- | --- |
| `a suitable kernel (proxmox-kernel-7.0) is installed, but an unsuitable (6.8.12-43-pve) is booted` | Expected. The reboot fixes it. |
| `No (active) time synchronisation daemon (NTP) detected` | **Not expected.** chrony had been running fine before the upgrade. See §6. |

### 5.2 Reboot and verify

```bash
reboot
uname -r                    # 7.0.14-34-pve
pveversion                  # pve-manager/9.3.1/4cbab754a7da645d (running kernel: 7.0.14-34-pve)
pve8to9 --full | tail -8    # PASSED 35, SKIPPED 6, WARNINGS 0, FAILURES 0
```

Then reload the web UI with Ctrl+Shift+R so the browser drops the cached 8.x
interface.

---

## 6. chrony failure between the upgrade and the reboot

### 6.1 Symptom

The new chronyd 4.8 started, loaded its seccomp filter, and exited:

```text
chronyd[37683]: Loaded seccomp filter (level 1)
chronyd[37683]: Fatal error : Could not send notification to $NOTIFY_SOCKET
systemd[1]: chrony.service: Main process exited, code=exited, status=1/FAILURE
```

Debian 13's `chrony.service` is `Type=notify`. The daemon has to tell systemd
"I'm ready" by sending a message to the socket systemd passes in
`$NOTIFY_SOCKET`. Bookworm's chrony didn't use this method. If that send
fails, chronyd treats it as fatal and exits.

### 6.2 What was ruled out

| Hypothesis | Check | Result |
| --- | --- | --- |
| The AppArmor profile loaded at boot (the Bookworm version) blocks the notify socket | `journalctl -k -b \| grep 'apparmor="DENIED"' \| grep chrony` | No denials. **Ruled out.** |
| PID 1 is still the old systemd | `systemctl --version` | systemd 257 already running. **Ruled out.** |
| An old config was kept next to the new binary | `ls /etc/chrony/ /etc/default/ \| grep dpkg-` | No `.dpkg-old` or `.dpkg-dist` files. **Ruled out.** |
| chrony's own seccomp filter (`DAEMON_OPTS="-F 1"`) blocks the send | `journalctl -k -b \| grep type=1326` | No audit records, which doesn't rule it out: a filter that makes the call fail with an error, instead of killing the process, isn't logged. **Not proven either way.** |

### 6.3 Resolution

The reboot fixed it. After booting the 7.0 kernel, chrony started normally
and has not failed again. The likely explanation is the mixed state: a
Trixie userspace running on the Bookworm 6.8 kernel until the reboot. The
exact failing syscall was never identified.

The unproven test, kept here in case it comes back: a temporary drop-in that
turns off only the seccomp filter. If chrony starts with it, seccomp is
confirmed. That would point to a bug report or package fix, not to running
without the filter permanently.

```bash
systemctl edit chrony
# [Service]
# Environment=DAEMON_OPTS=-F 0
```

### 6.4 After the reboot: not synced yet ≠ broken

Straight after the reboot, `systemctl is-active chrony` said `active`, but
`chronyc tracking` showed `Reference ID 00000000`, `Stratum 0`, and an empty
source list. That led to two more checks (sources in the config, DNS answers
for the pool) before the real answer showed up: chrony simply hadn't resolved
the pool and polled yet. A couple of minutes later:

```text
^* <pool server>    2   6    17    56   +6341us[+8774us] +/-   42ms
```

One IPv4 source selected (`^*`), three more combined or available, and reach
`17` (the last four polls answered).

`getent hosts 2.debian.pool.ntp.org` returned only IPv6 addresses. That's a
quirk of `getent hosts`, which prefers AAAA records, and it doesn't show what
chrony uses. The host has no global IPv6 address, and chrony picked IPv4
servers on its own.

**Rule: after a reboot, wait a few poll intervals before diagnosing time
sync.** "Active" is a service state, not proof that the outcome is right.

---

## 7. Known limitations

- **chrony root cause unproven.** §6 records what was ruled out, not a proven
  cause. If it happens again on another host's upgrade, run the `-F 0` test
  *before* rebooting.
- **No guests during the upgrade.** The guest checks in `pve8to9` were skipped
  or trivially passed. On a host with running VMs, the upgrade also needs a
  tested backup and either migrating or shutting down guests first, and none
  of that was exercised here.
- **Temporary network placement.** `trixie` is on VLAN 30 (clients) as an
  untagged access port. It moves to the MGMT VLAN with a tagged trunk for the
  lab VLAN later.
- **Stale firmware boot entry.** `Boot0007* ubuntu` is left over from a
  previous OS install. It is harmless, but before removing it with
  `efibootmgr -b 0007 -B`, find out with `lsblk -o NAME,PARTUUID` which disk
  its partition GUID belongs to, so nothing on the Windows disk gets deleted.
- **Old-format RRD files.** PVE 9 changed its metrics storage format.
  `pve8to9` reports 3 old-format RRD files that only hold the few hours of
  history from 8.4. They can be deleted.
- **Standalone node.** The cluster and Ceph checks were skipped. A cluster is
  upgraded one node at a time, migrating guests off each node first.

---

## Quick reference

| Task | Command |
| --- | --- |
| Pre-upgrade / post-upgrade checker | `pve8to9 --full` |
| Update within a major release | `apt update && apt full-upgrade` |
| Installed vs. running kernel | `proxmox-boot-tool kernel list`; `uname -r` |
| Which bootloader is in use | `efibootmgr -v \| grep BootCurrent`; `proxmox-boot-tool status` |
| Remove the systemd-boot meta-package (GRUB hosts only) | `apt remove systemd-boot` |
| Back up apt sources | `cp -a /etc/apt/sources.list /etc/apt/sources.list.d /root/apt-backup-pve8/` |
| Check for leftover Bookworm repos | `apt policy \| grep -E 'trixie\|bookworm'` |
| Major upgrade | `tmux new -s upgrade` then `time apt dist-upgrade` |
| Half-configured packages | `dpkg --audit` |
| Microcode loaded at boot | `journalctl -k -b \| grep -i microcode` |
| Time sync status | `chronyc -n sources`; `chronyc tracking` |
| Ventoy leftover in GRUB config | `grep -r vtoy /etc/default/grub.d/` |
| Node IP sanity check | `grep $(hostname) /etc/hosts`; `hostname -i` |
