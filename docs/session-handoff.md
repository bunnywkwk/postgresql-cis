# postgresql18_cis: session handoff

Where the role stands and how to resume on another workstation. State as of 2026-12-09.

## State

| Item | Status |
|---|---|
| Role | `postgresql18_cis` in `postgresql-cis/`: all 72 rules of CIS PostgreSQL 18 Benchmark v1.0.1 (37 PATCH, 35 AUDIT) |
| Target | Community PostgreSQL 18 from PGDG on RHEL 8, 9, 10 (user decision 2026-12-09, D1). EDB and AppStream not in scope |
| Static checks | yamllint, ansible-lint production, syntax on ansible-core 2.16.19 and 2.20.7, fake-data test: pass (`test-results.md` section 1) |
| VM test | Not run yet |
| Git | Not a repository yet. The user pushes it |

## Open decisions

1. **Discovery before install (`tasks/prelim.yml`)**: proposed, waiting for the user's yes. Today `install.yml` runs before `package_facts`, so with `postgresql18_cis_install: true` the PGDG repository is added even when PostgreSQL 18 is already installed. Proposal: `package_facts` first; install only when `postgresql18-server` is missing; name other PostgreSQL server packages found (AppStream `postgresql-server`, `postgresql17-server`, EDB `edb-as*`) in the stop message; gather packages again after an install.
2. **`docs/` as a plain folder or a link to the vault**: plain folder now; copied to the vault `documentation/postgresql-cis/` at wrap up.

## Next steps

1. Decide item 1 above, then make the change.
2. Run the VM test plan: `test-results.md` section 2 (install, rerun `changed=0`, `--check`, site values, TLS 6.10, RHEL 8 and 10).
3. Put the results and screenshots in `test-results.md` section 3 and `evidence-images/`.
4. Errors found in the test go in `troubleshooting.md` (`T-Pn`).

## Resume on a new workstation

```bash
git clone <repo-url> postgresql-cis && cd postgresql-cis
python3.12 -m venv ~/.ansible-2.16.1-env && ~/.ansible-2.16.1-env/bin/pip install 'ansible-core>=2.16.1,<2.17'   # one control node for RHEL 8, 9, 10
ansible-galaxy collection install -r requirements.yml -p ./collections
yamllint . && ansible-lint                                                                                       # lint tools (uv tools on the old workstation)
```

- Benchmark PDF: `CIS_PostgreSQL_18_Benchmark_v1.0.1.pdf` was in `~/Downloads` (never commit it; `.gitignore` blocks `*.pdf`).
- 16 to 18 drift workbook: vault `documentation/cis-hardening/postgresql-16-vs-18/`.

## Files to read first

| File | For |
|---|---|
| `README.md` | Use, variables, risky rules, deviations from the CIS text |
| `rule-coverage.md` | What every rule does |
| `design-decisions.md` | Why (D1 to D15) and the easier alternatives |
| `test-results.md` | Checks done and the VM test plan |
