# postgresql18_cis: session handoff

Where the role stands and how to resume on another workstation. State as of 2026-12-09 (evening wrap up).

## State

| Item | Status |
|---|---|
| Role | `postgresql18_cis` in `postgresql-cis/`: all 72 rules of CIS PostgreSQL 18 Benchmark v1.0.1 (37 PATCH, 35 AUDIT) |
| Target | Community PostgreSQL 18 from PGDG on RHEL 8, 9, 10 (user decision 2026-12-09, D1). EDB and AppStream not in scope |
| Static checks | yamllint, ansible-lint production, syntax on ansible-core 2.16.19 and 2.20.7, fake-data test: pass (`test-results.md` section 1) |
| Review fixes (pushed, `788c8f8`) | `postgresql_alter_system` added to `module_defaults` (not in the collection's `all` group); 8.2 libssh2 is EPEL only on EL 10 too |
| Not committed yet | troubleshooting T-P3 (postgres nologin), T-P4 (FIPS vs LUKS Argon2), 6.7 LUKS warning in `defaults/main.yml`, `test-results.md` section 3, this file |
| Host test | 2026-12-09 on RHEL 9 192.168.20.15 from the plain control-node container: one run reached the end; host reverted, fresh first run started, result not seen yet (`test-results.md` section 3) |
| Git | `github.com/bunnywkwk/postgresql-cis`, branch `main`. The user pushes |

## Open decisions

1. **Discovery before install (`tasks/prelim.yml`)**: proposed, waiting for the user's yes. Today `install.yml` runs before `package_facts`, so with `postgresql18_cis_install: true` the PGDG repository is added even when PostgreSQL 18 is already installed. Proposal: `package_facts` first; install only when `postgresql18-server` is missing; name other PostgreSQL server packages found (AppStream `postgresql-server`, `postgresql17-server`, EDB `edb-as*`) in the stop message; gather packages again after an install.
2. **`docs/` as a plain folder or a link to the vault**: plain folder now; copied to the vault `documentation/postgresql-cis/` at wrap up.

## Next steps

1. Record the fresh first run, the rerun (`changed=0`) and the manual checks: vault `documentation/postgresql-cis/postgresql-hardening-run.md` steps 5 to 7. The user also reviews the code.
2. Commit and push the uncommitted docs (see State).
3. Decide item 1 above, then make the change.
4. Rest of the VM test plan: `test-results.md` section 2 (`--check`, site values, TLS 6.10, RHEL 8 and 10).
3. Put the results and screenshots in `test-results.md` section 3 and `evidence-images/`.
4. Errors found in the test go in `troubleshooting.md` (`T-Pn`).

## Resume on a new workstation

```bash
git clone <repo-url> postgresql-cis && cd postgresql-cis
python3.12 -m venv ~/.ansible-2.16.1-env && ~/.ansible-2.16.1-env/bin/pip install 'ansible-core>=2.16.1,<2.17'   # one control node for RHEL 8, 9, 10
ansible-galaxy collection install -r requirements.yml -p ./collections
yamllint . && ansible-lint                                                                                       # lint tools (uv tools on the old workstation)
```

- Benchmark PDF: `~/ansible-cis/cis-pdf/CIS_PostgreSQL_18_Benchmark_v1.0.1.pdf` (moved there 2026-12-09; never commit it; `.gitignore` blocks `*.pdf`).
- Do not target web-server 192.168.20.10: it runs Zabbix's AppStream PostgreSQL (port 5432, same `postgres` account).
- 16 to 18 drift workbook: vault `documentation/cis-hardening/postgresql-16-vs-18/`.

## Files to read first

| File | For |
|---|---|
| `README.md` | Use, variables, risky rules, deviations from the CIS text |
| `rule-coverage.md` | What every rule does |
| `design-decisions.md` | Why (D1 to D15) and the easier alternatives |
| `test-results.md` | Checks done and the VM test plan |
