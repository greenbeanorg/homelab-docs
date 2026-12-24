# Proxmox HA in a Nested Lab: Build, Break, Measure — 2026-12

**Status: complete. Built 2026-12-12, reworked 2026-12-18. Powered off when not in use.**

A small Proxmox cluster with shared storage, watchdog fencing and an HA-managed VM,
built to answer one question: **when a node dies, how long is a VM really down, and where
does the time go?**

| Test | Interruption |
| --- | --- |
| Live migration of an idle VM | 5 to 21 ms |
| Live migration of a busy VM, between physical hosts | 0.79 s, 3 pings of 854 lost |
| Node killed, three-node cluster | about 2 m 30 s, VM restarted |
| Node killed, two nodes plus a QDevice, and it was also the HA master | 3 m 16 s, VM restarted |

**The nodes are VMs.** Quorum, locks, fencing and failover are the same software doing the
same work as on real hardware, and the waits are fixed timers. Speeds such as migration
throughput are not representative.

- **Versions:** Proxmox VE 9.3.1
- **Related:** [LAB-POWER-CYCLE-ANSIBLE-2026-12.md](LAB-POWER-CYCLE-ANSIBLE-2026-12.md)
  (turning this lab on and off in the right order),
  [ROLLING-PATCH-CANARY-2026-12.md](ROLLING-PATCH-CANARY-2026-12.md) (patching the VMs in it),
  [PVE-HARDWARE-WATCHDOG.md](PVE-HARDWARE-WATCHDOG.md) (the same watchdog setting on the real hosts)

---

## 1. The lab

| | First version, 2026-12-12 | Now, since 2026-12-18 |
| --- | --- | --- |
| Nodes | `pve1`, `pve2` on `swearengen`; `pve3` on `garrett` | `pve1`, `pve2` on `swearengen` |
| Third vote | `pve3` | QDevice on `qnetd01` |
| Shared storage | `nfs01`, NFS 4.2 | Same |

`nfs01` and `qnetd01` run on a different physical host from the nodes: `wu` when these tests
ran, `dority` now. Everything is on the LAB VLAN, `10.79.60.0/24`.

Each node has 4 vCPUs, 5 GB of RAM and a 64 GB disk.

---

## 2. Building it

**Outer VM for a node**, on the physical host:

```bash
qm create 960 --name pve1 --ostype l26 --cpu host --cores 4 --memory 5120 --balloon 0 \
  --scsihw virtio-scsi-single --scsi0 local-lvm:64,iothread=1,discard=on,ssd=1 \
  --net0 virtio,bridge=vmbr0,tag=60,firewall=0 \
  --ide2 local:iso/proxmox-ve_9.3-1.iso,media=cdrom --boot 'order=scsi0;ide2' \
  --watchdog model=i6300esb,action=reset --onboot 0
```

- `--cpu host` gives the node the CPU features it needs to run VMs of its own.
- `--balloon 0` stops the physical host taking memory back from a hypervisor.
- `firewall=0` because the outer firewall would drop traffic from inner VMs, whose MAC
  addresses it has never seen.
- `--watchdog` adds a virtual hardware watchdog (§3).

**The cluster:**

```bash
pvecm create labcl                                  # on pve1
pvecm add 10.79.60.10 --link0 10.79.60.11           # on pve2, with its own address
```

`pvecm status` failed with `Cannot initialize CMAP service` straight after the create. Corosync
was still restarting, and it was fine five seconds later.

**Shared storage** is added once and appears on every node:

```bash
pvesm add nfs nfs-lab --server 10.79.60.15 --export /srv/nfs/pve-lab \
  --content images,iso,snippets --options vers=4.2
```

Without it, a VM's disk dies with
its node, and HA has nothing to restart.

> A mistyped address during one install was fixed in `/etc/network/interfaces`, but the
> cluster join uses the address in **`/etc/hosts`**, which still had the old one. Check both.

---

## 3. Fencing

Before restarting a dead node's VM somewhere else, the cluster must be certain the first copy
has stopped. Two copies writing to one disk would destroy it.

Proxmox does this with a lock and a watchdog. A node running HA guests must keep renewing its
lock. If it can't, its watchdog resets it. So once the lock has expired, the others know the
node is either dead or has been reset.

By default the watchdog is `softdog`, which is part of the same kernel that might be hung. The
nodes were switched to the virtual hardware one:

```bash
echo 'WATCHDOG_MODULE=i6300esb' >> /etc/default/pve-ha-manager   # the file must end in a newline first
journalctl -b -u watchdog-mux | tail -1                          # after a reboot: 'i6300ESB timer'
```

The nodes were rebooted **one at a time**, checking for quorum in between.

**Handing a VM to HA:**

```bash
pvesh set /cluster/options --ha shutdown_policy=migrate          # planned reboots move VMs off first
ha-manager add vm:100 --state started --max_restart 1 --max_relocate 1
```

From then on, use `ha-manager`, not `qm start` and `qm stop`. Otherwise HA puts the VM back the
way it wants it.

---

## 4. Test 1: moving a busy VM

The test VM had 1 GB of RAM and rewrote 300 MB of it in a loop while it moved from one physical
host to the other.

| Measure | Idle VM, same host | Busy VM, between hosts |
| --- | --- | --- |
| Memory copied | 595 MiB | **5.1 GiB** |
| Migration time | 7 to 8 s | 53 s, or 75 s including HA's own scheduling |
| Reported pause | 5 to 21 ms | 619 ms |
| Longest silence, pinging 5 times a second | Not measured | 0.79 s |

**A VM that changes memory faster than the network can copy it makes migration send the same
pages again**, five times its size here. Proxmox raised its own limit on the final pause, to
800 ms, to be able to finish. Ping times through the same link also rose from under 1 ms to as
much as 33 ms while it ran.

On real hosts that argues for a separate migration network, and for not moving a VM in the
middle of its busiest job.

---

## 5. Test 2: killing a node, three-node cluster

`qm stop` on the outer VM cuts its power without warning. The test VM was on `pve3`.

| Since the stop | What HA showed |
| --- | --- |
| 0 s | `pve3` loses power |
| ~32 s | `old timestamp - dead?` |
| ~71 s | VM marked `fence` |
| ~133 s | VM assigned to `pve1`, starting |
| **~150 s** | Started on `pve1` |

Quorum held throughout, with 2 of 3 votes. 743 of 1,774 pings were lost, about 149 seconds' worth.
The status was polled every few seconds, so these are good to about 5 seconds.

The VM **restarted**. It wasn't migrated, so whatever was only in its memory was lost.

---

## 6. Three nodes to two plus a QDevice

By then the third node had moved to a desktop PC, which had to stay on just to cast one vote. A
**QDevice** casts the same vote from a tiny container. Two nodes alone wouldn't do: with one dead, the other has 1 vote of 2, which isn't a
majority, so it can't recover anything.

```bash
# on the QDevice container
apt install corosync-qnetd
# on every node
apt install corosync-qdevice
# on one node, with pve3 powered off for good and its VMs moved
pvecm delnode pve3 && pvecm qdevice setup 10.79.60.13 && pvecm status
```

Success looks like this:

```text
Expected votes:   3
Total votes:      3
Flags:            Quorate Qdevice
```

- **The nodes need root SSH access to the QDevice container**, by key, for the setup to run.
- **Remove the old node first.** `qdevice setup` needs every listed node to be online.
- **Do both steps together.** In between, the cluster has two votes, and losing either node stops
  it.
- **Put the QDevice on other hardware** from the nodes, or it fails along with them.
- **Clean up after `delnode`.** The old node's folder in `/etc/pve/nodes/` and its SSH key in
  `/etc/pve/priv/authorized_keys` both stay behind. That key is still root access to every node.
- **Never boot the removed node on this network again** with its old configuration.

The whole change took about 10 minutes.

---

## 7. Test 3: killing the node that was also the HA master

The worst case for two nodes: `pve1` ran the VM **and** was the HA master. These times come from
the survivor's logs.

| Since the stop | What happened |
| --- | --- |
| 0 s | `pve1` loses power |
| 1.6 s | Corosync loses the link |
| **7.5 s** | `pve2` and the QDevice agree: 2 of 3 votes, still quorate |
| **1 m 57 s** | `pve2` gets the expired master lock and becomes HA master |
| 2 m 57 s | `pve1` declared fenced, proved by `pve2` taking its lock |
| 2 m 59 s | VM running on `pve2` |
| **3 m 16 s** | VM answers ping |

### Where the time goes

| | Test 2 | Test 3 |
| --- | --- | --- |
| HA master | Survived | Died with the node |
| Until there is a new master | No wait | 1 m 57 s |
| Until the node is marked for fencing | ~1 m 11 s | 1 min more |
| Until the dead node's lock runs out | ~1 min more | No wait, it had already expired |
| Starting the VM and booting | ~17 s | ~19 s |
| **Total** | **~2 m 30 s** | **3 m 16 s** |

Both locks last 120 seconds after their last renewal. In test 2, that wait ran alongside the grace
period. In test 3, the grace period couldn't start until there was a master to start it, so one
wait followed the other.

**Losing the master cost about 45 seconds extra.** The first reading of the test 3 logs was that
recovery with a surviving master would take 60 to 90 seconds. Test 2 had already shown that's too
optimistic: the dead node's lock still has to run out.

### Coming back

`pve1` rejoined by itself when it was powered on, and the vote count returned to 3. The VM **stayed
on `pve2`**. HA doesn't move a VM back unless a rule says so, which avoids a second interruption
onto a node that has just failed.

---

## 8. What this means for a real service

**Hypervisor HA means about three minutes down and a restart**, with nobody getting out of bed. For
many internal services, that's enough.

If a service needs less, that has to come from the application: two load balancers sharing an
address, and more than one server behind them. In this lab the web servers already work that way,
and [patching them one at a time](ROLLING-PATCH-CANARY-2026-12.md) dropped no requests. The load
balancer is still a single VM, so it gets the three minutes.

---

## 9. Known limits

- **Nested.** See the note at the top.
- **Both nodes now share one physical host.** If `swearengen` dies, so does the cluster. The lab
  tests losing a node, not losing a machine.
- **`nfs01` is a single point of failure.** Every VM disk is on it.
- **HA can't tell a broken node from missing storage.** Starting the lab with `nfs01` still off
  made HA move a VM to a node where its disk was just as unreachable. See
  [LAB-POWER-CYCLE-ANSIBLE-2026-12.md §2](LAB-POWER-CYCLE-ANSIBLE-2026-12.md#2-what-went-wrong-without-it).
- **One run of each test.** They're single measurements, not averages.
- **The watchdog itself was never made to fire.** Both failures cut power, so the dead node had
  nothing left to reset. A node that loses its network while still running hasn't been tested.
- **One network link** carries cluster traffic, storage and migration. A real cluster should
  separate them.

---

## 10. Quick reference

| Need | Command |
| --- | --- |
| Votes and quorum | `pvecm status` |
| HA state | `ha-manager status` |
| Move an HA VM | `ha-manager migrate vm:<id> <node>` |
| Take a VM out of HA's hands | `ha-manager set vm:<id> --state ignored` (`disabled` would stop the VM) |
| Which watchdog is in use | `journalctl -b -u watchdog-mux \| tail -1` |
| What happened in a failover | `journalctl -u corosync -u pve-ha-crm -u pve-ha-lrm` on the survivor |
| Time an outage | `ping -D -O <address> \| tee failover.log` |
| Kill a nested node | `qm stop <id>` on the physical host |
