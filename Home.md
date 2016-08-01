# Backlog

## Features

### Error if database list or tablespace list changes during the backup

Save the lists right before pg_start_backup and check after pg_stop_backup.  This is to prevent possible race conditions - but an audit of the create/drop code should be done to be sure this is a problem for create database.

### Check [repo]/temp and [repo]/backup are on same device

The move from one location to the other should be atomic so make sure they are not stored on different devices.

### Allow `temp-path` to be configured

Currently this is always located in the repo but it should be able to be moved anywhere as long as it remains on the same device.

### Add crontab example to expiration documentation

Something like:
```
# m h  dom mon dow   command
30 06  *   *   0     pgbackrest --type=full --stanza=db backup
30 06  *   *   1-6   pgbackrest --type=diff --stanza=db backup
```

### Exclude files from backup that would be deleted on restart anyway

`pg_xlog` is already excluded but use the `pg_basebackup` code as a guide to find more exclusions.  Include `pg_dynshmem` in case that has not been committed when this feature is written.

### More information using --output=text for info command

Issue Reference: http://www.pgbackrest.org/backlog.html#features

The text (default) info output should include everything (or nearly everything) that is in the JSON output nicely formatted for human consumption.

## Documentation

### System diagram

Diagram showing data flow in pgBackRest with different configurations.

Issue reference: https://github.com/pgbackrest/pgbackrest/issues/218

## Regression Tests

### Expect logs for threaded and full tests

Generate the expect logs at least for command lines, conf files, and manifests where appropriate.  Need to know when tests or test parameters change.

### Run backupCompare() after online backups

Currently this is only run for synthetic backups.