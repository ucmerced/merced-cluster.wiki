## MERCED Cluster maintenance 03/02/2021 - 03/04/2021
Dear Campus Research Computing Community,

Your Cyberinfrastructure and Research Technologies (CIRT) team wants you to be ready for the upcoming maintenance on the MERCED cluster in **3 Weeks**.
Details follow –

**When?**
March 2, 2021 8 am – March 4, 2021 4 pm

**What is affected?**
Access to
-   MERCED cluster
-   Jupyterhub
-   ClusterStorage
-   skstorage, Tibet, QSB, Medusozoa, Conness

**What’s new this maintenance?** 
New quotas on MERCED cluster HOME space.

**What do researchers need to do to prepare for new quotas?**

See the flow chart “New Quotas”.

![](https://github.com/ucmerced/merced-cluster/blob/master/github_images/Mar2_Flowchart.jpeg)

There are several ways to transfer your files to the staging directory:
e.g. 
`cp -R /home/{username}/* /mnt/staging-home/{username}`

Additional information on CP Command [HERE](https://www.computerhope.com/unix/ucp.htm)

Additional information on MV Command [HERE](https://www.computerhope.com/unix/umv.htm)

Additional information on RSYNC command [HERE](https://www.computerhope.com/unix/rsync.htm)

**Jobs on MERCED cluster –**

1. Pending jobs at 9 am Mar 2nd will be on HOLD-Running jobs at 9 am Mar 2nd will be SUSPENDED
2. Reservation will be in-place on all nodes

**What do researchers need to do?**

1. Build in checkpoints for any work running during this period, especially for jobs on MERCED long.q
2. If you see message “Req node not available” for your job, it is because of the reservation. Reduce your wall-clock duration in submission script and re-submit.

**Where can researchers get the maintenance cycle updates?**
Stay tuned for updates/communications in your email and [wiki news page](https://github.com/ucmerced/merced-cluster/wiki/News).
Next maintenance communications before the maintenance cycle - **19th Feb, 24th Feb, and 1st March.**

**Future Maintenance Schedule:**
* Mar. 2-4, 2021 Merced
* Apr. 6-8, 2021 El Capitan
* May. 4-6, 2021 Burrata

Any questions re. MERCED cluster maintenance cycle should be addressed via ServiceNow ticket [here](https://it.ucmerced.edu/content/research-general-requestconsultation).

Thank You,
CIRT Team