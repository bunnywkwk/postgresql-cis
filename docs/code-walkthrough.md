# postgresql_cis: code walkthrough

One section per file. Decisions `Dn` are in `design-decisions.md`; every rule is in `rule-coverage.md`.

## defaults/main.yml

All user variables: install switch, data dir and port, level, 8 section switches, 72 rule switches with their site values.

| Key | Does | Why |
|---|---|---|
| `postgresql_cis_version` | `"18"`; every PGDG name and path is built from it | One place to change for a new version (D16) |
| `postgresql_cis_install` | `false` = harden what is installed | Install is opt-in (AGENTS) |
| `postgresql_cis_rule_<id>` | one switch per rule, all `true` | Full CIS by default; `false` = site exception |
| empty site values (`""`, `[]`, `{}`) | rule reports `NOT APPLIED` | No guessing of site values (D8) |
| `set_umask`, `lock_postgres_password`, `load_passwordcheck`, `log_replication_commands` | fix of a Manual rule, `true` | `mongodb8_cis` `fix_*` practice (D8) |

## vars/main.yml

Supported versions (`18`) and the PGDG names built from `postgresql_cis_version`: service, packages, `/usr/pgsql-<version>`; the postgres home. Values used once (socket `/run/postgresql`, the 6.10 TLS 1.3 suites) are in their task (D16).

## tasks/main.yml

| Key | Does | Why |
|---|---|---|
| `module_defaults` `group/community.postgresql.all` | every DB module uses socket, port, database `postgres` | Written once, not on 30 tasks |
| order | prelim, section 1, discover, sections 2 to 8, post | 1.4 creates the cluster before anything reads it (D7) |
| 3.1.x import with `become_user: postgres` | all 25 logging tasks run as postgres | Peer login; one place instead of 25 |

## tasks/prelim.yml

| Key | Does | Why |
|---|---|---|
| `setup` `min` | gathers facts only if the play did not | Plays run with `gather_facts: false` |
| assert | ansible-core >= 2.16.1, RHEL-family 8/9/10 | Fail fast |
| assert version | `postgresql_cis_version` in `postgresql_cis_supported_versions` | The rules use settings that exist only from 18 on (D16) |
| `package_facts` + `end_host` | stops cleanly when `postgresql<version>-server` is missing | No failure on hosts without PostgreSQL |
| `python3-psycopg2` | installs the driver | Needed by every `community.postgresql` module |

## tasks/install.yml

Key, then either the site mirror repository (`repo_mirror` set, D17) or the PGDG repository package (internet), module disable (EL 8/9), server + contrib (D9).

## tasks/discover.yml

| Key | Does | Why |
|---|---|---|
| start `postgresql-<version>` | the server runs | Rules from section 2 on need it |
| one `postgresql_query` | settings, roles (with admin attributes and inherited superuser), predefined role members, pg_hba rules, config errors, per-role settings, archiver, databases | One read for many reports (D7) |
| `postgresql_cis_preload` | loaded libraries, quotes removed | Start of the D4 list |

## tasks/section_1/cis_1.x.yml

1.1, 1.2, 1.5 report with `dnf`; 1.3 `systemd_service enabled`; 1.4 `initdb -k` with `creates`, `check-db-dir`, `pg_controldata` checksum line (D10); 1.6 `find contains`; 1.7 `grep /proc/*/environ`.

## tasks/section_2/cis_2.x.yml

| Key | Does | Why |
|---|---|---|
| 2.1 `bash -lc umask` as postgres | effective login umask | Same as CIS `su - postgres` |
| 2.1 `.pgsql_profile` | `umask 077` | `.bash_profile` is rewritten by the RPM (D11) |
| 2.3 `file state=link` without owner | history file becomes `/dev/null` link | owner on a link would change `/dev/null` itself |

## tasks/section_3/cis_3.1.x.yml

25 rules, each one `postgresql_alter_system` (D2). 3.1.3 notifies restart (postmaster). 3.1.4 creates the directory as root with `setype: _default` (D13).

## tasks/section_3/cis_3.2.yml

Install `pgaudit_18`, add to the preload list (D4), read `pg_file_settings`, `ALTER SYSTEM SET pgaudit.log` with `autocommit` (D5).

## tasks/section_4/cis_4.x.yml

| Key | Does | Why |
|---|---|---|
| 4.1 `getent shadow` + `user password_lock` | report, lock | `!` prefix = locked; PGDG `!!` is already locked |
| 4.3 / 4.4 / 5.5 loops | `intersect` with existing roles, `difference(['postgres'])` | `postgresql_user` creates a missing role; never lock out the role's own login |
| 4.5 to 4.7 | one query per database (`loop` over `discovered_pg.databases`) | Functions, grants and tables are per database |
| 4.8 | install, preload, `CREATE EXTENSION`, report | D6; `NOLOGIN` for postgres left to the site |

## tasks/section_5/cis_5.x.yml

5.1 `ps` + regex; 5.2 `listen_addresses` (restart); 5.3/5.4 from `pg_hba_file_rules`; 5.5 limits; 5.6 contrib + preload.

## tasks/section_6/cis_6.x.yml

| Key | Does | Why |
|---|---|---|
| 6.1 to 6.6 | report settings whose `source` is not the default, per context; config file errors; `pg_db_role_setting` | CIS compares with a baseline the site owns |
| 6.7 | `fips-mode-setup --enable` on 8/9 when the crypto policy is not FIPS | D15 |
| 6.8 | `copy` with `diff: false`, `ssl = on` | never print the key |
| 6.10 | `ssl_tls13_ciphers` with colons; `pg_stat_ssl` check | D12 |

## tasks/section_7/cis_7.x.yml, tasks/section_8/cis_8.x.yml

7.2 `log_replication_commands`; 7.4 `archive_command` then `archive_mode` (restart); 8.1 `temp_file_limit`; 8.2 `dnf pgbackrest`; the others report.

## tasks/post.yml

`postgresql_alter_system shared_preload_libraries` once, notify restart (D4).

## handlers/main.yml

`Restart postgresql` (postmaster settings), `Reload postgresql` (pgaudit.log, certificates). `ALTER SYSTEM` through the module reloads by itself.
