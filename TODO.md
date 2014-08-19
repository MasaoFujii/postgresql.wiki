### Replication & Recovery
* Reduce the number of WAL flush in standby
* Merge recovery.conf into postgresql.conf
* pg_xlog_replay_resume_until()
* Synchronous pg_receivexlog
* Allow multiple synchronous standbys
* Parallel recovery

### Performance
* Compression of FPW
* Alleviate ACCESS EXCLUSIVE lock related to NOTIFY
* Improve pg_prewarm with prefetch option by increasing the read size
* Improve performance of one TX with many updates

### Monitoring
* pg_stat_walwriter
* Expose the time to request lock in pg_locks

### Client
* Incremental backup in pg_basebackup
* Allow users to specify the schema to restore to in pg_dump or pg_restore
* \watch vs. \timing

### Miscellaneous
* [pg_export_snapshot and parallel pg_dump on standby](http://www.postgresql.org/message-id/CAHGQGwEtJCeHUB6KzaiJ6ndvx6EFsidTGnuLwJ1itwVH0EJTOA@mail.gmail.com)
* Allow pg_basebackup to back up large file
* VACUUM ALL ON SCHEMA
* reindexdb --concurrent, CREATE INDEX CONCURRENTLY + DROP INDEX CONCURRENTLY + ALTER INDEX RENAME
* Allow us to specify "million" and "billion" as the unit in GUC setting value
  * Or something like "1,000,000" should be allowed as the setting value

### Security
* log_disconnections should not be configurable at establish of connection
* replication commands also need to be logged when log_statement is set to all

### Oracle-compatible
* ON_ERROR_ROLLBACK on JDBC driver
* Something like JA16SJISTILDE

### Bug fix
* Walsender should check a write location when standby always returns an invalid flush location
* Make pg_basebackup skip unnecessary files