### Replication & Recovery
* Reduce the number of WAL flush in standby
* Merge recovery.conf into postgresql.conf

### Performance
* Compression of FPW
* Alleviate ACCESS EXCLUSIVE lock related to NOTIFY

### Monitoring
* pg_stat_walwriter

### Client
* Support --slot option in pg_basebackup
* Incremental backup in pg_basebackup

### Miscellaneous
* pg_export_snapshot and parallel pg_dump on standby
* Allow pg_resetxlog to reset backup start/end location in pg_control

### Bug fix
* Walsender should check a write location when standby always returns an invalid flush location
* Make pg_basebackup skip unnecessary files