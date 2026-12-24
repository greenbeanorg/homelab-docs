# Forcing All DNS Through the Pi-holes with the OPNsense API — 2026-12

**Status: in use since 2026-12-21.**

DHCP tells clients to use the Pi-holes, but nothing made them. Any device can
ignore DHCP and ask a public resolver directly, and one was. An Ansible role
now builds the firewall policy through the OPNsense API, reads back what the
firewall stored, tests the result with live traffic, and switches its own rules
off if a test fails.

| Traffic from a client | What happens |
| --- | --- |
| Plain DNS (53) to anything but our DNS servers | Redirected to the primary Pi-hole |
| Plain DNS on MGMT, from anything but our DNS servers | Blocked (§3) |
| DNS over TLS or QUIC (853) | Blocked |
| DNS over HTTPS (443) to a known resolver address | Blocked |
| DNS over HTTPS by name | The Pi-holes refuse to resolve the name |

- **Firewall:** OPNsense 26.7
- **Code:** `ansible/opnsense-dns-enforce.yml`, `ansible/roles/opnsense_dns_enforce`
  and `ansible/pihole-lists.yml` in
  [homelab-automation](https://github.com/greenbeanorg/homelab-automation)
- **Related:** [DNS.md](DNS.md) (the Pi-holes),
  [AUTHORITATIVE-DNS.md](AUTHORITATIVE-DNS.md) (ns1 and ns2)

---

## 1. Who was going around the Pi-holes?

Before writing any rules, the firewall's own state table was sampled to see who
was doing it. OPNsense's root shell is csh, so the loop is wrapped in `sh -c`:

```bash
ssh root@10.79.10.1 "sh -c 'for i in \$(jot 60); do pfctl -ss | grep -E \":(53|853) \"; sleep 10; done'" \
  | grep --line-buffered -vE '10\.79\.10\.(250|249|53|54)'
```

Anything printed is a device talking DNS to something other than the DNS servers.

One device showed up: **Home Assistant OS**, opening DNS over TLS connections to
Cloudflare. Its own DNS settings were right. HAOS has a built-in Cloudflare
fallback, and it was in use even though both Pi-holes were working:

```bash
ha dns info | grep fallback          # fallback: true
ha dns options --fallback=false
ha dns restart
```

A second capture, limited to that host, stayed empty.

So the rules in this document are a guardrail, not a fix for a live problem. They
cover the next device, or an update that turns the fallback back on.

---

## 2. Why redirect instead of block

A device with a hard-coded resolver usually doesn't try another one when it's
blocked; it just looks broken. With a redirect it asks `8.8.8.8`, the Pi-hole
answers, and it carries on, filtered.

Encrypted DNS can't be redirected this way, because the client checks the
server's certificate. Blocking it is the only option. Many clients then fall back to
plain DNS, which the redirect catches.

---

## 3. The rules

Two aliases:

| Alias | Type | Contents |
| --- | --- | --- |
| `DNS_Servers` | hosts | Both Pi-holes, ns1 and ns2: allowed to resolve upstream |
| `DoH_IPs` | URL table, refreshed daily | HaGeZi's encrypted-DNS address list (1,465 addresses on day one) |

Four rules, each with a description starting `DNS enforce:`, which is how the role
finds them again:

| Rule | Interfaces |
| --- | --- |
| Redirect 53, from not `DNS_Servers` to not `DNS_Servers`, to `10.79.10.250` | SERVERS, CLIENTS, IOT, GUEST, LAB, DHCPTEST, WireGuard |
| Block 853, TCP and UDP | All nine internal interfaces |
| Block 53 from not `DNS_Servers` | MGMT |
| Block 443 to `DoH_IPs`, TCP and UDP (so HTTP/3 too) | All nine internal interfaces |

**MGMT gets a block, not a redirect.** The Pi-holes are on that subnet. A
redirected client there would send its query through the firewall but get the reply
straight from the Pi-hole, from an address it never asked, and drop it.

**The DNS servers are excluded in both directions.** As sources, so Unbound on the
Pi-holes can still reach the internet. As destinations, so a query meant for ns1
isn't quietly answered by a Pi-hole.

---

## 4. How the role applies them

```bash
cd ~/git/homelab-automation/ansible
ansible-playbook opnsense-dns-enforce.yml
```

1. **Check the API first.** Fetch the empty rule templates and stop if a field the
   role relies on is missing, in case an upgrade renamed one.
2. **Create or update the aliases and rules**, matched by name and description, so
   a second run doesn't add duplicates.
3. **Read every rule back** and compare it with what was sent.
4. **Apply.**
5. **Test with real traffic** from the control node, which is subject to the same
   rules as any other host on its VLAN:

| Test | Passes when | Proves |
| --- | --- | --- |
| `dig @9.9.9.9 pi.hole` | A Pi-hole's address comes back | The redirect works. Quad9 has no such name |
| DoH request straight to `1.1.1.1` | The connection fails | The block works at the firewall, with no DNS lookup involved |
| `dig @10.79.10.53 pi.hole` | No Pi-hole address comes back | Our own servers are **not** redirected |

6. **If anything fails once rules are being written,** disable every `DNS enforce` rule,
   re-apply, and report which task failed.

None of the rules touch SSH, and the 443 block only matches public resolvers, so a
bad run can't lock out the API that has to undo it.

---

## 5. What went wrong on the way

### 5.1 The API said "saved" and dropped the field

The first version put the alias in the NAT rule's `source.address` and
`destination.address`. OPNsense 26.7 answered `"result": "saved"`, and stored both
blank. A blank address means *any*, so the rule redirected all DNS, including
queries to ns1 and ns2.

The first test still passed. "Does Quad9 traffic reach a Pi-hole?" is true for a
correct rule and for one that catches everything.

Two fixes came out of it: aliases go in `source.network` and `destination.network`,
and the role gained the read-back (step 3) and the third test (step 5).

**A test that only checks the thing you wanted can't see that you also got
something you didn't.**

### 5.2 One rule became more than a hundred

`pfctl -sn` listed over a hundred port 53 redirects instead of 14. Global NAT
reflection was on, and it copies a redirect onto every internal interface. The rule
now sets `natreflection: disable`. The right count is 14: TCP and UDP on seven
interfaces.

### 5.3 There's no savepoint for these rules

The plan was to apply with an automatic 60-second rollback. In 26.7, neither the
destination NAT nor the filter API has a savepoint endpoint, so the role does its
own cleanup (step 6).

---

## 6. Blocklists as code

The block on DoH by name comes from a Pi-hole list. That list had been added by hand
on both Pi-holes, so all four lists moved into a playbook:

```bash
ansible-playbook -i pihole/inventory.yml pihole-lists.yml -K
```

It adds or re-enables what's declared, rebuilds gravity only where something changed,
then checks that both Pi-holes return `0.0.0.0` for `dns.google`. Lists added in the
UI are left alone unless you pass `-e pihole_prune_lists=true`.

---

## 7. Known limits

- **The redirect has one target.** Clients using DHCP's settings can use either
  Pi-hole. Redirected queries only go to the primary, so they fail while it's down.
- **The DoH list can't be complete.** A resolver that isn't on it, or DNS inside a VPN,
  gets through.
- **The 443 block covers whole addresses.** Anything else hosted on a listed address
  is unreachable too, such as the web page at `https://1.1.1.1`.
- **IPv4 only.** IPv6 is off on this network. Turning it on without matching rules
  would open a way around all of this.
- **The live tests run from one VLAN.** A client on CLIENTS was checked by hand after
  the first good run.
- **Failure cleanup needs the API.** If the API stops answering partway through, the
  rules stay as they are.
- **Runs always report `changed=0`.** Ansible's `uri` module never reports a change, so
  the recap doesn't tell you whether anything was different.
- **Certificate checking is off** for the API calls, because the firewall uses a
  self-signed certificate.

---

## 8. Quick reference

| Need | Command |
| --- | --- |
| Apply or repair the policy | `ansible-playbook opnsense-dns-enforce.yml` |
| Is the redirect live? | `dig @9.9.9.9 pi.hole +short` → `10.79.10.250` |
| Redirect rules loaded | `ssh root@10.79.10.1 "pfctl -sn \| grep 'port = domain'"` → 14 lines |
| Is an address on the DoH list? | `ssh root@10.79.10.1 "pfctl -t DoH_IPs -T test 1.1.1.1"` |
| DoH names blocked | `dig @10.79.10.250 dns.google +short` → `0.0.0.0` |
| Turn it all off | Disable the rules starting `DNS enforce:` in the OPNsense UI, then Apply |
| Added a VLAN or changed a DNS server | Edit the role's `defaults/main.yml`, then re-run |
| After an OPNsense upgrade | Re-run the playbook; step 1 catches API changes |
