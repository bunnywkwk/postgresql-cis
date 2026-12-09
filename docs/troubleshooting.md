# postgresql18_cis: troubleshooting

Errors hit while building or testing the role. `T-Pn` numbers.

## T-P1. ansible-lint `partial-become` on 3.1.4 (2026-12-09, build)

```text
WARNING  Listing 1 violation(s) that are fatal
  1 partial-become profile:basic tags:unpredictability
Failed: 1 failure(s), 0 warning(s) in 1 files processed of 1 encountered. Profile 'production' was required, but 'min' profile passed.
```

- **Cause:** the task "Create the directory" had `become_user: root` without `become: true` on the task. The file is imported with `become_user: postgres`, and the linter wants both keys on the task.
- **Fix:** `become: true` next to `become_user: root` (`tasks/section_3/cis_3.1.x.yml`).
- **Prevent:** a task that changes `become_user` always sets `become: true` too.

## T-P2. Preload list order changed between ansible-core versions (2026-12-09, fake-data test)

```text
2.16: "preload_after": "$libdir/passwordcheck, pgaudit, set_user"
2.20: "preload_after": "set_user, pgaudit, $libdir/passwordcheck"
```

- **Cause:** the `union` filter returns a set; its order is not fixed.
- **Effect if not fixed:** `shared_preload_libraries` could be written in another order on each run: `changed` and a restart every run.
- **Fix:** `(postgresql18_cis_preload + ['<lib>']) | unique` in 3.2, 4.8 and 5.6 (keeps the order). See D4.

## Known limits (not errors of the role)

| Seen | Cause | What to do |
|---|---|---|
| `--check` on a host where PostgreSQL 18 is not installed or not started fails at the discovery query | the server does not exist yet in check mode | run without `--check` first |
| 3.2 "Set pgaudit.log" skipped in `--check` | `ALTER SYSTEM` cannot run in a transaction (D5) | none |
| 8.2 fails: `nothing provides libssh2` (RHEL 8/9) | `pgbackrest` needs EPEL | enable EPEL or `postgresql18_cis_rule_8_2: false` |
