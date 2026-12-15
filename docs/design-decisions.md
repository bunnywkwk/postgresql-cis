# postgresql18_cis: design decisions

Each decision: what was chosen, why, and the evidence. Built 2026-12-09 from the CIS PostgreSQL 18 Benchmark v1.0.1 (PDF in `~/Downloads`) and the 16 to 18 drift workbook (vault `documentation/cis-hardening/postgresql-16-vs-18/`). There was no earlier Ansible role for PostgreSQL 16 or 18.

## D1. One role for RHEL 8, 9 and 10, PGDG packages only

- **Decision:** one application role (`postgresql18_cis`), PGDG `postgresql18-*` packages, no OS version gates.
- **Why:** AGENTS.md: application roles are one role across OS versions. CIS installs from PGDG. Names and paths are the same on EL 8, 9 and 10.
- **User decision 2026-12-09:** stay on community PostgreSQL from PGDG, as the CIS benchmark is written for it. EDB Postgres Advanced Server (different product, packages, paths, own CIS benchmark) and Red Hat AppStream `postgresql-server` are not in scope.
- **Evidence:** PGDG has `postgresql18-server`, `pgaudit_18`, `set_user_18`, `pgbackrest` and `python3-psycopg2` for EL 8, 9 and 10 (directory listings of `download.postgresql.org/pub/repos/yum/18/redhat/rhel-{8,9,10}-x86_64/` and `.../common/...`, 2026-12-09). See `platform-notes.md`.

## D2. Settings with `community.postgresql.postgresql_alter_system`

- **Decision:** every setting rule is one `postgresql_alter_system` task. The role logs in as `postgres` over the local socket (peer).
- **Why:** it is the CIS remediation (`ALTER SYSTEM`). The module reads `pg_settings`, compares units (`1d` = `1440` min, `1GB` = `1048576` kB), changes only what differs, reloads by itself, and supports check mode. One task per rule; no separate AUDIT step (AGENTS: no AUDIT step for a declarative module).
- **Evidence:** module source, `community.postgresql` 4.2.0 and 5.1.4 (`ValueTime`, `ValueMem`, `PgParam.set`). `postgresql_set` is deprecated in 4.x and removed in 5.0.0 (CHANGELOG v5.0.0).
- **Alternative rejected:** `psql -c` with `command` (2 tasks per setting: audit + patch, own change detection); `lineinfile` in `postgresql.conf` (an `ALTER SYSTEM` value in `postgresql.auto.conf` would still win).

## D3. Values with a comma: write them with comma and space

- **Decision:** list values are written `"csvlog, stderr"`.
- **Why:** the module splits a value on commas and PostgreSQL stores a list as `a, b`. `a,b` would never match and report `changed` on every run.
- **Evidence:** `__construct_alter_system_query` (splits on `,` except `*_command`, `*_prefix`); `ValueString` compares the raw text.

## D4. `shared_preload_libraries`: one list, one write, one restart

- **Decision:** `discover.yml` reads the loaded libraries. 3.2, 4.8 and 5.6 add theirs with `(list + [lib]) | unique`. `post.yml` writes the list once and notifies `Restart postgresql`.
- **Why:** three rules change one setting (Lockdown auditd pattern, AGENTS.md). Each rule writing its own value would overwrite the others, and would restart three times.
- **Evidence:** test on localhost (`docs/evidence/jinja-test.yml`): `union` gave `$libdir/passwordcheck, pgaudit, set_user` on 2.16 and `set_user, pgaudit, $libdir/passwordcheck` on 2.20 (set order). `+ | unique` keeps the order on both. A changing order would report `changed` on every run.

## D5. `pgaudit.log` with `postgresql_query`, not `postgresql_alter_system`

- **Decision:** 3.2 reads `pg_file_settings` and runs `ALTER SYSTEM SET pgaudit.log = %s` only when it differs.
- **Why:** `postgresql_alter_system` fails with "Parameter ... does not exist" until pgaudit is loaded (after the restart at the end). `ALTER SYSTEM` accepts unknown custom settings since PostgreSQL 17. So the run needs one restart, not two.
- **Evidence:** module source (`get_attrs` fails when the name is not in `pg_settings`); PostgreSQL 17.0 release notes: "Allow ALTER SYSTEM to set unrecognized custom server variables". pgaudit source: `pgaudit.log` is `GUC_LIST_INPUT`; pgaudit must be in `shared_preload_libraries`.
- **Limit:** `ALTER SYSTEM` cannot run in a transaction, and `postgresql_query` check mode is a transaction. In `--check` this step is skipped.

## D6. set_user extension in the same run

- **Decision:** 4.8 runs `CREATE EXTENSION set_user` before the restart that loads it.
- **Why/Evidence:** set_user source has no "must be loaded via shared_preload_libraries" check (pgaudit has one). `pg_available_extensions` (the CIS pass check) only needs the package.

## D7. Shared reads in `discover.yml`, after section 1

- **Decision:** one read-only query after section 1 returns settings, roles, pg_hba rules, config file errors, per-role settings, archiver status and databases. Report rules use these facts.
- **Why:** many rules report the same catalogs (AGENTS: shared reads live in one place tagged `always`). It runs after section 1 because 1.4 creates the cluster. It cannot be in `prelim.yml`.
- **Effect:** reports show values found at the start of the run.

## D8. Rule behaviour by type

| Type | Behaviour | Rules |
|---|---|---|
| Automated, fixed CIS value | PATCH under the rule switch | 1.3, 1.4, 2.2, 2.3, 3.1.x (fixed values), 3.2, 4.8, 6.9, 6.10 (TLS 1.3 suites), 8.2 |
| Automated, value is the site's | PATCH when the site value is set; else `NOT APPLIED` | 3.1.4, 5.5, 6.8, 7.4 |
| Automated, fix is a decision per object | AUDIT report | 1.6, 1.7, 4.5, 6.2 |
| Manual, CIS gives one fix | AUDIT + PATCH behind a variable that defaults to `true` | 2.1, 4.1, 5.6, 7.2 |
| Manual, fix needs a site value | AUDIT + PATCH when the value is set | 1.2, 3.1.10, 4.2, 4.3, 4.4, 5.2, 6.11, 8.1 |
| Manual, people or design decision | AUDIT report only | 1.1, 1.5, 2.4, 4.6, 4.7, 4.9, 4.10, 5.1, 5.3, 5.4, 6.1, 6.3 to 6.6, 7.1, 7.3, 7.5, 8.3 |

- **Why:** AGENTS principle 5 and the `mongodb8_cis` practice (`fix_*: true` variables, name lists that are empty by default). Full CIS is on by default (principle 3, 2026-10-08).

## D9. Install from the PGDG repository package

- **Decision:** `install.yml` imports the PGDG key, installs `pgdg-redhat-repo-latest.noarch.rpm`, disables the AppStream `postgresql` module on EL 8/9, installs server and contrib.
- **Why:** these are the PGDG download page steps. The repository package follows PGDG changes; a hand-written `.repo` file would break.
- **Evidence:** the current repository package uses `rhel-$releasever_major.$releasever_minor` paths, and its post-install script fixes the dnf variables on EL 9.6 and older (`rpm -qp --scripts`, 2026-12-09).

## D10. Data checksums (1.4)

- **Decision:** `initdb` with `PGSETUP_INITDB_OPTIONS=-k`, only when `PG_VERSION` is missing. An existing cluster without checksums is reported, not changed.
- **Why:** CIS 18 note: checksums are default in 18; check them after an upgrade. `pg_checksums --enable` needs the server stopped and can take long: a change-window task.

## D11. umask in `.pgsql_profile` (2.1)

- **Why/Evidence:** the `postgresql18-server` post-install script writes `/var/lib/pgsql/.bash_profile` on every install. That file reads `/var/lib/pgsql/.pgsql_profile` ("This is not overridden by the RPMS").

## D12. 6.10 ciphers

- **Decision:** `ssl_tls13_ciphers = TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256:TLS_AES_128_CCM_SHA256`; `ssl_ciphers` only from a site value; 6.9 default `TLSv1.3`.
- **Why/Evidence:** drift workbook, rule 6.10: OpenSSL 3.5.9 gives "no cipher match" for both CIS values; colons work. With TLS 1.3 as minimum, `ssl_ciphers` is not used. Record the literal 6.10 `ssl_ciphers` check as an exception.

## D13. 3.1.4 log directory and SELinux

- **Decision:** site value, empty by default; the role creates the directory with `setype: _default`.
- **Evidence:** `file_contexts` (2026-12-09): `/var/log/postgresql(/.*)?` is `postgresql_log_t`; `/var/log/postgres` (the CIS example) has no entry. A directory that Ansible creates gets the parent's type (`var_log_t`) unless the default type is requested.

## D14. 3.1.5 and 3.1.8 defaults

- **Decision:** `postgresql-%a.log` and `1d` (PostgreSQL defaults), not the CIS examples.
- **Why:** CIS says "set per your logging policy"; the values are examples. With 3.1.7 (truncate on rotation) a weekday name keeps 7 files. A dated name never reuses a file (the disk fills). `1h` with `%a` truncates the current day's file each hour (PostgreSQL docs, `log_truncate_on_rotation`).

## D15. FIPS (6.7)

- **Decision:** RHEL 8/9: `fips-mode-setup --enable` when the crypto policy is not FIPS yet; no reboot. RHEL 10: report only.
- **Why:** CIS remediation. RHEL 10 has no `fips-mode-setup`; FIPS is set at install. Checks `ansible_facts['fips']` (`/proc/sys/crypto/fips_enabled`), not the `openssl version` text (RHEL does not print "fips" there).

## D16. One version variable, role renamed to postgresql_cis (2026-12-11)

- **Decision:** `postgresql_cis_version: "18"` in `defaults/main.yml` is the only place the PostgreSQL major version is set. `vars/main.yml` builds the PGDG names from it (service, packages, `/usr/pgsql-<version>`); tasks build `pgaudit_<version>`, `set_user_<version>`, `postgresql-<version>-setup` and the `dnf` package patterns. Prelim stops when the version is not in `postgresql_cis_supported_versions` (`["18"]`). The role and its variable prefix lose the `18`: `postgresql18_cis` becomes `postgresql_cis`. Values that PostgreSQL or CIS fix and that one task uses are in that task, not in `vars/`: socket `/run/postgresql` (`tasks/main.yml`), the three TLS 1.3 suites (6.10 block `vars`). Task names carry no version.
- **Why:** user direction 2026-12-11. A new PostgreSQL major changes only the names; a new CIS benchmark changes rules, which are reviewed by hand. The assert is needed: `log_connections = all` (3.1.20) and `ssl_tls13_ciphers` (6.10) do not exist before 18, so another version would fail halfway.
- **Revised:** D1 to D15 and the test records were written with the old prefix `postgresql18_cis_`; they are kept as written.
- **Evidence:** PGDG naming on RHEL (`postgresql<major>-server`, service `postgresql-<major>`, `/usr/pgsql-<major>`, `pgaudit_<major>`, `set_user_<major>`): `platform-notes.md`; render test in `evidence/static-checks.txt` (2026-12-11).

## D17. Offline hosts install from a site mirror (2026-12-15)

- **Decision:** `postgresql_cis_repo_mirror` (default `""`). Set = the role writes one dnf repository `pgdg-mirror` for that URL (`yum_repository`) and imports the key from `<mirror>/PGDG-RPM-GPG-KEY-RHEL`; the PGDG repository package is not installed. Empty = the official PGDG repository package and key from the internet, as before.
- **Why:** the KVM lab VMs have no internet; `web-server` serves packages on VLAN 1003. The `pgdg-redhat-repo` package always writes `.repo` files for `download.postgresql.org`, so the old comment "point them to a mirror" did not work: dnf fails on the unreachable repositories. A first version (same day) skipped the repository package with `repo_rpm: ""` and let the playbook add the mirror; revised the same day on user direction so that the role owns the mirror and the site sets one variable.
- **Mirror content:** the PostgreSQL packages from `.../yum/<version>/redhat/rhel-<n>-x86_64/`, `python3-psycopg2` from `.../yum/common/redhat/rhel-<n>-x86_64/` (prelim needs it), the key file, `createrepo_c` metadata.
- **Evidence:** not yet run on an offline host; first run on `vm-in-kvm` (RHEL 10) planned 2026-12-15.

## Alternatives that are easier to maintain (for the team to decide)

| Alternative | Gain | Cost | Advice |
|---|---|---|---|
| One data list of settings (`{id, param, value}`) and one looped `postgresql_alter_system` task, instead of 25 tasks in 3.1.x | About 300 fewer lines; a new setting is one line | `--tags rule_3.1.20` and the per-rule task name are lost; the team rejected this for `chrome_cis` (2026-10-09) | Keep per-rule tasks (current standard) |
| Ship a full `postgresql.conf` template | One file to review | Overwrites site tuning; `ALTER SYSTEM` values still win; not idempotent with other tools | Do not use |
| Drop the `fix_*`-style variables (2.1, 4.1, 5.6, 7.2) and use only the rule switch | 4 fewer variables | No "report only" mode for those rules without turning the report off too | Optional; small gain |
| Read settings with `postgresql_info` instead of the discovery query | No SQL in the role | Returns much more data; roles, hba and `pg_file_settings` errors still need queries | Keep the one query |
| `pg_hba.conf` rules from a site list with `postgresql_pg_hba` (5.3, 5.4, 7.1) | 5.3/5.4 become PATCH rules | Who connects from where is a design per site; a wrong list locks out applications | Add only if the team wants it |
| Drop the AppStream module-disable step (EL 8/9) | 1 task less | PGDG names (`postgresql18-*`) do not clash with the module today, but PGDG documents the step | Keep (vendor step) |
