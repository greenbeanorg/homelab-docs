# Wiki Server Rebuild: Recovery Design and Timed Test

| | |
| --- | --- |
| **Status** | Design. Nothing built or timed yet |
| **Written** | 2026-12-25, before any test, so the targets can't be adjusted to fit the result |
| **Covers** | `cochran`, the internal wiki: [XWIKI-RHEL10.md](XWIKI-RHEL10.md) |

The wiki's data has been restored in a test. The server never has. This page sets
a recovery target, explains how the server would be rebuilt from nothing, and says
how that will be measured.

---

## 1. What is being protected

The operations pages for the network, and the page history. XWiki itself can be
downloaded again. The pages can't.

**The failure planned for:** `garrett`, the host the wiki runs on, is gone, disk
included. The NAS, the control node (`merrick`) and a second Proxmox host
(`dority`) still work.

## 2. Targets

| | Target | Why |
| --- | --- | --- |
| **Time to recover** | 60 minutes | The wiki explains how to run other services, but none of them needs it to keep running. An hour without it is an inconvenience. A day would not be, because it is most wanted when something else is broken |
| **Data that can be lost** | 24 hours of edits | One person edits it, and the backup is nightly. Losing a day means retyping a page or two. If a backup fails, an alert goes out and the possible loss grows to 48 hours until it is fixed |
| **Manual steps** | None after starting the commands | Anything done by hand is a step someone has to remember under pressure |

**The clock** starts at `terraform apply`, with no VM present. It stops when every
check in section 5 passes. Noticing the failure and deciding to rebuild are not
counted, so a real outage would last longer than the measured time.

A run that takes 61 minutes, or needs a hand, is recorded as a miss.

## 3. Design

```
Git ──► Terraform ──► VM on dority ──► Ansible ──► packages, config, SELinux
                                          │
NAS, last nightly backup ─────────────────┴──► database and data directory
```

| Decision | Why |
| --- | --- |
| Configuration comes from Git, data from the backup | Restoring old config files over a new server hides whatever the Ansible role gets wrong. The backed-up copies are used only for comparison |
| Built on `dority` | It has 27 GB of memory free, and it proves the wiki doesn't need `garrett` |
| Tomcat stays stopped until the data is back | Started on an empty database, XWiki would create its own tables and get in the restore's way |
| The database role is created before the restore | A single-database dump doesn't include login roles or their passwords |
| Terraform has its own directory, state and committed provider lock file | A mistake can't touch the existing containers, and the rebuild uses a provider version that was tested |
| The API account on `dority` gets only the rights it needs | Creating one VM doesn't need an administrator |

### Keeping the test away from the live wiki

- The test VM has its own ID (980), name (`wiki-test`) and address (10.79.20.114).
- **XWiki and nginx are configured with the test address.** The backed-up config
  says `wiki.greenbean.org`. Left alone, a link could lead to the live wiki and a
  check would pass against the wrong server.
- The nightly backup job is never installed on it.
- It gets no DNS record and no monitoring.
- It is destroyed at the end of each session. The daily NetBox check would
  otherwise report it as an unknown server.

## 4. What the rebuild depends on

"Git and the backup" is not the whole list:

| Needed | Where it is | If it's missing |
| --- | --- | --- |
| RHEL 10.3 disk image | Placed on `dority` beforehand; second copy on `merrick` | Download it again with a Red Hat login |
| XWiki 17.10.16 `.war` | xwiki.org | No rebuild. Keeping a copy on the NAS would remove this risk |
| RHEL packages | Red Hat, after registration | No rebuild |
| Passwords and the registration key | `secrets.yml`, not in Git; backed up nightly from `merrick` | Restore that file first |

Packages are the current versions, not the ones the lost server had. That is what
a real rebuild would get.

## 5. Checks that stop the clock

All run against the test address:

1. The restored database holds as many documents as the dump.
2. The login page shows its form.
3. After logging in, the DNS operations page shows its text.
4. SELinux is enforcing, with no denials from Tomcat, nginx or PostgreSQL.
5. Tomcat and PostgreSQL listen on localhost only.

## 6. Out of scope

- **Losing `swearengen`.** It runs both the NAS and the control node. That
  recovery starts from the off-site copy and needs its own plan.
- **Moving the wiki's name to the new server.** A real recovery would add this
  DNS change. The test must not make it.
- **TLS**, which the live wiki doesn't have yet.

## 7. Alternatives rejected

| Alternative | Why not |
| --- | --- |
| Restore a whole-VM backup | Probably faster, and worth adding. But it brings back everything on the old server, known or not, and doesn't show that the build is understood |
| Keep a second wiki running | Costs 6 GB of memory all day to save an hour, for one user |
| Proxmox high availability | Needs a cluster and shared or replicated storage. It also doesn't help with a bad upgrade or deleted data |
| Back up more often | Little gain while one person edits a few pages a day |

## 8. Result

Not run yet.
