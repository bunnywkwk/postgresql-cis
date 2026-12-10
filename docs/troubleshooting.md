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

## T-P3. 1.4 initdb fails on a CIS-hardened RHEL 10 host (2026-12-09, web-server, first run)

```text
TASK [postgresql18_cis : 1.4 | PATCH | Ensure Data Cluster Initialized Successfully | Create the cluster with data checksums]
fatal: [web_server]: FAILED! => {"changed": true, "cmd": ["/usr/pgsql-18/bin/postgresql-18-setup", "initdb"], "delta": "0:00:00.097430", "msg": "non-zero return code", "rc": 1, "stderr": "", "stdout": "Initializing database ... "}

$ sudo cat /var/lib/pgsql/18/initdb.log
This account is currently not available.
```

- **Cause:** `postgresql-18-setup` runs initdb through `su -l postgres`. On web-server the `postgres` account has the shell `/sbin/nologin` (OS hardening: system accounts get no login shell), so `su` stops at once and initdb never runs.
- **Fix:** none in the role: CIS 1.4 uses `postgresql-18-setup`, which needs a login shell for `postgres`. The site gives it one on the host: `sudo usermod -s /bin/bash postgres`. An `initdb`-as-postgres task was tried and reverted (user decision 2026-12-09: keep the CIS method; the host is made compliant before the role runs). The data directory stays empty after the failure, so a rerun needs no cleanup.
- **Prevent:** before the first run, check `getent passwd postgres` shows `/bin/bash`. An OS hardening role can set `/sbin/nologin` again on its next run.

## T-P4. 6.7 fips-mode-setup refuses: LUKS uses Argon2 (2026-12-09, web-server)

```text
TASK [postgresql18_cis : 6.7 | PATCH | Ensure FIPS 140-2 OpenSSL Cryptography Is Used | Switch the OS to FIPS mode]
fatal: [web_server]: FAILED! => {"changed": true, "cmd": ["fips-mode-setup", "--enable"], "rc": 76, "stderr": "The following encrypted devices use Argon2 PBKDF: /dev/sda3(luks-6d65da26-a07d-4ae1-94b9-8e97140af8ce)\nAborting fips-mode-setup because of that.\nPlease refer to the cryptsetup-luksConvertKey(8) manpage."}
```

- **Cause:** the disk is LUKS2-encrypted with the Argon2 key derivation, which FIPS mode does not allow. `fips-mode-setup` stops before changing anything, because after the reboot the disk could not be unlocked.
- **Fix:** a site decision, not in the role. Either `postgresql18_cis_rule_6_7: false` (exception: no FIPS on this host), or convert each LUKS key slot to PBKDF2 by hand (`cryptsetup luksConvertKey --pbkdf pbkdf2 /dev/sda3`, asks for the passphrase), then rerun and plan the reboot. Converting the disk key is not automated: a mistake locks the disk.
- **Prevent:** before a first run with 6.7 on, check `lsblk -f` for `crypto_LUKS` and `cryptsetup luksDump <dev> | grep PBKDF`.

## Known limits (not errors of the role)

| Seen | Cause | What to do |
|---|---|---|
| `--check` on a host where PostgreSQL 18 is not installed or not started fails at the discovery query | the server does not exist yet in check mode | run without `--check` first |
| 3.2 "Set pgaudit.log" skipped in `--check` | `ALTER SYSTEM` cannot run in a transaction (D5) | none |
| 8.2 fails: `nothing provides libssh2` (RHEL 8/9) | `pgbackrest` needs EPEL | enable EPEL or `postgresql18_cis_rule_8_2: false` |
