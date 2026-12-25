# Internal Wiki on RHEL 10: XWiki, Tomcat and PostgreSQL with SELinux Enforcing

The homelab's internal wiki, built the way a RHEL shop would run a supported Java
application: packages from Red Hat's repositories where they exist, SELinux
enforcing, only SSH and HTTP open to the network, and a backup that has been
restored.

| | |
| --- | --- |
| **Status** | In use. Built 2026-12-21, restore-tested 2026-12-24, checked against this page 2026-12-25 |
| **Host** | `cochran`, 10.79.20.113 (VM 106 on `garrett`; 2 vCPU, 6 GB RAM, 40 GB disk) |
| **Address** | `http://wiki.greenbean.org/`, internal only |
| **OS** | RHEL 10.3, registered, SELinux enforcing, firewalld |
| **Stack** | nginx 1.26, Tomcat 10.1, OpenJDK 21, PostgreSQL 16, XWiki 17.10.16 LTS |
| **Restore test** | Database: 1,698 of 1,698 documents. Files: 974, no differences |

Related: [MONITORING.md](MONITORING.md) (the login-page probe),
[RESTIC-BACKUP.md](RESTIC-BACKUP.md) (the off-site copy),
[AUTHORITATIVE-DNS.md](AUTHORITATIVE-DNS.md) (the wiki's names).

---

## 1. Design

```
browser ──► nginx :80 ──► Tomcat 127.0.0.1:8080 ──► PostgreSQL 127.0.0.1:5432
            (open)        XWiki                      database "xwiki"
                            └─► /var/lib/xwiki/data  attachments, extensions, search index
```

| Decision | Why |
| --- | --- |
| RHEL, not a rebuild | Registration and subscriptions are part of the job on a RHEL fleet |
| RHEL 10, not 9 | XWiki 17 needs Tomcat 10. RHEL 9 ships Tomcat 9 |
| Packaged Tomcat, Java, PostgreSQL, nginx and JDBC driver | `dnf update` patches all of them. Only XWiki itself is updated by hand |
| The `.war` file, not a container | Tomcat, SELinux and systemd stay visible and manageable |
| Tomcat and PostgreSQL on localhost only | nginx is the only way in, even if the firewall were off |
| 6 GB of RAM for a 1.5 GB Java heap | Java uses far more than its heap. It was built with 4 GB, which was too small (§7) |

---

## 2. PostgreSQL

```bash
sudo dnf -y install postgresql-server postgresql-jdbc
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

The role and database were created from the control node. The password goes in on
standard input, so it never appears in a command line or shell history on the
server:

```bash
ssh cochran 'cd /tmp && sudo -u postgres psql -v ON_ERROR_STOP=1 -q' <<EOF
CREATE ROLE xwiki LOGIN PASSWORD '$PW';
CREATE DATABASE xwiki OWNER xwiki ENCODING 'UTF8' TEMPLATE template0;
ALTER SYSTEM SET shared_buffers = '512MB';
EOF
```

**RHEL's default rejects the application's login.** `pg_hba.conf` uses `ident` for
connections to 127.0.0.1, which checks the system user and ignores the password.
A Java application needs password login:

```bash
H=/var/lib/pgsql/data/pg_hba.conf
sudo cp -a $H $H.orig
sudo sed -i -E '/^host/ s/(ident|trust|md5)$/scram-sha-256/' $H
sudo systemctl restart postgresql
```

---

## 3. Tomcat

```bash
sudo dnf -y install java-21-openjdk-headless tomcat
echo 'JAVA_OPTS="-Xms512m -Xmx1536m -Djava.awt.headless=true -Dfile.encoding=UTF-8"' \
  | sudo tee /etc/sysconfig/tomcat
```

In `/etc/tomcat/server.xml`, the HTTP connector got `address="127.0.0.1"`. Tomcat's
sample applications and admin console weren't installed.

---

## 4. XWiki

```bash
V=17.10.16
U=https://nexus.xwiki.org/nexus/content/groups/public/org/xwiki/platform/xwiki-platform-distribution-war/$V
F=xwiki-platform-distribution-war-$V.war
sudo dnf -y install unzip policycoreutils-python-utils
cd /tmp && curl -fLO $U/$F && curl -fLO $U/$F.sha1
echo "$(cat $F.sha1)  $F" | sha1sum -c

sudo systemctl stop tomcat
sudo mkdir /var/lib/tomcat/webapps/xwiki
sudo unzip -q /tmp/$F -d /var/lib/tomcat/webapps/xwiki
sudo ln -s /usr/share/java/postgresql-jdbc.jar /usr/share/tomcat/lib/postgresql-jdbc.jar
```

- **Unpack straight into `webapps`.** New files take the folder's SELinux label.
  Files moved from `/tmp` keep the label they had there.
- **Link the database driver, don't copy it.** `dnf` then keeps it patched.

Three files in `WEB-INF` changed:

| File | Change |
| --- | --- |
| `hibernate.cfg.xml` | The default HSQLDB block replaced with the PostgreSQL one: URL, user, driver, two extra properties, and the `xwiki.postgresql.hbm.xml` mapping |
| `xwiki.properties` | `environment.permanentDirectory = /var/lib/xwiki/data/` |
| `xwiki.cfg` | `xwiki.home=http://wiki.greenbean.org/` |

`hibernate.cfg.xml` holds the database password, so it is `root:tomcat`, mode 640.

The first visit in a browser runs XWiki's setup wizard, which creates the admin
account and installs the standard pages. Afterwards, viewing without a login and
self-registration were both turned off.

---

## 5. SELinux

Tomcat and nginx are both confined on RHEL. The access they needed was granted
before each part started, and the build finished with no denials.

A few have been logged since, none from the wiki: `auditctl` reading the audit log
folder, and Red Hat Insights writing to the package database folder. SELinux
refused both and nothing broke, so no rule was added for them.

```bash
# XWiki's data directory: let Tomcat write there
sudo mkdir -p /var/lib/xwiki/data
sudo chown -R tomcat:tomcat /var/lib/xwiki && sudo chmod 750 /var/lib/xwiki
sudo semanage fcontext -a -t tomcat_var_lib_t "/var/lib/xwiki(/.*)?"
sudo restorecon -Rv /var/lib/xwiki

sudo setsebool -P tomcat_can_network_connect_db 1    # Tomcat to PostgreSQL
sudo setsebool -P httpd_can_network_connect 1        # nginx to Tomcat
```

| Without it | What you would see |
| --- | --- |
| The file label | Tomcat can't write its data directory |
| `tomcat_can_network_connect_db` | XWiki can't reach its database |
| `httpd_can_network_connect` | nginx returns `502 Bad Gateway` |

### When something is denied: a worked example

This one was caused on purpose the day before, on a separate Rocky Linux 9 lab VM.
nginx served a site from a new folder, `/data/site`. The permissions were fine and
every request returned 403.

**Read the log first:**

```bash
sudo ausearch -m AVC -c nginx -ts today -i
```

```text
avc:  denied  { getattr } for  pid=6039 comm=nginx path=/data/site/index.html
  scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:default_t:s0
  tclass=file permissive=0
```

In words: nginx (`httpd_t`) was refused access to a file labelled `default_t`,
which means the policy has no rule for that path. The label is wrong, not the
policy.

| Step | HTTP status |
| --- | --- |
| Before | 403 |
| `chcon -R -t httpd_sys_content_t /data/site` | 200 |
| `restorecon -RF /data/site` (a routine relabel) | **403 again** |
| `semanage fcontext -a -t httpd_sys_content_t '/data/site(/.*)?'` | 403, rule saved but files unchanged |
| `restorecon -RFv /data/site` | 200 |
| A second relabel | 200 |
| A new file in the folder | 200 |

- **`chcon` looks like a fix and isn't.** The next relabel undoes it.
- **Don't follow `audit2why` blindly.** It suggested building a module with
  `audit2allow`. That would let nginx read *everything* labelled `default_t`,
  anywhere on the server.
- **SELinux stayed enforcing throughout.** Turning it off would have removed
  protection from the whole server to fix one folder.

---

## 6. nginx and the firewall

`/etc/nginx/conf.d/xwiki.conf`:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    listen [::]:80;
    server_name wiki.greenbean.org cochran.greenbean.org;
    client_max_body_size 64m;

    location = / { return 302 /xwiki/; }

    location /xwiki/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $connection_upgrade;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_read_timeout 300s;
    }
}
```

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --remove-service=cockpit --remove-service=dhcpv6-client
sudo firewall-cmd --reload
sudo firewall-cmd --list-services     # http ssh
```

RHEL's default zone also allows the Cockpit console and a DHCPv6 client. This
server uses neither. Closing the port doesn't stop Cockpit from listening, so its
socket is turned off too:

```bash
sudo systemctl disable --now cockpit.socket
```

One more rule lets the monitoring server, and nothing else, reach node_exporter on
port 9100.

---

## 7. What went wrong

**The VM was sized around the Java heap, and Java uses more than its heap.** Four
days after the build, a check of this page against the server found 206 MB of
memory available out of 3.6 GB, and no swap. Nothing had been killed, but one spike
could have taken down Tomcat or PostgreSQL.

| | Measured with 4 GB |
| --- | --- |
| Java heap limit | 1.5 GB |
| Memory Java was really using | 2.8 GB |
| Available over 22 hours | 207 to 252 MB |

`-Xmx` limits only the heap. Loaded classes, compiled code, threads and buffers come
on top. The flat line over 22 hours, from Prometheus, ruled out a steady leak: the
VM was simply too small. It now has 6 GB. Right after the restart 4.0 GB was
available, but Java had only just started. At its earlier size that would be a
little over 2 GB.

Prometheus had recorded the shortage, but no rule was watching for it, so it was
found by hand. Low memory now alerts on every Linux host
([MONITORING.md](MONITORING.md), section 6.1).

**Pages didn't save.** The editor showed "Failed to join the realtime
collaboration", and an edited page turned out never to have been stored. XWiki's
editor uses a WebSocket, and the first nginx config didn't pass the upgrade
headers. With the `map` block and the two headers in section 6, live editing
connected and saves worked.

**The new name didn't resolve.** A pre-build check had looked up
`wiki.greenbean.org` before the record existed, so both Pi-holes had cached the
"no such name" answer. `pihole reloaddns` on each one cleared it.

---

## 8. Backup and restore

A systemd timer runs at 22:50 Eastern. It dumps the database, archives the data
directory and the changed config files, and copies both to the NAS. Restic takes
them off-site at midnight. Code:
[`host-backup.sh`](https://github.com/greenbeanorg/homelab-automation/blob/master/backup/host-backup.sh)
and [`host-backup.yml`](https://github.com/greenbeanorg/homelab-automation/blob/master/ansible/host-backup.yml).

- The run fails if the dump has no data for XWiki's main table, or if a listed
  file is missing.
- The server's SSH key can only write to its own folder on the NAS, and can't
  delete.
- Files are named by weekday, so the last seven are always there.
- A failed or missed run alerts a phone.

**Restore test, 2026-12-24.** The dump was read back from the NAS into a scratch
database next to the live one. The file archive was compared with the live files:

```bash
B=/mnt/tank/storage/important/backup/GREENBEAN.ORG/cochran
W=aba@10.79.20.113
D=thu        # the day to test

ssh $W 'cd /tmp; sudo -u postgres createdb restore_test'
ssh aba@10.79.20.20 "cat $B/cochran-xwiki-$D.dump" \
  | ssh $W 'cd /tmp; sudo -u postgres pg_restore --exit-on-error -d restore_test'
for db in xwiki restore_test; do
  ssh $W "cd /tmp; sudo -u postgres psql -Atc 'select count(*) from xwikidoc' $db"
done
ssh $W 'cd /tmp; sudo -u postgres dropdb restore_test'
ssh aba@10.79.20.20 "cat $B/cochran-files-$D.tar" | ssh $W 'sudo tar -C / -df -'
```

| Check | Result |
| --- | --- |
| Restore into the scratch database | No errors |
| Documents, live and restored | 1,698 and 1,698 (nearly all are XWiki's own pages) |
| 974 files compared with the live ones | No differences |

---

## 9. Monitoring

- **node_exporter** for the host.
- **A probe of the login page.** It passes only if the login form is on the page,
  which needs nginx, Tomcat, XWiki and the database all working. Checking that
  port 80 answers would miss a dead database.

---

## 10. Known limits

- **No TLS yet.** Logins cross the internal network unencrypted.
- **Built by hand.** There is no Ansible role for the wiki, only for its backup.
- **A full rebuild hasn't been rehearsed.** The data restores. How long a new
  server takes from nothing isn't known.
- **The document count matched, not every row.** The restore test compared totals.
- **The download check is weak.** The SHA-1 file came from the same server as the
  download, so it catches corruption, not tampering.
- **No swap.** A memory spike has only the spare RAM to absorb it.
- **One VM, one host.** If `garrett` is down, so is the wiki.
- **XWiki updates are manual,** and one hasn't been done yet.

---

## 11. Quick reference

| Task | Command |
| --- | --- |
| Is it up? | `curl -s -o /dev/null -w '%{http_code}\n' http://wiki.greenbean.org/xwiki/bin/login/XWiki/XWikiLogin` (200 or 401) |
| Services | `systemctl status nginx tomcat postgresql` |
| XWiki log | `sudo journalctl -u tomcat --since '-15 min'` |
| SELinux denials today | `sudo ausearch -m AVC -ts today -i` |
| Local SELinux rules | `sudo semanage fcontext -l -C` |
| Memory, and Java's share | `free -m; ps -o rss,comm -C java` |
| Open ports | `ss -ltn` (8080 and 5432 on localhost only) |
| Back up now | `sudo systemctl start host-backup` |
| Last backup | `sudo journalctl -u host-backup -n 8 --no-pager -o cat` |
