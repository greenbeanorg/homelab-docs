# Proxmox Hardware Watchdog: iTCO Instead of softdog — 2026-12

**Status, 2026-12-24: done on `garrett` and `swearengen`. `wu` is still on softdog.**

`wu`'s reboot, first planned for 2026-12-05, didn't happen. The host was then
rebuilt on a new drive on 2026-12-24
([ROUTER-HOST-REBUILD-2026-12.md](ROUTER-HOST-REBUILD-2026-12.md)), and the
watchdog change was held back to limit what changed that day. It's the next
step for `wu`.

Every Proxmox host in the lab at the time was running with a watchdog that could not
recover it from the failure it most needed to recover from: a hard kernel
lockup. Two hosts had PVE's default **softdog**, which runs inside the kernel
and dies along with it. The third, `swearengen`, had a systemd watchdog
setting that was supposed to provide a hardware watchdog. What it actually
did was hold softdog itself and lock PVE's own watchdog daemon out of the
device on every boot.

All three boards have a working Intel PCH TCO watchdog (`iTCO_wdt`). PVE
blacklists it by default. The fix is one line in
`/etc/default/pve-ha-manager` plus a reboot.

- **Trigger:** `garrett` hard-froze overnight on 2026-12-04 and left no log
  evidence. Recovery took a manual power cycle.
- **Hosts:** `garrett`, `swearengen`, `wu`
- **Related:** [SWEARENGEN-USB-CONTROLLER-HANG-2026-09.md](SWEARENGEN-USB-CONTROLLER-HANG-2026-09.md)
  §3.2 has been corrected based on what this work found.

---

## 1. Trigger: a silent hard lockup on garrett

`garrett` (Proxmox test host, `10.79.10.25`, runs the k3s LXCs behind
tasks.greenbean.org) stopped answering overnight on 2026-12-04:

- An idle SSH session from `swearengen` died with `Connection timed out`
  around 02:24. After that, `ssh` returned `No route to host`, which means
  nothing at that address answered ARP. The box was off, frozen, or had
  lost its link. It wasn't just sshd.
- At the console, it would not respond until the power button was held
  down to force it off. No other host dropped, and the UPS saw nothing.
  This was not a power event.
- The previous boot had run since 2026-09-19 (~76 days) with no trouble.

The previous boot's journal ends cleanly:

```text
Dec 04 02:17:01 garrett CRON[2643183]: pam_unix(cron:session): session opened for user root(uid=0) by root(uid=0)
Dec 04 02:17:01 garrett CRON[2643185]: (root) CMD (cd / && run-parts --report /etc/cron.hourly)
Dec 04 02:17:01 garrett CRON[2643183]: pam_unix(cron:session): session closed for user root
```

There's no panic, soft lockup, RCU stall, MCE, OOM, or igb NIC hang message
anywhere in that boot (`journalctl -b -1 -k | grep -iE 'hang|lockup|rcu|mce|hardware error|panic|thermal|oom|igb'`
matched only the startup messages from boot time).

⚠️ **The last journal line isn't the moment of failure.** journald writes
ordinary messages to disk only every few minutes, so a hard freeze can lose
the final minutes. That fits the gap between the 02:17 cron entry and the
SSH session dying around 02:24.

A silent log like this points to a **hard lockup**: the whole machine stops
before the kernel can write anything. The root cause is still unknown (see
§6). What *was* fixable is that nothing rebooted the box on its own.

---

## 2. How Proxmox handles the watchdog

Three facts that aren't obvious, each confirmed on this hardware:

**1. `watchdog-mux` runs on every PVE node, with or without HA.**
It's part of `pve-ha-manager`. It opens `/dev/watchdog` at boot and pings it
constantly, whether or not any HA resources exist. `garrett` is not
clustered, and it had `watchdog-mux` holding the device:

```text
/dev/watchdog:       root        708 F.... watchdog-mux
Identity:      Software Watchdog [version 0]
Timeout:       10 seconds
```

**2. PVE blacklists every hardware watchdog module.**
Every installed kernel ships a blacklist file:

```bash
grep -rl iTCO /lib/modprobe.d/
# /lib/modprobe.d/blacklist_proxmox-kernel-7.0.14-31-pve.conf
# ...one per installed kernel
```

So unless you configure otherwise, the only watchdog device is **softdog**,
which `watchdog-mux` loads itself. softdog is a kernel timer. If the kernel
locks up, the timer dies too and nothing fires. It covers a hung userspace
or a sick-but-running kernel, and does nothing for the failure in §1.

**3. A watchdog device can only be held by one process at a time.**
If two consumers want it, whichever opens it first wins and the other gets
`Device or resource busy`. This is how `swearengen` ended up worse off than
the default (§4).

---

## 3. Fix: hand iTCO to watchdog-mux

### 3.1 Confirm the board has a usable TCO

Loading the module is safe. A watchdog only arms when something *opens*
the device, and nothing opens a new `/dev/watchdog1`.

```bash
modprobe iTCO_wdt
dmesg | tail -5 | grep -i tco
ls /dev/watchdog*
```

Good result (from `garrett`):

```text
iTCO_wdt iTCO_wdt: Found a Intel PCH TCO device (Version=4, TCOBASE=0x0400)
iTCO_wdt iTCO_wdt: initialized. heartbeat=30 sec (nowayout=0)
/dev/watchdog  /dev/watchdog0  /dev/watchdog1
```

If dmesg instead reports that it can't reset the NO_REBOOT flag (the device
is disabled by hardware/BIOS), the firmware has the TCO locked off and this
method won't work on that board.

### 3.2 Point watchdog-mux at it

```bash
cat >/etc/default/pve-ha-manager <<'EOF'
# select watchdog module (default is softdog)
#WATCHDOG_MODULE=ipmi_watchdog
WATCHDOG_MODULE=iTCO_wdt
EOF
cat -A /etc/default/pve-ha-manager   # every line must end in $
```

⚠️ **Rewrite the file. Don't append to it.** The stock file has no trailing
newline. The first attempt on `garrett` used
`echo 'WATCHDOG_MODULE=iTCO_wdt' >> /etc/default/pve-ha-manager`, and the
setting ended up glued onto the commented-out line:

```text
#WATCHDOG_MODULE=ipmi_watchdogWATCHDOG_MODULE=iTCO_wdt
```

`watchdog-mux` silently fell back to softdog, and the host rebooted with
nothing changed. `cat -A` makes the line endings visible.

### 3.3 Reboot

A reboot is required. `watchdog-mux` only loads `WATCHDOG_MODULE` when no
`/dev/watchdog` exists at startup. On a running host softdog is already
there, so restarting the service just picks softdog up again. Swapping the
driver on a live system isn't worth the risk.

### 3.4 Verify

```bash
journalctl -b -u watchdog-mux --no-pager
lsmod | grep -E 'softdog|iTCO'
fuser -v /dev/watchdog*
wdctl
```

Good result (from `swearengen`):

```text
watchdog-mux[858]: Loading watchdog module 'iTCO_wdt'
watchdog-mux[858]: Watchdog driver 'iTCO_wdt', version 6
iTCO_wdt               16384  1
intel_pmc_bxt          16384  1 iTCO_wdt
/dev/watchdog:       root        858 F.... watchdog-mux
Identity:      iTCO_wdt [version 6]
Timeout:       10 seconds
```

softdog no longer appears in `lsmod`. `watchdog-mux` sets the timeout to
10s, and if it stops pinging (the kernel or userspace is frozen), the PCH
resets the board.

### 3.5 Panic on detectable lockups

The hardware watchdog handles a total freeze. For lockups the kernel *can*
detect (a soft lockup, or an NMI-detected hard lockup), turn them into a
panic and an automatic reboot, so the journal keeps a trace:

```bash
cat >/etc/sysctl.d/90-lockup.conf <<'EOF'
kernel.softlockup_panic = 1
kernel.hardlockup_panic = 1
kernel.panic = 10
EOF
sysctl --system
```

---

## 4. Do not use systemd's RuntimeWatchdogSec on Proxmox

`swearengen` had this in `/etc/systemd/system.conf` since the Sept 2026 USB
controller hang:

```ini
RuntimeWatchdogSec=60
RebootWatchdogSec=10min
```

It was believed to give the host a hardware watchdog. In fact:

- **PID 1 held softdog, not hardware.** systemd's own log line is
  misleading: it says "hardware watchdog" while naming softdog.

  ```text
  systemd[1]: Using hardware watchdog 'Software Watchdog', version 0, device /dev/watchdog
  systemd[1]: Watchdog running with a hardware timeout of 1min.
  ```

- **`watchdog-mux` failed at every boot and on every restart,** because
  systemd already had the device:

  ```text
  Oct 31 19:03:46 watchdog-mux[839]: watchdog open: Device or resource busy
  Oct 31 19:03:46 systemd[1]: watchdog-mux.service: Failed with result 'exit-code'.
  ```

  The same failure happened again on Nov 2 (twice), Nov 4, and Dec 4. Those
  line up with package updates restarting the service. `systemctl --failed`
  had shown it red for over a month.

- **Net protection was softdog with a 60s timeout.** That covers a hung
  systemd, and does nothing for the hard lockup that runbook was written
  about.

The fix on `swearengen` was to remove both lines, then follow §3:

```bash
sed -i '/^RuntimeWatchdogSec=60$/d; /^RebootWatchdogSec=10min$/d' /etc/systemd/system.conf
systemctl daemon-reexec        # systemd releases the device (softdog supports magic close, so no reboot)
# write /etc/default/pve-ha-manager as in §3.2
systemctl restart watchdog-mux # mux holds softdog cleanly until the reboot
systemctl --failed             # 0 loaded units listed
```

⚠️ systemd's watchdog is the right tool on a plain Debian box. On Proxmox
the device belongs to `watchdog-mux`. Configure the driver through
`WATCHDOG_MODULE` and leave systemd's watchdog off. The same goes for the
standalone `watchdog` package: installing it tries to remove `proxmox-ve`.

---

## 5. Host status

| Host | Hardware | TCO | Before | After | Panic sysctls | Date |
| --- | --- | --- | --- | --- | --- | --- |
| `garrett` | Intel, i915 iGPU | iTCO v4 | softdog via `watchdog-mux` | iTCO via `watchdog-mux` ✅ | ✅ | 2026-12-04 |
| `swearengen` | i5-10600K | iTCO v6 | softdog held by systemd, `watchdog-mux` failing | iTCO via `watchdog-mux` ✅ | not yet | 2026-12-04 |
| `wu` | ODROID-H3 (N5105) | iTCO v6 | softdog via `watchdog-mux` | softdog; iTCO **not yet enabled** on the rebuilt host | not yet | — |

`garrett` and `swearengen` also moved to kernel `7.0.14-32-pve` in the same
reboot.

`wu` runs only the OPNsense VM, so its reboot takes down the internet and
routing between VLANs for the house. Before rebooting, confirm that OPNsense
starts on its own:

```bash
qm config 100 | grep -E 'onboot|startup'    # OPNsense: onboot 1, order=1
proxmox-boot-tool kernel list | grep -i pin # nothing pinned
```

---

## 6. Known limitations

- **This recovers from the `garrett` freeze. It doesn't explain it.** The
  root cause is unknown. If it happens again, check the console *before*
  power-cycling. Then the next steps are disabling deep C-states in the
  BIOS, a BIOS update, and an overnight memtest86+ run.
- **No netconsole yet.** A hard freeze still leaves no kernel output on
  disk. netconsole to a second host is the cheap way to close that gap.
- **A watchdog reset is an unclean reboot.** Guests go down hard. ZFS and
  journaled filesystems tolerate this, but it's a last resort, not graceful
  failover.
- **`wu` is a single point of failure for the house network.** A watchdog
  shortens an outage there, but it can't prevent one.
- **The panic sysctls are only on `garrett` so far.**

---

## 7. Quick reference

| Check | Command |
| --- | --- |
| Which driver watchdog-mux is using | `journalctl -b -u watchdog-mux --no-pager` |
| Who holds the device | `fuser -v /dev/watchdog*` |
| Device identity / timeout | `wdctl` |
| Loaded watchdog modules | `lsmod \| grep -E 'softdog\|iTCO'` |
| Does the board have a TCO | `modprobe iTCO_wdt && dmesg \| tail -5 \| grep -i tco` |
| PVE's blacklist | `grep -rl iTCO /lib/modprobe.d/` |
| Configured module | `cat -A /etc/default/pve-ha-manager` |
| Leftover systemd override | `grep -n '^[^#]*Watchdog' /etc/systemd/system.conf` |
| Failed units | `systemctl --failed` |
| Panic sysctls | `sysctl kernel.softlockup_panic kernel.hardlockup_panic kernel.panic` |
| How the previous boot ended | `journalctl --list-boots \| tail -3` then `journalctl -b -1 -n 80` |
