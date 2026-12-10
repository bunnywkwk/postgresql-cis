# postgresql18_cis: test results

## 1. Static checks (done 2026-12-09, workstation)

Raw output: `evidence/static-checks.txt`. Fake-data test playbook: `evidence/jinja-test.yml` (localhost, debug only: `ansible-playbook docs/evidence/jinja-test.yml`).

```text
$ yamllint .
(no output = pass)

$ ansible-lint
Passed: 0 failure(s), 0 warning(s) in 21 files processed of 22 encountered. Profile 'production' was required, and it passed.

$ ansible-playbook --syntax-check (ansible-core 2.16.19, community.postgresql 5.1.4)
playbook: static.yml

$ ansible-playbook --syntax-check (ansible-core 2.20.7)
playbook: static.yml

$ ansible-playbook --list-tasks | grep -c TAGS
138
```

Other checks done:

| Check | Result |
|---|---|
| Every benchmark ID (72) has one rule task, a switch in `defaults/main.yml`, the `rule_<id>` tag, the right `automated`/`manual` and `patch`/`audit` tags | pass (script compares the PDF table of contents with the task files) |
| Task titles equal the CIS titles | pass, 72 of 72 |
| Report expressions with fake data (preload parsing, 4.3, 4.5, 5.1, 5.4, 5.5, 6.2, empty query results), ansible-core 2.16 and 2.20, localhost, debug only | pass. Found and fixed: `union` changed the library order between versions (D4) |
| `community.postgresql` 5.1.4 modules parse with the Python 3.6 grammar (RHEL 8 target) | pass |

Not tested yet: anything on a server. That is section 2.

## 2. VM test plan (to run by the user)

Test project layout as in `mongodb8-cis-test`: `sysconfig/inventory.yml` with group `postgresql`, play with `become: true` and `include_role: postgresql18_cis`. Take a VM snapshot first.

Save screenshots in `docs/evidence-images/` as `NN-<os>-<scenario>-<result>.png`.

| # | Step | Command | Expected |
|---|---|---|---|
| 1 | Collections | `ansible-galaxy collection install -r roles/postgresql18_cis/requirements.yml -p ./collections` | `community.postgresql` installed |
| 2 | Not installed, install off | `ansible-playbook playbooks/main_playbook.yml` | Message "postgresql18-server is not installed ... nothing to harden"; `failed=0` |
| 3 | Install (VM with internet) | `-e '{"postgresql18_cis_install": true}'` (or set it in group_vars) | PGDG repo, server + contrib, `initdb` (1.4), restart at the end; `failed=0` |
| 4 | Rerun | same command | `changed=0` |
| 5 | Reports | scroll the run, or `... \| grep -E '"msg": "[0-9.]+ (PASS\|FAIL\|REVIEW\|NOT APPLIED)'` | 1.4 PASS (checksums), 3.1.4 / 4.2 / 5.2 / 6.8 / 7.4 NOT APPLIED or FAIL until site values are set |
| 6 | Effective settings on the VM | `sudo -iu postgres psql -XAtc "SHOW log_connections; SHOW shared_preload_libraries; SHOW pgaudit.log; SHOW ssl_min_protocol_version; SHOW ssl_tls13_ciphers"` | `all`; `pgaudit, set_user, $libdir/passwordcheck`; `ddl,write`; `TLSv1.3`; the 3 suites |
| 7 | Config file errors | `sudo -iu postgres psql -XAtc "SELECT name, error FROM pg_file_settings WHERE error IS NOT NULL"` | no rows |
| 8 | umask (2.1) | `sudo -iu postgres bash -lc umask` | `0077` |
| 9 | History (2.3) | `grep PSQL_HISTORY /etc/environment` | `PSQL_HISTORY=/dev/null` |
| 10 | Site values | set `postgresql18_cis_log_directory: /var/log/postgresql`, `_listen_addresses`, `_sudo_group`, `_ssl_cert_src`/`_key_src` (self-signed: `openssl req -new -x509 -days 365 -nodes -subj "/CN=<vm>" -keyout server.key -out server.crt`) and run | the rules change, one restart |
| 11 | Rerun | same | `changed=0` |
| 12 | Check mode | `--check --diff` | `changed=0`, no failure |
| 13 | SELinux (3.1.4) | `ls -Zd /var/log/postgresql; ausearch -m AVC -ts recent` | `postgresql_log_t`; no AVC |
| 14 | TLS (6.8 to 6.10) | `psql 'host=<vm> user=<role> sslmode=require' -c 'SELECT version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid()'` | `TLSv1.3` and one of the 3 suites |
| 15 | Repeat 2 to 12 on RHEL 8 and RHEL 10 | | same; 6.7 on RHEL 10 reports only |

Known limits to expect (not failures of the role):

- `--check` on a host where PostgreSQL is not installed or not running fails at the database query (the server does not exist yet).
- 3.2 `Set pgaudit.log` is skipped in `--check` (D5).
- 4.8 stays REVIEW: `postgres` can still log in (site step).
- 6.7 enables FIPS but needs a reboot you plan; rerun after the reboot shows PASS.
- 8.2 fails without EPEL (RHEL 8, 9 and 10: libssh2 is EPEL only): enable EPEL or set `postgresql18_cis_rule_8_2: false`.
- 1.4 fails when the OS hardening gave `postgres` `/sbin/nologin` (T-P3): give it `/bin/bash` first.
- 6.7 fails on a LUKS disk with Argon2 key slots (T-P4): convert them or set `postgresql18_cis_rule_6_7: false`.

## 3. Results

(Fill in after the VM runs: date, OS, run, `changed`/`failed`, screenshot file.)

| # | Date | OS | Run | Result | Evidence |
|---|---|---|---|---|---|
| 1 | 2026-12-09 | RHEL 9 (192.168.20.15, LUKS disk) | first runs from the plain control-node container (project `~/ansible-container/ansible-run/projects/postgresql-hardening`) | stopped at 1.4 (T-P3), then at 6.7 (T-P4); after the host fix and `rule_6_7: false` one run reached the end (recap not recorded) | `runs/second-run.log` in the run project |
| 2 | 2026-12-09 | RHEL 9 (same host, reverted to the snapshot) | fresh first run | waiting for the result | to record; then rerun `changed=0` and the manual checks (vault `documentation/postgresql-cis/postgresql-hardening-run.md` step 7) |
