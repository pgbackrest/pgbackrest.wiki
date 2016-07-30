# Backlog

## Features

### Check [repo]/temp and [repo]/backup are on same device

The move from one location to the other should be atomic so make sure they are not stored on different devices.

### Add crontab example to expiration documentation

Something like:
```
# m h  dom mon dow   command
30 06  *   *   0     pgbackrest --type=full --stanza=db backup
30 06  *   *   1-6   pgbackrest --type=diff --stanza=db backup
```

### Exclude files from backup that would be deleted on restart anyway

`pg_xlog` is already excluded but use the `pg_basebackup` code as a guide to find more exclusions.  Include `pg_dynshmem` in case that has not been committed when this feature is written.

## Documentation

### System diagram

Diagram showing data flow in pgBackRest with different configurations.

Issue reference: https://github.com/pgbackrest/pgbackrest/issues/218

## Regression Tests

### Expect logs for threaded and full tests

Generate the expect logs at least for command lines, conf files, and manifests where appropriate.  Need to know when tests or test parameters change.

### Run backupCompare() after online backups

Currently this is only run for synthetic backups.