# postgresql18_cis: rule coverage

All 72 rules of the CIS PostgreSQL 18 Benchmark v1.0.1 (all Level 1). One task (block) per rule; switch `postgresql18_cis_rule_<id>`. A = Automated, M = Manual. AUDIT = the rule reports by default; PATCH = it changes the host when needed. Why each rule is built this way: `design-decisions.md` D8.

| ID | Title | A/M | Mode | Role does | Site variable (default) | File |
|---|---|---|---|---|---|---|
| 1.1 | Ensure packages are obtained from authorized repositories | M | AUDIT | Reports each `postgresql18*` package and its repository; flags non-PGDG | - | `section_1/cis_1.x.yml` |
| 1.2 | Install only required packages | M | AUDIT | Reports PostgreSQL packages; removes the listed ones | `postgresql18_cis_remove_packages: []` | `section_1/cis_1.x.yml` |
| 1.3 | Ensure systemd Service Files Are Enabled | A | PATCH | `systemctl enable postgresql-18` | - | `section_1/cis_1.x.yml` |
| 1.4 | Ensure Data Cluster Initialized Successfully | A | PATCH | `postgresql-18-setup initdb` with `-k` when no cluster; `check-db-dir`; reports data checksums | `postgresql18_cis_data_dir` | `section_1/cis_1.x.yml` |
| 1.5 | Ensure the Latest Security Patches are Applied | M | AUDIT | Reports version and `dnf list --upgrades`; no update (change window) | - | `section_1/cis_1.x.yml` |
| 1.6 | Verify That 'PGPASSWORD' is Not Set in Users' Profiles | A | AUDIT | Finds PGPASSWORD in bash login files and `/etc/environment`; reports | - | `section_1/cis_1.x.yml` |
| 1.7 | Verify That the 'PGPASSWORD' Environment Variable is Not in Use | A | AUDIT | Finds PGPASSWORD in `/proc/*/environ`; reports PIDs | - | `section_1/cis_1.x.yml` |
| 2.1 | Ensure the file permissions mask is correct | M | AUDIT | Reports the postgres login umask; writes `umask 077` to `~postgres/.pgsql_profile` | `postgresql18_cis_set_umask: true` | `section_2/cis_2.x.yml` |
| 2.2 | Ensure extension directory has appropriate ownership and permissions | A | PATCH | Extension dir `root:root 0755` | - | `section_2/cis_2.x.yml` |
| 2.3 | Disable PostgreSQL Command History | A | PATCH | History files become links to `/dev/null`; `PSQL_HISTORY=/dev/null` in `/etc/environment` | - | `section_2/cis_2.x.yml` |
| 2.4 | Ensure Passwords are Not Stored in the service file | M | AUDIT | Finds `password=` in pg_service.conf files; reports | - | `section_2/cis_2.x.yml` |
| 3.1.2 | Ensure the log destinations are set correctly | A | PATCH | `log_destination` | `postgresql18_cis_log_destination: csvlog` | `section_3/cis_3.1.x.yml` |
| 3.1.3 | Ensure the logging collector is enabled | A | PATCH | `logging_collector = on` (restart) | - | `section_3/cis_3.1.x.yml` |
| 3.1.4 | Ensure the log file destination directory is set correctly | A | PATCH | Creates the directory (SELinux default type) and sets `log_directory` | `postgresql18_cis_log_directory: ""` | `section_3/cis_3.1.x.yml` |
| 3.1.5 | Ensure the filename pattern for log files is set correctly | A | PATCH | `log_filename` | `postgresql18_cis_log_filename: postgresql-%a.log` | `section_3/cis_3.1.x.yml` |
| 3.1.6 | Ensure the log file permissions are set correctly | A | PATCH | `log_file_mode` | `postgresql18_cis_log_file_mode: "0600"` | `section_3/cis_3.1.x.yml` |
| 3.1.7 | Ensure 'log_truncate_on_rotation' is enabled | A | PATCH | `log_truncate_on_rotation = on` | - | `section_3/cis_3.1.x.yml` |
| 3.1.8 | Ensure the maximum log file lifetime is set correctly | A | PATCH | `log_rotation_age` | `postgresql18_cis_log_rotation_age: 1d` | `section_3/cis_3.1.x.yml` |
| 3.1.9 | Ensure the maximum log file size is set correctly | A | PATCH | `log_rotation_size` | `postgresql18_cis_log_rotation_size: 1GB` | `section_3/cis_3.1.x.yml` |
| 3.1.10 | Ensure the correct syslog facility is selected | M | AUDIT | Reports `syslog_facility`; sets it when given | `postgresql18_cis_syslog_facility: ""` | `section_3/cis_3.1.x.yml` |
| 3.1.11 | Ensure syslog messages are not suppressed | A | PATCH | `syslog_sequence_numbers = on` | - | `section_3/cis_3.1.x.yml` |
| 3.1.12 | Ensure syslog messages are not lost due to size | A | PATCH | `syslog_split_messages = on` | - | `section_3/cis_3.1.x.yml` |
| 3.1.13 | Ensure the program name for PostgreSQL syslog messages is correct | A | PATCH | `syslog_ident` | `postgresql18_cis_syslog_ident: postgres` | `section_3/cis_3.1.x.yml` |
| 3.1.14 | Ensure the correct messages are written to the server log | A | PATCH | `log_min_messages` | `postgresql18_cis_log_min_messages: warning` | `section_3/cis_3.1.x.yml` |
| 3.1.15 | Ensure the correct SQL statements generating errors are recorded | A | PATCH | `log_min_error_statement` | `postgresql18_cis_log_min_error_statement: error` | `section_3/cis_3.1.x.yml` |
| 3.1.16 | Ensure 'debug_print_parse' is disabled | A | PATCH | `debug_print_parse = off` | - | `section_3/cis_3.1.x.yml` |
| 3.1.17 | Ensure 'debug_print_rewritten' is disabled | A | PATCH | `debug_print_rewritten = off` | - | `section_3/cis_3.1.x.yml` |
| 3.1.18 | Ensure 'debug_print_plan' is disabled | A | PATCH | `debug_print_plan = off` | - | `section_3/cis_3.1.x.yml` |
| 3.1.19 | Ensure 'debug_pretty_print' is enabled | A | PATCH | `debug_pretty_print = on` | - | `section_3/cis_3.1.x.yml` |
| 3.1.20 | Ensure 'log_connections' is enabled | A | PATCH | `log_connections = all` (PG18 list form) | - | `section_3/cis_3.1.x.yml` |
| 3.1.21 | Ensure 'log_disconnections' is enabled | A | PATCH | `log_disconnections = on` | - | `section_3/cis_3.1.x.yml` |
| 3.1.22 | Ensure 'log_error_verbosity' is set correctly | A | PATCH | `log_error_verbosity = verbose` | - | `section_3/cis_3.1.x.yml` |
| 3.1.23 | Ensure 'log_hostname' is set correctly | A | PATCH | `log_hostname = off` | - | `section_3/cis_3.1.x.yml` |
| 3.1.24 | Ensure 'log_line_prefix' is set correctly | A | PATCH | `log_line_prefix` | `postgresql18_cis_log_line_prefix` | `section_3/cis_3.1.x.yml` |
| 3.1.25 | Ensure 'log_statement' is set correctly | A | PATCH | `log_statement` | `postgresql18_cis_log_statement: ddl` | `section_3/cis_3.1.x.yml` |
| 3.1.26 | Ensure 'log_timezone' is set correctly | A | PATCH | `log_timezone` | `postgresql18_cis_log_timezone: UTC` | `section_3/cis_3.1.x.yml` |
| 3.2 | Ensure the PostgreSQL Audit Extension (pgAudit) is enabled | A | PATCH | Installs `pgaudit_18`, adds `pgaudit` to preload (restart), sets `pgaudit.log` | `postgresql18_cis_pgaudit_log: ddl,write` | `section_3/cis_3.2.yml` |
| 4.1 | Ensure Interactive Login is Disabled | M | AUDIT | Reports the postgres shadow entry; locks the OS password | `postgresql18_cis_lock_postgres_password: true` | `section_4/cis_4.x.yml` |
| 4.2 | Ensure sudo is configured correctly | M | AUDIT | Reports sudo rules for postgres; writes `/etc/sudoers.d/postgres` (visudo checked) | `postgresql18_cis_sudo_group: ""` | `section_4/cis_4.x.yml` |
| 4.3 | Ensure excessive administrative privileges are revoked | M | AUDIT | Reports roles with admin attributes; revokes them from listed roles (never postgres) | `postgresql18_cis_revoke_admin_roles: []` | `section_4/cis_4.x.yml` |
| 4.4 | Lock Out Accounts if Not Currently in Use | M | AUDIT | Reports login roles; sets listed roles NOLOGIN (never postgres) | `postgresql18_cis_lock_roles: []` | `section_4/cis_4.x.yml` |
| 4.5 | Ensure excessive function privileges are revoked | A | AUDIT | Reports SECURITY DEFINER / proconfig functions per database | - | `section_4/cis_4.x.yml` |
| 4.6 | Ensure excessive DML privileges are revoked | M | AUDIT | Reports INSERT/UPDATE/DELETE grants per database (not owners, not superusers) | - | `section_4/cis_4.x.yml` |
| 4.7 | Ensure Row Level Security (RLS) is configured correctly | M | AUDIT | Reports tables with RLS per database and BYPASSRLS roles | - | `section_4/cis_4.x.yml` |
| 4.8 | Ensure the set_user extension is installed | A | PATCH | Installs `set_user_18`, adds it to preload (restart), `CREATE EXTENSION set_user`; reports superuser login roles (direct or inherited). `postgres NOLOGIN` left to the site | - | `section_4/cis_4.x.yml` |
| 4.9 | Make use of predefined roles | M | AUDIT | Reports superusers and members of predefined roles (incl. `pg_maintain`) | - | `section_4/cis_4.x.yml` |
| 4.10 | Ensure all accounts that can log in have passwords | M | AUDIT | Reports login roles without a password | - | `section_4/cis_4.x.yml` |
| 5.1 | Do Not Specify Passwords in the Command Line | M | AUDIT | Finds passwords in running command lines; reports PIDs | - | `section_5/cis_5.x.yml` |
| 5.2 | Ensure PostgreSQL is Bound to an IP Address | M | AUDIT | Reports `listen_addresses`; sets it when given (restart) | `postgresql18_cis_listen_addresses: ""` | `section_5/cis_5.x.yml` |
| 5.3 | Ensure login via "local" UNIX Domain Socket is configured correctly | M | AUDIT | Reports `local` lines of pg_hba; flags trust/password/md5 | - | `section_5/cis_5.x.yml` |
| 5.4 | Ensure login via "host" TCP/IP Socket is configured correctly | M | AUDIT | Reports `host*` lines of pg_hba; flags trust/password/md5 | - | `section_5/cis_5.x.yml` |
| 5.5 | Ensure per-account connection limits are used | A | PATCH | Reports roles with limit -1; sets listed limits (existing roles only) | `postgresql18_cis_connection_limits: {}` | `section_5/cis_5.x.yml` |
| 5.6 | Ensure Password Complexity is configured | M | AUDIT | Reports preload; installs contrib and adds `$libdir/passwordcheck` (restart) | `postgresql18_cis_load_passwordcheck: true` | `section_5/cis_5.x.yml` |
| 6.1 | Understanding attack vectors and runtime parameters | M | AUDIT | Reports errors in configuration files (removed or invalid settings) | - | `section_6/cis_6.x.yml` |
| 6.2 | Ensure 'backend' runtime parameters are configured correctly | A | AUDIT | Reports changed backend settings | - | `section_6/cis_6.x.yml` |
| 6.3 | Ensure 'Postmaster' Runtime Parameters are Configured | M | AUDIT | Reports changed postmaster settings | - | `section_6/cis_6.x.yml` |
| 6.4 | Ensure 'SIGHUP' Runtime Parameters are Configured | M | AUDIT | Reports changed SIGHUP settings | - | `section_6/cis_6.x.yml` |
| 6.5 | Ensure 'Superuser' Runtime Parameters are Configured | M | AUDIT | Reports changed superuser settings | - | `section_6/cis_6.x.yml` |
| 6.6 | Ensure 'User' Runtime Parameters are Configured | M | AUDIT | Reports changed user settings and `ALTER ROLE/DATABASE ... SET` values | - | `section_6/cis_6.x.yml` |
| 6.7 | Ensure FIPS 140-2 OpenSSL Cryptography Is Used | A | PATCH | RHEL 8/9: `fips-mode-setup --enable` (reboot by the site); RHEL 10: report | - | `section_6/cis_6.x.yml` |
| 6.8 | Ensure TLS is enabled and configured correctly | A | PATCH | Copies certificate and key to the data directory, `ssl = on` | `postgresql18_cis_ssl_cert_src`, `_key_src: ""` | `section_6/cis_6.x.yml` |
| 6.9 | Ensure the TLSv1.0 and TLSv1.1 Protocols are Disabled | A | PATCH | `ssl_min_protocol_version` | `postgresql18_cis_ssl_min_protocol_version: TLSv1.3` | `section_6/cis_6.x.yml` |
| 6.10 | Ensure Weak SSL/TLS Ciphers Are Disabled | A | PATCH | `ssl_tls13_ciphers` (3 CIS suites, colons); `ssl_ciphers` when given; reports connections with other ciphers | `postgresql18_cis_ssl_ciphers: ""` | `section_6/cis_6.x.yml` |
| 6.11 | Ensure the pgcrypto extension is installed and configured correctly | M | AUDIT | Reports pgcrypto availability; creates it in listed databases | `postgresql18_cis_pgcrypto_databases: []` | `section_6/cis_6.x.yml` |
| 7.1 | Ensure a replication-only user is created and used for streaming replication | M | AUDIT | Reports roles with REPLICATION | - | `section_7/cis_7.x.yml` |
| 7.2 | Ensure logging of replication commands is configured | M | AUDIT | Reports and sets `log_replication_commands = on` | `postgresql18_cis_log_replication_commands: true` | `section_7/cis_7.x.yml` |
| 7.3 | Ensure base backups are configured and functional | M | AUDIT | Reminder: confirm backups by hand | - | `section_7/cis_7.x.yml` |
| 7.4 | Ensure WAL archiving is configured and functional | A | PATCH | Reports archiving and `pg_stat_archiver`; sets `archive_command` + `archive_mode = on` when given (restart) | `postgresql18_cis_archive_command: ""` | `section_7/cis_7.x.yml` |
| 7.5 | Ensure streaming replication parameters are configured correctly | M | AUDIT | Reports whether this is a standby (`primary_conninfo`) | - | `section_7/cis_7.x.yml` |
| 8.1 | Ensure PostgreSQL subdirectory locations are outside the data cluster | M | AUDIT | Reports directories, data dir mode, temp settings; sets `temp_file_limit` when given | `postgresql18_cis_temp_file_limit: ""` | `section_8/cis_8.x.yml` |
| 8.2 | Ensure the backup and restore tool, 'pgBackRest', is installed and configured | A | PATCH | Installs `pgbackrest` (configuration is the site's) | - | `section_8/cis_8.x.yml` |
| 8.3 | Ensure miscellaneous configuration settings are correct | M | AUDIT | Reports library settings and modes of `$libdir` and socket directories | - | `section_8/cis_8.x.yml` |

Totals: 72 rules, 37 PATCH, 35 AUDIT (41 Automated, 31 Manual).
