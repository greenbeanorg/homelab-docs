# Slow VM: Is It the VM or the Hypervisor? — 2026-12

**Status: complete. Run on 2026-12-20. Lab VMs, deleted afterwards.**

"The VM is slow" can be the VM's own workload, or the host holding it back. Both
look much the same to the people using it. This lab caused two host-side problems
on purpose, to see which numbers find them and which ones hide them.

| Fault | What gave it away | What looked fine |
| --- | --- | --- |
| Two busy VMs sharing one CPU core | `%steal` 49.66 in the guest | The host was 75% idle |
| A 100 IOPS limit on the VM's disk | `r_await` 39.92 ms in the guest | `%iowait` stayed at 0, and the host's disk was quiet |

- **Host:** `garrett` (Proxmox, i7-7700K, 4 cores / 8 threads)
- **VMs:** `noisy` and `victim`, Ubuntu, 2 vCPUs and 1 GB each

---

## 1. The short version

1. **In the guest, check `%steal`.** High means the VM is ready to run and the
   host isn't giving it CPU.
2. **Steal near zero and `%user` high?** It's the VM's own workload. Moving it to
   a similar host won't help.
3. **For disk, check `r_await` and `w_await`,** not `%iowait`.
4. **Confirm on the host, one VM at a time.** The host average can hide a starved
   VM.
5. **Change one thing, then run the same test again.**

```bash
iostat -xzy 10 1      # in the guest: steal, iowait and await together
```

`-y` skips the first report, which is an average since boot.

---

## 2. CPU: two VMs, one core

Both VMs were pinned to the two threads of one physical core, so four busy vCPUs
shared two threads. The other three cores stayed free.

```bash
cat /sys/devices/system/cpu/cpu3/topology/thread_siblings_list    # 3,7
qm set 981 --affinity 3,7
qm set 982 --affinity 3,7
```

`victim` ran the same 30-second job each time:

```bash
stress-ng --cpu 2 --cpu-method matrixprod -t 30 --metrics-brief
```

| `victim` | Alone | Sharing the core | After the move |
| --- | --- | --- | --- |
| `%user` | 98.15 | 50.29 | 99.15 |
| `%steal` | 1.85 | **49.66** | 0.85 |
| Work done, ops/s | 1,688 | **859** | 1,881 |
| Host idle | Not measured | 75% | 49% |

Half the CPU time went missing, and half the work went with it.

### What would have misled me

- **The host average.** 75% idle looks healthy. The host was *busier* after the
  fix, and the VM was faster.
- **Pressure (PSI) inside the guest.** It read 0.05 while the VM ran at half
  speed. The guest thinks its tasks are running and can't see the queue on the
  host.
- **CPU time inside the guest.** `stress-ng` reported about 60 seconds of CPU time
  while getting roughly half of that. A process can look like it's at 100% in a
  starved VM.

### Finding the VMs from the host

Proxmox puts each VM in its own cgroup, so the host can report pressure per VM:

```bash
for id in 981 982 943; do
  echo "VM $id: $(head -1 /sys/fs/cgroup/qemu.slice/$id.scope/cpu.pressure)"
done
```

| VM | `some avg10` during the fault |
| --- | --- |
| 981 `noisy` | 43.83 |
| 982 `victim` | 43.84 |
| 943, not involved | 0.00 |

### The fix

`victim` was moved to another core while it ran, with `noisy` still at full load:

```bash
taskset -acp 2,6 "$(cat /run/qemu-server/982.pid)"    # now
qm set 982 --affinity 2,6                             # and at the next start
```

There was no reboot. The core was the only change, and the same test went back to
full speed, so the shared core was the cause. In production the equivalent is
live-migrating one of the VMs to a quieter host.

---

## 3. Disk: a limit nobody remembers

A read limit was added to `victim`'s disk. It's the kind of setting that gets
added for a good reason and then forgotten.

```bash
qm set 982 --scsi0 local-lvm:vm-982-disk-0,iops_rd=100,size=8G
```

`fio` ran 4 KB random reads with 4 requests in flight. The wait can be predicted:
**requests in flight ÷ requests per second**, so 4 ÷ 100 = 40 ms.

| `victim` | No limit | 100 IOPS limit |
| --- | --- | --- |
| Reads per second | 27,358 | **100** |
| `r_await` | 0.13 ms | **39.92 ms** |
| `%util` | 67 | 99.7 |
| `%iowait` | 0 | **0** |
| PSI io in the guest (`avg10`) | 0.85 | 0.10 |
| PSI io on the host (`avg10`) | Not measured | 0.01 |

**`%iowait` missed it completely.** Requests took about 300 times longer and it
stayed at 0. `fio` was using asynchronous I/O, so nothing was counted as waiting.
Software that uses async I/O can look the same.

**`%util` doesn't settle it either.** It only says a request was in flight, so it
can't tell a busy disk from a limited one.

A slow guest on a quiet host points to something in between. Here the VM's config
showed it:

```bash
qm config 982 | grep -E 'iops|mbps'
```

---

## 4. Predictions that were wrong

Expected results were written down before each run. Two were off:

- **Speed after the move.** Expected slightly under 1,688 ops/s, measured 1,881.
  One run can't explain that, so the claim is "back to full speed", not "faster
  than before".
- **`%util` without the limit.** Expected near 100, measured 67.

---

## 5. Known limits

- **One run per case.** The gaps are far too big to be noise, but the exact
  figures would move a little on a repeat.
- **Pinning made it tidy.** On a real host, contention comes from many VMs moving
  between cores, so steal is usually lower and less steady.
- **Only two causes were tested.** Memory pressure, network and slow shared
  storage weren't.
- **VMware is different.** Guests there often don't report steal. Check CPU Ready
  on the host.

---

## 6. Quick reference

| Question | Command | Read |
| --- | --- | --- |
| Is the host holding back CPU? | `iostat -xzy 10 1` in the guest | `%steal` |
| Is the disk slow for this VM? | Same | `r_await`, `w_await` |
| Which VMs are waiting for CPU? | `head -1 /sys/fs/cgroup/qemu.slice/<id>.scope/cpu.pressure` on the host | `some avg10` |
| Is the host's disk under pressure? | `head -1 /proc/pressure/io` on the host | `some avg10` |
| Is there a disk limit? | `qm config <id> \| grep -E 'iops\|mbps'` | Any match |
| Is the VM pinned? | `qm config <id> \| grep affinity` | CPU list |
