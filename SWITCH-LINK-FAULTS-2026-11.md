# Two Link Faults on the Core Switch: a Stuck Port and 20% Corrupt Frames — 2026-11

**Status: resolved, 2026-11-05. Both faults fixed and verified.**

A desktop with no network led to a second, worse problem. While checking the switch
after a firmware upgrade, about one in five frames arriving from the internet
turned out to be corrupt.

| Fault | What it looked like | Cause | Fix |
| --- | --- | --- | --- |
| Desktop port | No network at all | The switch port stopped responding after the PC slept | Turn the port off and on |
| Internet port | 23% ping loss, internet otherwise up | Corruption on the 10G link between the fiber module and the switch | Fixed speed instead of auto-negotiation |

- **Device:** MikroTik CRS310-8G+2S+, RouterOS 7.22.2, upgraded to 7.25.1 that morning
- **Time to fix:** about 5 minutes for the first fault, about 10 for the second

---

## 1. Timeline

| Time | Event |
| --- | --- |
| Nov 4, 08:47 | The desktop's port logs `link down` and never comes back |
| Nov 5, ~04:40 | The desktop has no network. Another machine on the same VLAN is fine |
| 04:44:58 | The port is turned off and on |
| 04:45:03 | Link up at 2.5 Gbit/s. **First fault fixed** |
| 04:51 | Config exported and backed up before upgrading |
| ~04:52 to 04:58 | RouterOS and boot firmware upgraded |
| 05:02 | A routine check from the switch shows 23% loss to the internet |
| 05:07 | The loss is narrowed to one port, with 19,078 corrupt frames |
| 05:10 | The error count is still climbing, so it isn't startup noise |
| ~05:12 | Auto-negotiation turned off, speed fixed at 10G |
| 05:14 | 50 of 50 pings answered. **Second fault fixed** |
| 05:28 | Still only 3 errors after about 968,000 frames |

---

## 2. Fault 1: a port that never woke up

"Can't ping the gateway" looks like an addressing problem. It wasn't:

```text
/interface ethernet print                 # no R flag: the port isn't running
/interface ethernet monitor ether3 once   # no-link, nothing heard from the other end
```

With no link, the address, VLAN and gateway settings don't matter yet.

**The switch's log dated the failure.** For two months the port had followed a
pattern: 2.5 Gbit/s while the PC was on, then 10 Mbit/s while it slept, because the
network card stays on for Wake-on-LAN. On Nov 4 the link dropped and the slow one
never followed.

```text
/interface ethernet disable ether3
/interface ethernet enable ether3
```

The link was back five seconds later. A different port had shown the same symptom in
August and recovered when the switch was restarted.

**A stale label cost some time.** Another port was marked `SPARE` but was carrying
traffic. It was a Proxmox host's uplink, found by matching its MAC address.

---

## 3. Fault 2: one frame in five

### Finding where the loss starts

| Ping from the switch to | Loss |
| --- | --- |
| The router | 0% |
| The internet | 2 to 23% |

The local network was clean, so the problem was past the router. The internet
connection enters through a fiber module in one of the switch's SFP+ ports, and the
error counters pointed straight at it:

| Port | Corrupt frames (`rx-fcs-error`) | Good frames |
| --- | --- | --- |
| Router's internet side | 0 | 78,168 |
| Router's local side | 0 | 91,226 |
| **Fiber module** | **19,078** | 58,230 |

Every Ethernet frame carries a checksum. When it doesn't match, the switch drops the
frame. All the errors were on frames coming in.

### Ruling things out

| Suspect | Check | Result |
| --- | --- | --- |
| The fiber | Light levels and temperature | Normal |
| The upgrade changed a setting | Compared the exports from before and after | No change to that port |
| Noise from the module restarting | Read the counters again, a minute apart | Still climbing |

The third check mattered most. The module had just restarted, so leftover errors were
a fair theory:

| Between readings | New corrupt frames | New good frames | Error rate |
| --- | --- | --- | --- |
| 1 and 2 | 624 | 2,311 | 21% |
| 2 and 3 | 91 | 382 | 19% |

That left the short electrical link between the module and the switch port. A module
can have a healthy fiber side and a bad link to the switch it's plugged into.

### The fix

```text
/interface ethernet set sfp-sfpplus1 auto-negotiation=no speed=10G-baseSR-LR
/interface ethernet reset-counters sfp-sfpplus1
```

| Check | Result |
| --- | --- |
| Errors after about 30,500 frames | 3, from the moment the link came back |
| Ping to the internet | 50 of 50 |
| Errors after about 968,000 frames | Still 3 |

---

## 4. What isn't known

- **When the corruption started.** Restarting for the upgrade reset the counters, and
  nobody had read them before. It may have been there earlier, in a milder form, or
  the new firmware may have brought it on.
- **Why the desktop's port locked up.** Turning it off and on fixed the symptom. Two
  ports have done it, which could be firmware or hardware.

---

## 5. Lessons

1. **Check the link before the address.** No link, no point looking at anything above it.
2. **Ping from each hop.** Clean to the router and lossy beyond it cleared the whole
   local network in one step.
3. **Read error counters twice.** One reading says errors happened. Two say whether
   they still are.
4. **Read the counters before an upgrade too.** An export of the config was saved
   beforehand, but not the error counts, so there was nothing to compare with.
5. **Check the network after every change, even when it looks fine.** The internet was
   up. Only a routine ping found the 23% loss.
6. **Keep port labels true.** A wrong label is worse than none.

---

## 6. Quick reference

| Task | Command |
| --- | --- |
| Which ports have a link? | `/interface ethernet print` (`R` = running) |
| Link details | `/interface ethernet monitor <port> once` |
| Error counters | `/interface ethernet print stats where name=<port>` |
| Restart a port | `/interface ethernet disable <port>`, then `enable` |
| A port's history | `/log print where message~"<port>"` |
| What's on a port? | `/interface bridge host print where interface=<port>` |
| Before an upgrade | `/export file=pre-upgrade`, then copy it off the switch |
