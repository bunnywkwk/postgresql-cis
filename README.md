# postgresql_cis

Ansible role that hardens PostgreSQL to the **CIS PostgreSQL 18 Benchmark v1.0.1** (Level 1, all 72 rules).

| Item | Value |
|---|---|
| PostgreSQL | 18, from the PGDG repository (`postgresql18-server`). Set by `postgresql_cis_version`; package, service, path and extension names follow it. The role stops on a version its rules were not written for. PostgreSQL from AppStream is not in scope. |
| OS | RHEL 8, 9, 10 and compatible (Rocky, AlmaLinux, Oracle) |
| ansible-core | 2.16.1 or later on the control node |
| Collection | `community.postgresql` (4.x or 5.x): `ansible-galaxy collection install -r requirements.yml` |
| On the server | The role installs `python3-psycopg2` (needed by the collection). Run the play with `become: true`. |

The role finds the installed PostgreSQL of `postgresql_cis_version` and hardens it. When it finds none and `postgresql_cis_install` is `false`, it reports this and stops for that host without an error.

## Quick start

```bash
ansible-galaxy collection install -r requirements.yml
cat > site.yml <<'EOF'
- hosts: postgresql
  become: true
  roles: [postgresql_cis]
EOF
ansible-playbook -i inventory.yml site.yml --check --diff   # see what would change
ansible-playbook -i inventory.yml site.yml                  # harden
```

To install PostgreSQL first (PGDG repository, server and contrib packages), set `postgresql_cis_install: true`. On a host without internet, set `postgresql_cis_repo_mirror` to a local mirror: one dnf repository with the PostgreSQL packages, `python3-psycopg2` and the file `PGDG-RPM-GPG-KEY-RHEL`.

## How the role works

- Settings are written with `ALTER SYSTEM` (`postgresql.auto.conf`), as in the CIS remediation. This file wins over `postgresql.conf`.
- Each rule reads the current value first and changes only what differs. A second run reports `changed=0`.
- `shared_preload_libraries` (pgAudit 3.2, set_user 4.8, passwordcheck 5.6) is written once at the end. PostgreSQL restarts **once**, at the end of the run, when a setting that needs a restart changed.
- Manual rules report by default. Where CIS gives a fix, a variable next to the rule turns it on.
- The reports are `debug` messages that start with the rule ID and `PASS`, `FAIL`, `REVIEW` or `NOT APPLIED`. They show the values found at the start of the run.

## A new PostgreSQL version

`postgresql_cis_version` (default `"18"`) is the only place the version is set. When a new CIS benchmark comes out: compare its rules with this role, change the rules that differ, then add the version to `postgresql_cis_supported_versions` in `vars/main.yml`.

## Choose what runs

Every rule has a switch `postgresql_cis_rule_<id>` (dots become underscores). Sections have `postgresql_cis_section1` to `postgresql_cis_section8`. The benchmark has Level 1 rules only (`postgresql_cis_level_1`). All variables, with comments, are in `defaults/main.yml`.

Example `group_vars/postgresql.yml`:

```yaml
# Exceptions (rules this site does not apply)
postgresql_cis_rule_6_7: false            # FIPS: decided at OS level
postgresql_cis_rule_8_2: false            # no EPEL on these hosts

# Site values
postgresql_cis_log_directory: /var/log/postgresql
postgresql_cis_listen_addresses: "localhost, 192.0.2.10"
postgresql_cis_sudo_group: dba
postgresql_cis_ssl_cert_src: files/pki/server.crt
postgresql_cis_ssl_key_src: files/pki/server.key
postgresql_cis_connection_limits: {appuser: 20}
```

Switches are YAML booleans. On the command line use JSON: `-e '{"postgresql_cis_rule_6_7": false}'`.

## Audit only or remediate

```bash
ansible-playbook site.yml --check --diff               # read-only run of every rule
ansible-playbook site.yml --tags rule_3.1.20           # one rule
ansible-playbook site.yml --tags logging               # one topic
ansible-playbook site.yml --skip-tags rule_6.7         # all but one rule
```

## Rules that can break something

All rules are on by default (full CIS). Turn off in `group_vars` what your site cannot accept.

| Rule | Effect |
|---|---|
| 1.4 | Creates a cluster only when the data directory is empty. An existing cluster is never touched. |
| 2.3 | Replaces existing `.psql_history` files with a link to `/dev/null`. The history is lost. |
| 3.1.3, 3.2, 4.8, 5.2, 5.6, 7.4 | Restart PostgreSQL once at the end of the run (connections drop). |
| 3.2 | pgAudit: more classes in `postgresql_cis_pgaudit_log` give more log volume. |
| 4.1 | Locks the `postgres` OS password. Admins use `sudo -iu postgres`. |
| 4.3 | Listed roles also get `NOINHERIT`: they lose the privileges of the roles they are members of. |
| 5.2 | Clients that use another server address can no longer connect. |
| 5.6 | `CREATE/ALTER ROLE ... PASSWORD` with a short or simple plain-text password fails. |
| 6.7 | Switches the whole OS to FIPS mode on RHEL 8/9 and needs a reboot (the role does not reboot). RHEL 10 enables FIPS only at install. |
| 6.9 | `TLSv1.3`: clients that support only TLS 1.2 can no longer connect over TLS. |
| 7.4 | If `archive_command` fails, WAL files stay and can fill the disk. |
| 8.2 | `pgbackrest` needs `libssh2` from EPEL (RHEL 8, 9 and 10). Without EPEL the install fails. |

## Known deviations from the CIS text

| Rule | CIS text | Role |
|---|---|---|
| 1.6, 2.3, 2.4 | Search `/home`, `/root` (2.4: the whole disk) | Also the `postgres` home `/var/lib/pgsql`. 2.4 searches the homes and `/etc/sysconfig/pgsql`, not the whole disk. |
| 2.1 | `umask 077` in `.bash_profile` | In `~postgres/.pgsql_profile`. Every server package install writes `.bash_profile` again; it reads `.pgsql_profile`. |
| 3.1.4 | Example `/var/log/postgres` | Site value. Use `/var/log/postgresql`: SELinux labels it for PostgreSQL. |
| 3.1.5, 3.1.8 | Examples `postgresql-%Y%m%d.log`, `1h` | `postgresql-%a.log`, `1d`. With 3.1.7 this keeps 7 daily files. A dated name keeps every file; `1h` with `%a` empties the day's file every hour. |
| 4.8 | Last step `ALTER USER postgres NOLOGIN` | Reported, not done. The role and local admin tools log in as `postgres`. |
| 6.10 | TLS 1.3 suites, comma-separated, in `ssl_ciphers` and `ssl_tls13_ciphers` | `ssl_tls13_ciphers` with colons (OpenSSL format). `ssl_ciphers` only from a site value: OpenSSL rejects TLS 1.3 names there. With 6.9 at TLSv1.3 it is not used. |

## License

MIT
