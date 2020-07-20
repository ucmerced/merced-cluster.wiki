Users on MERCED have three places to store files: `home`, `scratch`, and `data`.

The `scratch` and `data` directories are mirrored in your home directory via
symbolic links. Individual users have **20 GB** quota on user `home` spaces with a
total storage quota of **200 GB** for each research group.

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

# Data Storage and Preservation Practices

**Recommendations from UC Merced Library Research Data Curation.**

## Storage

Active data management is a key component of research data management and should be addressed in your data management plan. Active data are the data that you are currently working with for your research project(s), whether you are collecting them, analyzing them, or anything else. There are some key best practices for research data storage.

1. Keep multiple backups of all your data and project documentation
2. Local computers should only serve as temporary storage for your files
3. Cloud storage, such as Box, can be a useful tool for longer term storage

## Preservation

[Dryad](https://datadryad.org/stash) is the default general-purpose repository for UC researchers who want to deposit data for long-term preservation. Dryad will assign a unique DOI to each dataset and link it to its associated publication (by DOI), to the researcher (by ORCID), and to the researcher's institution (by ROR).

[Merritt](https://merritt.cdlib.org/) is a repository service that allows UC researchers to create a "dark" archive of data and other digital content for long-term preservation. Any data deposited in Merritt is replicated at different storage locations and monitored for preservation purposes. You can choose to restrict access to data stored in Merritt or to share your data via a direct link.

The San Diego Supercomputer Center (SDSC) offers [cloud storage](https://www.sdsc.edu/services/ci/cloud.html) for researchers at affordable, competitively-priced UC rates. SDSC cloud storage monthly rate is `$32.16 / TB`, as of July 2020.