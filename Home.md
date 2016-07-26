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

## Documentation

### System diagram

Diagram showing data flow in pgBackRest with different configurations.

Issue reference: https://github.com/pgbackrest/pgbackrest/issues/218