# Backlog

Github has a good facility for reporting issues but it doesn't work as well for feature requests, some of which might take time to implement or never get implemented at all. The result is a long list of issues which makes the pgBackRest project look as if it does not handle problems in a timely fashion, when in fact the vast majority of the issues are not bugs.

Feature requests submitted on Github will be moved here (unless they can be satisfied immediately) and the feature issue will be closed, but a link will be preserved so comments can be added. This is not ideal but seems like the best compromise at this time.

Bug reports will stay open on Github until they are addressed and will not appear on this page.

## Features

### Automatically pick a backup for time PITR

Reference: https://github.com/pgbackrest/pgbackrest/issues/81

If time PITR is being done it should be possible to automatically pick the best backup to use.

### Require a full backup if a timeline switch is detected

A timeline switch is a likely indication that a cluster has failed over.  Require a full backup in this case for safety.

### Sync option for restore command

The sync option is intended to speed the creation of new replicas, and especially to make upgrades faster.  Sync will checksum the files in the master database and then use only the files it needs from the master database while potentially pulling the rest from the backup.  Checksums would also be done on the destination but possibly allow timestamps to be used instead to really speed restore.

### Error if database list or tablespace list changes during the backup

Save the lists right before pg_start_backup and check after pg_stop_backup.  This is to prevent possible race conditions - but an audit of the create/drop code should be done to be sure this is a problem for create database.

### If `pg_stop_backup()` times out still enter archive wait loop

On systems with high WAL volume `pg_stop_backup()` may not return within `db-timeout` even though archiving really is happening.

### Allow $PGDATA to be a symlink

Reference: https://github.com/pgbackrest/pgbackrest/issues/246

pgBackRest errors when $PGDATA is a symlink.  The workaround is to set `db-path` to the directory referenced by the symlink (and `data_directory` in postgresql.conf) but it would be nice if it were supported directly since some systems (CentOS/RHEL) depend on symlinks.

### Warn when a restored backup will not be able to play forward past consistency

If WAL has been expired or is missing then issue a warning.

### Check [repo]/temp and [repo]/backup are on same device

The move from one location to the other should be atomic so make sure they are not stored on different devices.

### Allow `temp-path` to be configured

Currently this is always located in the repo but it should be able to be moved anywhere as long as it remains on the same device.

### Exclude files from backup that would be deleted on restart anyway

`pg_xlog` is already excluded but use the `pg_basebackup` code as a guide to find more exclusions.  Include `pg_dynshmem` in case that has not been committed when this feature is written.

### Search out queue for WAL when not in repo and archive-async enabled

WAL may not have made it to the repo but could still be used for recovery.

### More information using --output=text for info command

Reference: https://github.com/pgbackrest/pgbackrest/issues/139

The text (default) info output should include everything (or nearly everything) that is in the JSON output nicely formatted for human consumption.

### Delete backup_label as soon as possible

Reference: https://github.com/pgbackrest/pgbackrest/issues/182

If PostgreSQL crashes during a backup it may not be able to recover if the backup label is present. Copy and delete right after start_backup(). Stop backup will want to delete it so it might be necessary to copy it back or at least touch a file that PostgreSQL can delete. Check after the backup is complete to make sure it's really gone.

### Abandon threads and go to processes

Reference: https://github.com/pgbackrest/pgbackrest/issues/48

Even with the thread refactor they are not reliable on all platforms. Processes would be more compatible across platforms and basic testing has shown there are no significant performance tradeoffs.

### Time-based retention

Reference: https://github.com/pgbackrest/pgbackrest/issues/54

Create a setting that allows a time period to be set for retention. Right now only a certain number of backups can be set. If `retention-full=2` and two backups are done back to back, then the time period of protection will be very short.

The new option retention-period will be expressed in hours, days, weeks, months, years and will work with current retention like this: The time period will be honored but middle backups will be pruned to match retention-full. For example, if `retention-period=2` weeks `full-rentention=2` and a third full backup was taken, the first one would be pruned if it were older than two weeks, else the middle one will be pruned. This gives two weeks of backup coverage but keeps the number of backups down.

As part of this feature, WAL should be expired as part of retention-period if nothing else is set. This will support installations that are using backrest only for archiving.

### Only use fully-qualified paths remotely when used locally

Reference: https://github.com/pgbackrest/pgbackrest/issues/151

If pgBackRest is run without being fully-qualified locally it should also be done when running remotely. They might be in different paths but still on the search path. The remote-cmd option can still be used to set it explicitly.

### Implement --link-only option

This option would allow the user to restore the link but none of the data at the destination. This would be useful for linked configuration files which are good to backup but not appropriate to restore in every situation, e.g. a standby that has its own custom config. Another example would be a link to the log directory from within $PGDATA.

### Stanza add/update/remove

Reference: https://github.com/pgbackrest/pgbackrest/issues/105

Formalize this process and allow upgrades to new database versions:
* Make sure that restore and expiration still work - perhaps new unit tests.
* Add db-id param to restore and archive-get to specify a database.

This should also make it easy to throw a stanza does not exist error.

### Add running state to info

Reference: https://github.com/pgbackrest/pgbackrest/issues/104

Add running (true/false) to info based on the lock file.

### Improve restore permissions

Reference: https://github.com/pgbackrest/pgbackrest/issues/63

Two improvements:
* Make sure recovery.conf has same ownership/mode as base path
* Make sure base path has original ownership/permissions.

### Pull options from remote when required

Reference: https://github.com/pgbackrest/pgbackrest/issues/164

Certain parameters like db-path and repo-path must be configured on both sides when the backup server is remote. It would be better if these parameters were pulled from the remote side so they aren't repeated.

### Config file validation

Reference: https://github.com/pgbackrest/pgbackrest/issues/134

It's possible to have bogus settings in the configuration file since it is only checked for certain values:
Detect options that are placed in the wrong sections.
Detect options that do not exist.

### Add repo-owner option

Suggested by [Michael Renner](https://github.com/terrorobe)

Reference: https://github.com/pgbackrest/pgbackrest/issues/73

Allow (or perhaps require) a repo-owner to allow pgBackRest to check permissions on the repository.

### Async archiving with pg_receivexlog

Reference: https://github.com/pgbackrest/pgbackrest/issues/124

Make async archiving work when pg_receivexlog is writing directly to the out spool directory on the backup server. Setting this up with a replication slot will make it more reliable.

pgBackRest will not directly call pg_receivexlog but it can work in concert for more reliable logging.

### Support two archivers on same repository

Reference: https://github.com/pgbackrest/pgbackrest/issues/125

The `archive_mode=always` setting in 9.5 allows both the master and the standby to log to the same archive for redundancy. Currently pgBackRest will error if this mode is set because it is not supported.

### Async archive-get with prefetch

Reference: https://github.com/pgbackrest/pgbackrest/issues/16

Getting one archive file at a time can be tedious if the cluster is very far behind. An async get with some sort of prefetch would speed the process a lot.

Should be able to specify how may archive logs to prefetch.

### Multi-processing for archive-get and archive-push

Reference: https://github.com/pgbackrest/pgbackrest/issues/17

Multi-processing would improved performance for these operations, especially archive-push. However, even very large systems have been working well with asynchronous archiving so this is not a big priority.

### Add checksum-delta option

Reference: https://github.com/pgbackrest/pgbackrest/issues/28

Checksums are calculated during the backup process, but the delta is still done during diff/incr backups. Add a new option checksum_delta (default n) that does the delta using checksums. Of course, if the timestamp or size has changed the checksum does not need to be calculated.

### Set --log-level-console=info for interactive sessions

Suggested by [Michael Renner](https://github.com/terrorobe)

Reference: https://github.com/pgbackrest/pgbackrest/issues/72

This would prevent surprises for new users who expect to see more output and think the process has locked up if it is not logging.

### Return hard error for holes in the the archive log

Reference: https://github.com/pgbackrest/pgbackrest/issues/27

If an archive log is missing in the middle of an archive stream pgBackRest will return a soft error (1), even though there is probably no chance of that archive log showing up.

If an archive log is missing then check to see if the next one is present - if so return a hard error. This is tricky because there is a question of how long to wait. With parallel async push it's very possible that the WALs could arrive out of order.

Here's a possible solution: pgBackRest on the database server knows the oldest WAL segment that is currently on the db server and not pushed. If this is reported to the backup server, then it can determine if a hole in the archive stream may be filled, or if it is a permanent condition.

### Add configurable sleep to archiver process to reduce ssh connections

Reference: https://github.com/pgbackrest/pgbackrest/issues/18

The async archiver exits as soon as there are no files left to transfer. A configurable sleep would be good because it would reduce the number of SSH connections made to the remote.

### Preserve WAL timestamps

Reference: https://github.com/pgbackrest/pgbackrest/issues/55

Preserve exact WAL timestamps to make measurement of WAL rates more accurate in monitoring. Timestamp should be taken from the file before copying so delay in archiving can also be measured.

### Pin/lock a backup

Reference: https://github.com/pgbackrest/pgbackrest/issues/100

Allow user to indicate that a backup is locked and should be preserved until unlocked. This could be handy for the last backup of a previous PG version or just to save data that is known to be important for any reason.

### Write stanza name into archive.info and check it

Reference: https://github.com/pgbackrest/pgbackrest/issues/59

This would allow pgBackRest to detect when paths inside the repo have been renamed.

### Allow pgbackrest.d directory to hold config snippets

Suggested by [Michael Renner](https://github.com/terrorobe)

Reference: https://github.com/pgbackrest/pgbackrest/issues/75

This would allow easier configuration for CM software.

### Throttling

Reference: https://github.com/pgbackrest/pgbackrest/issues/46

Add a throttling feature to limit the amount of disk i/o and or network bandwidth being used by the backup.

Make this a per thread limitation to start. That simplifies the problem quite a bit and most users who are throttling will probably be single threaded.

### Hook scripts

Reference: https://github.com/pgbackrest/pgbackrest/issues/49

Allow user-defined hook scripts to be run before and after backups.

### Notify user earlier during backup if WAL is not being archived

Reference: https://github.com/pgbackrest/pgbackrest/issues/152

It is possible to notify users earlier if archiving is not working during a backup. Check in the main backup loop to see if archiving is proceeding - if not then fail after a configurable amount of time.

### Allow sudo user to be specified when calling remote via ssh

Reference: https://github.com/pgbackrest/pgbackrest/issues/175

Add new options db-sudo-user and backup-sudo-user to allow the backrest command to be run through sudo for security. This is especially important on the db side.

### Allow db user to be different than OS user for backup

Reference: https://github.com/pgbackrest/pgbackrest/issues/171

Although the file system backup needs to run as PostgreSQL, it can be advantageous to have the start/stop backup run as a less privileged database user with the REPLICATION role. This will need to be tested to see if it works.

Ideally the file system backup could be run as a user in the PostgreSQL group rather than PostgreSQL itself but PostgreSQL does not grant group permissions so sadly it is not possible to backup as a user other than the database owner at the file-system level. This limitation will need to be addressed in core PostgreSQL.

### Allow path options to be relative

Reference: https://github.com/pgbackrest/pgbackrest/issues/140

There are some use cases where would be valuable to use relative paths. However to avoid confusion it might be best to implement it like so:
* relative paths would need to being with ./
* --config would always be allowed to be relative
* In the config file a new option 'relative-path' would enable relative paths for all other path options.

This would avoid strange effects for users who do not need this feature.

### Verify PostgreSQL data file checksums during backup

Reference: https://github.com/pgbackrest/pgbackrest/issues/101

PostgreSQL >= 9.3 has the option to enable checksums on data files. pgBackRest should be able to test these checksums and report if it finds any issues. This could also be a stand-alone function.

For extra credit, test the checksums in WAL.

### Database logging

Reference: https://github.com/pgbackrest/pgbackrest/issues/116

Add the ability to log into a database - especially a centralized database. Include all backup metadata plus the logs.

This would make for easy querying and monitoring.

### Encryption

Reference: https://github.com/pgbackrest/pgbackrest/issues/66

Backup encryption is a good thing and might be required before users would be comfortable pushing to services such as S3.

### Alternative storage methods (S3)

Reference: https://github.com/pgbackrest/pgbackrest/issues/67

Consider alternative storage methods like S3. Ideally there would be an option to store a certain number of backups (at least the last one) locally for fast restores, while using S3 for long-term storage.

## Optimization & Refactoring

### Update backup option constants and ordering

The constant names don't match the string values, also fix alpha ordering wherever they are used.

### Get Perl Critic to pass on stern

Reference: https://github.com/pgbackrest/pgbackrest/issues/174

This may require some exceptions in the code, but they should be done on a case by case basis rather than excluding the entire policy.

### Pass process id to remote in protocol layer instead of on command line

Reference: https://github.com/pgbackrest/pgbackrest/issues/176

This makes the remote command line static so it works better in secured environments that use ForceCommand or sudo (or both).

### Verify command line passed to the remote

Reference: https://github.com/pgbackrest/pgbackrest/issues/177

Some ssh options like ForceCommand can modify the command line passed to the remote. Also pass the command line in the protocol layer to ensure no destructive changes were made.

### Don't keep incr/diff files when the checksum matches

Reference: https://github.com/pgbackrest/pgbackrest/issues/99

If a file is recopied in incr/diff because of timestamp changes, there may still be cases where the file was actually not modified. Since we are doing checksums anyway, it's possible to check it against the previous file and create a reference when the checksums match.

### Move File object creation to Config.pm

Reference: https://github.com/pgbackrest/pgbackrest/issues/146

File objects are created in a bunch of places but it's all basically the same code. Move this to a common function that looks like protocolGet().

## Regression Tests

### Expect logs for threaded and full tests

Generate the expect logs at least for command lines, conf files, and manifests where appropriate.  Need to know when tests or test parameters change.

### Run backupCompare() after online backups

Currently this is only run for synthetic backups.

### Test to ensure recovery=none with backup_label replay before last checkpoint

Reference: https://github.com/pgbackrest/pgbackrest/issues/168

This is to make sure those types of restores are consistent.

### Locking tests

Reference: https://github.com/pgbackrest/pgbackrest/issues/126

Low-level regression tests to be sure locking works as expected locally and remotely. This should include tests on NFS since this is a popular scenario.

### Separate debug params onto separate lines

Reference: https://github.com/pgbackrest/pgbackrest/issues/145

Low-level regression tests to be sure locking works as expected locally and remotely. This should include tests on NFS since this is a popular scenario.

### Allow test points to have different times

Reference: https://github.com/pgbackrest/pgbackrest/issues/160

Currently is is possible to have multiple test points but they must all have the same delay time. Make it so each test point can have its own delay.

A perfect test case would be adding keep alive testing to restore. The RESTORE_START test should have delay 1 while the KEEP_ALIVE test should have delay 0.

## Documentation

### System diagram

Reference: https://github.com/pgbackrest/pgbackrest/issues/218

Diagram showing data flow in pgBackRest with different configurations.

### Automatically write option allowed range into docs

Reference: https://github.com/pgbackrest/pgbackrest/issues/52

The debug params all end up on a single line so if one value changes it's tough to tell which one changed. Separate them out onto separate lines to aid debugging (even though this will add a lot of lines to the file.)

### Automatically document options that can be passed multiple times

Some options can be passed multiple times on the command line (or the config file) and this should be written into the reference guide automatically rather than being manually written per option.

### Document ForceCommand & sudo method for security

Reference: https://github.com/pgbackrest/pgbackrest/issues/178

Backrest can be secured by using the backrest use on the database server and configuring sudo and ssh.

    bf_backrest ALL = (postgres) NOPASSWD:/srv/pgbackrest/backrest-release-0.90/bin/pg_backrest

    no-agent-forwarding,no-X11-forwarding,no-port-forwarding,command="sudo -u postgres /srv/pgbackrest/backrest-release-0.90/bin/pg_backrest ${SSH_ORIGINAL_COMMAND#* }" ssh-rsa

This method should be included in the documentation.

### Comparison of pgBackRest to other backup methods

Suggested by [Michael Renner](https://github.com/terrorobe)

Reference: https://github.com/pgbackrest/pgbackrest/issues/69

Discuss how pgBackRest is different from other PostgreSQL backup solutions using this consul comparison as a model.
