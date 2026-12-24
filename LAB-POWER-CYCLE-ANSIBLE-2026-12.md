# Powering a Nested Proxmox HA Lab On and Off with Ansible — 2026-12

**Status: in use. Two cold starts and one shutdown timed on 2026-12-24.**

The lab is a two-node nested Proxmox cluster with a QDevice, shared NFS
storage and an HA-managed load balancer. It isn't needed every day, but
switching it off by hand in the wrong order makes the cluster react as if
something had failed. Two playbooks now do it in the right order:

- `lab-down.yml` shuts everything down cleanly and records what was running.
- `lab-up.yml` starts it again, waits for each layer to be healthy, and
  starts only the VMs that were running before.

| Run | Time | Result |
| --- | --- | --- |
| `lab-down.yml`, everything running | 1 m 06 s | All guests off, nothing forced |
| `lab-up.yml`, from fully off | 2 m 43 s | All VMs up, load balancer confirmed by HA |
| `lab-up.yml`, already running | 12 s | `changed=0` on every host |

- **Code:** `lab-fleet/` in
  [homelab-automation](https://github.com/greenbeanorg/homelab-automation)
- **Trigger:** a wrong-order start on 2026-12-23 (§2)
- **The cluster itself:** how it was built and how it behaves when a node dies is in
  [PROXMOX-HA-NESTED-LAB-2026-12.md](PROXMOX-HA-NESTED-LAB-2026-12.md)

---

## 1. The lab

| Guest | Role | Runs on |
| --- | --- | --- |
| `nfs01` (VM 964) | NFS server; holds every lab VM's disk | `dority` |
| `qnetd01` (CT 965) | QDevice, the cluster's third vote | `dority` |
| `pve1` (VM 960), `pve2` (VM 961) | Nested Proxmox nodes, cluster `labcl` | `swearengen` |
| `lb1` (201) | HAProxy, the only guest under HA | inside `labcl` |
| `web1`–`web3` (211–213) | nginx behind `lb1` | inside `labcl` |
| `mig-rocky01` (302) | Rocky Linux VM | inside `labcl` |

Each layer needs the one below it:

```text
VMs in the cluster
  └── pve1 + pve2          need 2 of 3 votes, and storage for the VM disks
        ├── qnetd01        third vote
        └── nfs01          every VM disk
```

So the start order is `nfs01`, `qnetd01`, `pve1` and `pve2`, then the VMs.
Shutdown is the reverse.

---

## 2. What went wrong without it

On 2026-12-23 the cluster nodes came up while `nfs01` was still off. HA tried
to start `lb1`, couldn't reach its disk, and moved it to the other node, where
the disk was just as unreachable. The fix by hand was to take `lb1` away from
HA, start `nfs01`, wait for the storage, hand `lb1` back, and migrate it home.

HA did what it's designed to do. It just can't tell "this node is broken" from
"the storage isn't on yet".

---

## 3. Shutting down

```bash
cd lab-fleet
ansible-playbook -i power-inventory.yml lab-down.yml --check   # changes nothing
ansible-playbook -i power-inventory.yml lab-down.yml
```

1. **Check the VMIDs.** VM 961 is `pve2` on `swearengen` but a different VM on
   another host. If a name doesn't match its ID, the play stops before
   changing anything.
2. **Record the running VMs** on each node. An existing list is never
   overwritten, so a second run after a failure keeps the first, complete one.
3. **Set `lb1` to `disabled` in HA.** `stopped` isn't enough: HA still
   relocates a `stopped` guest when its node goes away.
4. **Shut down the other VMs** and wait until none are running.
5. **Shut down `pve1`, then `pve2`.** With the QDevice still up, the last node
   keeps quorum until it's off.
6. **Shut down `qnetd01`, then `nfs01`**, and turn off their start at boot so
   a reboot of `dority` doesn't bring half the lab back.

Nothing is ever forced off. If a guest ignores the shutdown, the play stops
and can be run again.

---

## 4. Starting up

```bash
ansible-playbook -i power-inventory.yml lab-up.yml
```

1. Start `nfs01` and `qnetd01`, and turn their start at boot back on.
2. Start `pve1` and `pve2`, then wait for SSH.
3. **Wait for quorum** on both nodes.
4. **Wait for the NFS storage** to be `active` on both nodes. This check
   prevents the failure in §2.
5. Hand `lb1` back to HA.
6. Start the recorded VMs, then delete the list. VMs that were off stay off.
   That matters here: `mig-ubuntu01` (301) is deliberately stopped.
7. **Wait for HA to report `lb1` as started.**

The quorum check did real work in both timed starts. `pve2` answered on SSH
before it had joined the cluster, and the play waited:

```text
TASK [Wait for quorum]
ok: [pve1]
FAILED - RETRYING: [pve2]: Wait for quorum (30 retries left).
ok: [pve2]
```

---

## 5. Lessons

### 5.1 The first timing was wrong

The first version of `lab-up.yml` finished in 54 seconds. It asked HA to start
`lb1` and ended there, without checking that it had. With the check in step 7,
the same start took 2 m 43 s. `lb1` accounts for nearly all of the difference:
about 1 m 45 s of waiting.

**A playbook that finishes isn't the same as a service that's up.** Time the
second one.

The likely cause is HA's cluster-wide locks. They have a 120-second lifetime,
and after a full shutdown the old ones probably have to expire before a new
master can act. That fits the delay but hasn't been confirmed. To check, read
the CRM and LRM logs after a cold start:

```bash
journalctl -b -u pve-ha-crm -u pve-ha-lrm --no-pager
```

### 5.2 `any_errors_fatal` doesn't cover unreachable hosts

Before the first real run, both playbooks were tested against stand-in
versions of `qm`, `pct` and `pvesh`. One test made `pve1` unreachable over
SSH. The play for the lab VMs stopped, but the **next** play carried on and
powered off both nodes, with their VMs neither shut down nor recorded.

The fix is a gate. Each node sets a fact once its VMs are off, and the play
that powers nodes off refuses to run unless every running node has set it:

```yaml
- name: Refuse to continue unless every running node was emptied first
  ansible.builtin.assert:
    that: hostvars[item].lab_vms_off | default(false)
  loop: "{{ groups['labcl_running'] | default([]) }}"
```

### 5.3 Read before writing

The first version set start at boot and the HA state on every run, so a repeat
run always reported changes. It now reads both first. A run against a healthy
lab reports `changed=0`, which makes it usable as a quick health check too.

---

## 6. Verifying a start

```bash
ansible -i power-inventory.yml labcl -m shell -a 'pvecm status | grep Quorate; qm list; ha-manager status'
for i in 1 2 3 4 5 6; do curl -s -m 5 http://10.79.60.21/ | head -1; done
```

After the first cold start on 2026-12-24, both nodes were quorate, `lb1` was
under HA on `pve2`, and six requests rotated evenly:

```text
<h1>Welcome to web1</h1>
<h1>Welcome to web2</h1>
<h1>Welcome to web3</h1>
<h1>Welcome to web1</h1>
<h1>Welcome to web2</h1>
<h1>Welcome to web3</h1>
```

---

## 7. Known limits

- **`nfs01` is a single point of failure.** Every lab VM's disk is on it. HA
  protects against losing a node, not against losing the storage.
- **It checks HA's view of `lb1`, not the web page.** The `curl` test in §6 is
  still a manual step.
- **VMIDs are fixed in `power-inventory.yml`.** Moving a guest to another host
  means editing that file.
- **One timed run of each kind.** These are single measurements, not averages.

---

## 8. Quick reference

| Task | Command |
| --- | --- |
| Can Ansible reach everything? | `ansible -i power-inventory.yml all -m ping` |
| Preview a shutdown | `ansible-playbook -i power-inventory.yml lab-down.yml --check` |
| Shut down | `ansible-playbook -i power-inventory.yml lab-down.yml` |
| Start | `ansible-playbook -i power-inventory.yml lab-up.yml` |
| Quorum | `pvecm status` |
| Storage state | `pvesm status --storage nfs-lab` |
| HA state | `ha-manager status` |
| Saved VM list on a node | `cat /root/lab-running-vms.json` |
