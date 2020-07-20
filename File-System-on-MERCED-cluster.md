Users on MERCED have three places to store files: `home`, `scratch`, and `data`.

The `scratch` and `data` directories are mirrored in your home directory via
symbolic links. Individual users have 20GB quota on user `home` spaces with a
total storage quota of 200 GB for each research group.

It is best to keep larger files in `data` and `scratch` (e.g. the actual
directories in which you run jobs and create outputs), and source code,
executables, and other things you want backed up in `home`. If you would care if
it got deleted, make another backup on your local storage.

Do not write files directly to `/tmp` on the head node (e.g. in data analysis
after a run), as this may fill up disk space on the head node and cause trouble
for everyone. Instead, use your own scratch directory for temporary files. Some
codes may use `/tmp` by default and need to have the appropriate scratch
directory configured.

# Scratch Purging Policy

Note: The `scratch` folder is purged periodically when the overall system storage reaches
85% of capacity or higher. Usually two weeks notification will go out by
list-serve and the MOTD will detail upcoming scratch data deletions (purges).

Starting August 1st 2019, every week any content in `scratch` older than five
weeks will be removed from user's `scratch` data, and subsequently deleted.
Depending of overall cluster usage, a grace period where files can be recovered
will be available but is not guarantied.
