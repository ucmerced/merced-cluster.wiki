# Our Wiki has moved to our newly published documentation page! Please [click here](https://ucmerced.github.io/hpc_docs/#/) to get redirected! 

**QUOTA UPDATES AND CHANGES**
**/data (this is the new data path)** 
On your HOME space, if you run `ls -al | grep data` you should see 
```shell
`[schadalapaka@mrcdlogin ~]$ ls -al | grep data `
`lrwxrwxrwx 1 schadalapaka ucm_schadalapaka 18 Apr 10 2017 data -> /data/schadalapaka` 
```
**This data path is designed for non-primary research data. For example: genome datasets downloaded from NIH can reside here.**

**/scratch (this is the new scratch path) **
On your HOME space if you run `ls -al | grep scratch` you should see 
```shell
`[schadalapaka@mrcdlogin ~]$ ls -al | grep scratch `
`lrwxrwxrwx 1 schadalapaka ucm_schadalapaka 21 Apr 10 2017 scratch -> /scratch/schadalapaka` 
```

**THIS is where your intermediate test results with a life-span of 4 weeks can stay. Scratch path is deleted every 4 weeks, so please be sure to not leave any data that's of long-term importance to you.**

**/olddata (this is the old data path)**
**This path will remain in your HOME path till the end of September (September 30th) - This path should have all your files and folders from /data. You can compare data from this path in your /data path to verify if all the needed data is copied into the new /data path.**

**/qsb** If you have access to qsb storage, you should see this in your HOME path.


***

Do not write files directly to `/tmp` on the head node (e.g. in data analysis
after a run), as this may fill up disk space on the head node and cause trouble
for everyone. Instead, use your own scratch directory for temporary files. Some
codes may use `/tmp` by default and need to have the appropriate scratch
directory configured.

**Scratch Purging Policy**

Note: The `scratch` folder is purged periodically when the overall system storage reaches
85% of capacity or higher. Usually two weeks notification will go out by
list-serve and the MOTD will detail upcoming scratch data deletions (purges).

Starting August 1st 2019, every week any content in `scratch` older than five
weeks will be removed from user's `scratch` data, and subsequently deleted.
Depending of overall cluster usage, a grace period where files can be recovered
will be available but is not guarantied.

**Data Storage and Preservation Practices**

**Recommendations from UC Merced Library Research Data Curation.**

**Storage**

Active data management is a key component of research data management and should be addressed in your data management plan. Active data are the data that you are currently working with for your research project(s), whether you are collecting them, analyzing them, or anything else. There are some key best practices for research data storage.

1. Keep multiple backups of all your data and project documentation
2. Local computers should only serve as temporary storage for your files
3. Cloud storage, such as Box, can be a useful tool for longer term storage

**Preservation**

[Dryad](https://datadryad.org/stash) is the default general-purpose repository for UC researchers who want to deposit data for long-term preservation. Dryad will assign a unique DOI to each dataset and link it to its associated publication (by DOI), to the researcher (by ORCID), and to the researcher's institution (by ROR).

[Merritt](https://merritt.cdlib.org/) is a repository service that allows UC researchers to create a "dark" archive of data and other digital content for long-term preservation. Any data deposited in Merritt is replicated at different storage locations and monitored for preservation purposes. You can choose to restrict access to data stored in Merritt or to share your data via a direct link.

The San Diego Supercomputer Center (SDSC) offers [cloud storage](https://www.sdsc.edu/services/ci/cloud.html) for researchers at affordable, competitively-priced UC rates. SDSC cloud storage monthly rate is `$32.16 / TB`, as of July 2020.