# postgresql_cis: session handoff

Where the role stands and how to resume on another workstation. State as of 2026-12-11.

## State

| Item | Status |
|---|---|
| Role | `postgresql_cis` (was `postgresql18_cis`, renamed 2026-12-11, D16) in `postgresql-cis/`: all 72 rules of CIS PostgreSQL 18 Benchmark v1.0.1 (37 PATCH, 35 AUDIT) |
| Target | Community PostgreSQL 18 from PGDG on RHEL 8, 9, 10 (user decision 2026-12-09, D1). EDB and AppStream not in scope |
| Static checks | yamllint, ansible-lint production, syntax on ansible-core 2.16.19 and 2.20.7, fake-data test: pass (`test-results.md` section 1) |
| Review fixes (pushed, `788c8f8`) | `postgresql_alter_system` added to `module_defaults` (not in the collection's `all` group); 8.2 libssh2 is EPEL only on EL 10 too |
| Branch `dynamic-version` (2026-12-11, not committed) | D16: one variable `postgresql_cis_version`, names built from it, version assert, prefix `postgresql_cis_`. Lint, syntax (2.16.19, 2.20.7) and render test pass (`evidence/static-checks.txt`). Not run on a host yet. The user reviews, then commits and pushes |
| Host test | idm1 RHEL 9 192.168.20.15: fresh run and full-compliance run (all site values) passed on 2026-12-10 with the old name; pgdsat report checked. el9 test container: fails without `-K` when 4.2 uses `wheel` (test procedure now sets a password and uses `-K`) |
| Git | `github.com/bunnywkwk/postgresql-cis`, branch `main`. The user pushes |

## Open decisions

1. **Discovery before install (`tasks/prelim.yml`)**: proposed, waiting for the user's yes. Today `install.yml` runs before `package_facts`, so with `postgresql18_cis_install: true` the PGDG repository is added even when PostgreSQL 18 is already installed. Proposal: `package_facts` first; install only when `postgresql18-server` is missing; name other PostgreSQL server packages found (AppStream `postgresql-server`, `postgresql17-server`, EDB `edb-as*`) in the stop message; gather packages again after an install.
2. **`docs/` as a plain folder or a link to the vault**: plain folder now; copied to the vault `documentation/postgresql-cis/` at wrap up.

## Next steps

0. Review branch `dynamic-version`, then run it on el9 and idm1. Playbook projects must change: `requirements.yml` role name `postgresql_cis` (version `dynamic-version`), `include_role: name: postgresql_cis`, and every `postgresql18_cis_` in `group_vars` to `postgresql_cis_`.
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
