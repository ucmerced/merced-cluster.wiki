Merced Cluster incidents
# Our Wiki has moved to our newly published documentation page! Please [click here](https://ucmerced.github.io/hpc_docs/#/) to get redirected! 

**June 26.**

Timeline June 26:
 - 6:09 AM: Boaz Ilan send a mail to Sarvani and Matthias
 - 6:43 AM: Vicente Ramirez open an incident that MERCED cluster is inaccessible.
 - 8:37 AM PST the research IT slack team was informed on a message by Sarvani that the merced cluster was unavailable for remote login.
 - 8:56 AM PST; MERCED head node is rebooted; and becomes partially available
 - 9:00 AM+ progressively restart services and investigate reasons.
 - 11 Am send mail to users with jobs running at the time of the outage to check their jobs

Pending jobs were not affected; Running jobs might have been affected by the
head node reboot, mostly due to potential unavailability the NFS file system. 
Anything that tried to write 


From  MERCED log investigations we can conclude that the head node abruptly
shut down after critical errors at 3:59 am. Due to the rate of errors, further
logs are dropped after 3:59 AM. In the 4 hours preceding the crash the head
node registered more than 10 000 memory error reads but recovered from most of
them; all errors apparently originated from SLOT 0.

A number of factors seem to have impaired fast recovery of the cluster:

  1) the head node required manual password entry for reboot.

  2) the Slurm database deamon and slurm control deamon required manual restart. Those affect all the jobs.
      - There is a munge service which failed to automatically restart.
      - ntpdate service failed as well, this is less critical but need to be investigated.

  3) the Matlab license server had to be restarted manually; Matlab 2018 seem
     to be up on the head node; but fails on compute nodes; matlab 2016 does not
     appear to work yet. This might be due to a change of hostname form `merced` to `merced.ucmerced.edu`

  4) JuyterHub did not restart automatically; And process to restart it need to be documented.
      - Automatic restart of Jupyter would have failed as the hostname of MERCED changed from 'merced' to 'merced.ucmerced.edu'

Plan for faster recovery after next outage:

  1) configure the head node to automatically reboot without user intervention in case of failure.
  2) Create services from slurmd and slurmctld that should autostart on reboot.
  3) fix Munge service.
  4) automatize Matlab re-activation after reboot.

Plan schedule Memory analyse of Head  Node – this requires several hours of downtime;
Remove (and order new?) memory from the failing slots of MERCED HEAD node.

