# Rolling Patches with a Canary, Broken on Purpose — 2026-12

**Status: working. Tested with a planted fault on 2026-12-19. Lab fleet.**

An Ansible playbook patches three web servers behind HAProxy without dropping
requests. It starts with one server and stops if that one fails. To find out whether it
really stops, a fault was planted on the first server.

| Run | Result | Time | Requests during the run |
| --- | --- | --- | --- |
| Healthy | All three patched, one rebooted | 1 m 29 s | 966 sent, 0 failed |
| Fault planted | Stopped at the first server | 36 s | 453 sent, 0 failed |
| Fault planted, pre-check added | Stopped before touching the server | 2.5 s | Not counted; all three servers still answering |

- **Code:** `lab-fleet/patch.yml` in
  [homelab-automation](https://github.com/greenbeanorg/homelab-automation)
- **Fleet:** `web1` to `web3` (nginx, Ubuntu) behind `lb1` (HAProxy), VMs in a nested
  Proxmox cluster. See
  [LAB-POWER-CYCLE-ANSIBLE-2026-12.md](LAB-POWER-CYCLE-ANSIBLE-2026-12.md)

---

## 1. What the playbook does

```yaml
serial: [1, 2, "100%"]
max_fail_percentage: 0
```

One server, then two, then everyone left. If any server in a batch fails, the run ends.
For each server:

1. **Pre-check:** `nginx -t`. Is it healthy before we touch it?
2. **Drain it** in HAProxy and wait for its connections to finish.
3. Install updates.
4. **Reboot if the policy says so** (§2).
5. Make sure nginx is running.
6. **Ask the server itself for a page**, from the control node.
7. Put it back in HAProxy and wait for HAProxy to agree it's up.

A server that fails at any point after step 2 never reaches step 7, so it stays out of the
load balancer.

---

## 2. Who reboots

The playbook holds the rule. The inventory decides who it applies to:

```yaml
when: reboot_policy == 'always' or (reboot_policy == 'if_needed' and reboot_file.stat.exists)
```

| File | Setting |
| --- | --- |
| `group_vars/all.yml` | `if_needed` |
| `group_vars/lb.yml` | `never` |
| `host_vars/web1.yml` | `always`: the canary always proves it can come back from a reboot |

---

## 3. Counting what users see

`reqloop.sh` sends requests to the load balancer in a second terminal, about nine a second,
and counts every one that fails or takes more than two seconds.

```text
total=966 ok=966 failed=0 seconds=110
```

That covers the whole healthy run, including `web1`'s reboot.

---

## 4. Breaking the canary

A bad config file went onto `web1`:

```bash
echo "this is broken" | sudo tee /etc/nginx/conf.d/broken.conf
```

The site kept working. nginx only reads its config when it starts or reloads, so the fault
sat there unnoticed until the next reboot. That's how patching often gets the blame for a
change someone made weeks earlier.

The run drained `web1`, updated it, rebooted it, and failed at step 5:

```text
TASK [Make sure nginx is started]
fatal: [web1]: FAILED! => Unable to start service nginx
NO MORE HOSTS LEFT
```

`web2` and `web3` were never touched and carried all the traffic. 453 requests, none failed.

**Finding the cause.** The timestamps settled it:

| Time (UTC) | Event |
| --- | --- |
| 17:34:26 | `broken.conf` written |
| 17:34:53 | `web1` boots |
| 17:35:13 | nginx fails, naming `broken.conf:2` |

The bad file came before the reboot. The patch exposed the fault; it didn't cause it.

After the fix, the whole playbook was run again, not just `web1`. It's safe to repeat, so
nobody has to remember where it stopped.

---

## 5. Adding the pre-check

The canary limited the damage, but one server still went down to deliver the news.
`nginx -t` would have found the same fault while `web1` was still serving. It became the
first task, and the test was repeated:

| | Without the pre-check | With it |
| --- | --- | --- |
| Time to fail | 36 s | 2.5 s |
| `web1` rebooted | Yes | No |
| `web1` still serving | No | Yes |

**A canary limits the damage. A pre-check avoids it.** Both stay, because the pre-check only
finds faults somebody thought to look for.

---

## 6. Known limits

- **A batch of two is aggressive for three servers.** While `web2` and `web3` are out,
  `web1` is alone. Batch size should come from how many servers you can lose and still
  carry the load.
- **Package versions aren't pinned.** Each server gets whatever the mirror has when its turn
  comes, so later batches could get something the canary never tested. In one run `web2` was
  already up to date before its turn, probably from Ubuntu's automatic updates.
- **The drained state lives in HAProxy's memory.** Restarting HAProxy clears it, and then only
  the health check keeps a failed server out.
- **The pre-check only covers nginx.** Free disk space and pending package problems aren't
  checked.
- **`lb1` is a single load balancer,** and this playbook doesn't patch it.
- **Lab scale.** Three small servers and a synthetic request loop.

---

## 7. Quick reference

| Task | Command |
| --- | --- |
| Check the syntax | `ansible-playbook patch.yml --syntax-check` |
| Patch the web servers | `ansible-playbook patch.yml` |
| Count failed requests | `bash reqloop.sh` in a second terminal, Ctrl-C for totals |
| Who is serving? | `for i in {1..6}; do curl -s --max-time 5 http://10.79.60.21/ \| grep Welcome; done` |
| After a failure | Fix the server, test it (`sudo nginx -t`), run the whole playbook again |
| Dry run on one server | `sudo ./patch.sh` on that server (add `--apply` to patch it) |
