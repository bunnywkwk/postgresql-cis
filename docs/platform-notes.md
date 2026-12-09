# postgresql18_cis: platform notes

Facts the role relies on, with the command that found them. Checked 2026-12-09 from the workstation (no PostgreSQL 18 host yet). Items marked **VM** must be confirmed on the test VM.

## Packages (PGDG)

| Item | EL 8 | EL 9 | EL 10 | Source |
|---|---|---|---|---|
| `postgresql18-server` | yes (18.7) | yes (18.7) | yes | repo listing |
| `pgaudit_18` | yes | yes | yes | repo listing |
| `set_user_18` | 4.3.0 | 4.3.0 | 4.3.0 | repo listing |
| `pgbackrest` | yes | yes | yes | repo listing (common) |
| `python3-psycopg2` | 2.9.5 | 2.9.12 | 2.9.13 | repo listing (common) |
| Repository package | 200 | 200 | 200 | `curl -I .../reporpms/EL-<n>-x86_64/pgdg-redhat-repo-latest.noarch.rpm` |

```bash
curl -s https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ | grep -o 'pgaudit_18-[^"<]*rpm' | sort -V | tail -1
curl -s https://download.postgresql.org/pub/repos/yum/common/redhat/rhel-10-x86_64/ | grep -o 'python3-psycopg2-[^"<]*rpm' | sort -V | tail -1
```

- `passwordcheck.so` (5.6) and `pgcrypto.control` (6.11) are in `postgresql18-contrib`, not in the server package: `rpm -qlp postgresql18-contrib-18.7-1PGDG.rhel9.9.x86_64.rpm | grep -E 'passwordcheck|pgcrypto.control'`.
- `pgbackrest` needs `libssh2`: EPEL on EL 8/9 (CIS 8.2 text) and on EL 10 too (`dnf -C repoquery --qf '%{name}-%{version} %{repoid}\n' libssh2` on AlmaLinux 10: `libssh2-1.11.1 epel`, 2026-12-09).

## Paths and service (from the EL 9 server RPM)

| Item | Value | Command |
|---|---|---|
| Service | `postgresql-18`, `Environment=PGDATA=/var/lib/pgsql/18/data/`, `ExecReload=/bin/kill -HUP $MAINPID` | `rpm2cpio ... \| cpio -idm; cat usr/lib/systemd/system/postgresql-18.service` |
| Binaries | `/usr/pgsql-18/bin` (`postgresql-18-setup`, `postgresql-18-check-db-dir`, `pg_controldata`, `pg_checksums`) | same |
| initdb options | `-A scram-sha-256 --auth-local=peer` + `$PGSETUP_INITDB_OPTIONS` | `grep initdbcmd usr/pgsql-18/bin/postgresql-18-setup` |
| postgres user | uid 26, home `/var/lib/pgsql`, shell bash | `rpm -qp --scripts` (sysusers line) |
| `.bash_profile` | written by every server install; sources `/var/lib/pgsql/.pgsql_profile` | `rpm -qp --scripts` (post-install) |
| Extension dir | `/usr/pgsql-18/share/extension` | CIS 2.2 |
| Library dir (`$libdir`) | `/usr/pgsql-18/lib` | RPM file list |

So a new PGDG cluster already passes 5.3 (local = peer) and 5.4 (host = scram-sha-256).

## SELinux

```bash
grep -E '^/var/(log|lib)/.*(pgsql|postgres)' /etc/selinux/targeted/contexts/files/file_contexts
```

- `/var/log/postgresql(/.*)?` = `postgresql_log_t` (use this for 3.1.4).
- `/var/log/postgres` (CIS example) = no entry, so `var_log_t`.
- `/var/lib/pgsql(/.*)?` = `postgresql_db_t`.

Checked on the Fedora workstation policy. **VM:** `matchpathcon /var/log/postgresql` on RHEL 9.

## PostgreSQL 18 behaviour used by rules

| Fact | Rule | Source |
|---|---|---|
| `log_connections` is a list; `all` = receipt, authentication, authorization, setup_durations | 3.1.20 | PostgreSQL 18 docs, runtime-config-logging |
| `ALTER SYSTEM` accepts unknown custom settings (17+) | 3.2 | PostgreSQL 17.0 release notes |
| `ssl_tls13_ciphers` is new; `ssl_ecdh_curve` renamed `ssl_groups` | 6.4, 6.10 | CIS 18 text |
| Data checksums on by default for new clusters | 1.4 | CIS 18 rule 1.4 note |
| `log_file_mode`, `unix_socket_permissions` show as `0600`/`0777` in `pg_settings` | 3.1.6 | CIS 6.3/6.4 example output |

## Collection

| Item | Value |
|---|---|
| `community.postgresql` | 4.2.0 (system) and 5.1.4 (Galaxy, 2026-12-09); both work |
| psycopg | `psycopg2 >= 2.5.1` or `psycopg >= 3.1.8` on the server |
| Python 3.6 (RHEL 8 target) | 5.1.4 modules and module_utils parse with the 3.6 grammar (`ast.parse(..., feature_version=(3, 6))`). **VM:** run on RHEL 8. |

## To confirm on the VM

1. `dnf -q repoquery --installed --qf '%{name} %{from_repo}' 'postgresql18*'` prints `pgdg18` (1.1).
2. `/etc/dnf/modules.d/postgresql.module` exists after `dnf -qy module disable postgresql` (install, EL 8/9).
3. `SHOW log_connections` after the role: `all`; rerun `changed=0` (3.1.20).
4. `SELECT setting FROM pg_settings WHERE name='log_file_mode'` shows `0600` and 3.1.6 stays `ok` on rerun.
5. `pg_file_settings` shows `pgaudit.log = ddl,write`; after the restart `SHOW pgaudit.log` = `ddl,write` (3.2).
