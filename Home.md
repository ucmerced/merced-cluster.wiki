# Welcome to the MERCED-Cluster wiki!

Feel free to edit these pages, all previous version are kept forever so if
anything goes wrong we can always fix pages relatively easily. You can also
[request help](https://it.ucmerced.edu/services?field_service_service_catalog_tid=5)
with the Research IT team. 

## Getting Started

See how to request an account and get started [here](Getting-Started.md)

## Move over to Research Container – Summer 2019. 

 - [May 9th], Scheduled maintenance has been pushed by a week.
 - [May 22cd], Scheduled maintenance has been pushed to mid june waiting for critical material delivery. 

Job on Hold  with **ReqNodeNotAvail** and **UnavailableNodes** ? Set a time limit for your job (read below)!

The MERCED Cluster will Physically Move Over to the [Research Container](https://merced2020.ucmerced.edu/researchserver) (aka MORC) during the month of May. This will lead to a Lower Obtainable Resource for Computing (LORC)during the duration of the move. That is to say the MERCED Cluster will have less cores, and slower disk than usual for about 3 weeks (during the duration of the move). The timeline is approximately the following: 

(**Delivery of necessary equipement for the move have been delayed, timeline will likely be delayed**)

   - May 14th: start wind down of the `long.q`, and `gpu.q`
   - May 23th: Partial `fast.q` and `std.q` : wind-down (mrcd1-32). 
   - May 24th: start wind down of the `full.q`
   - May 24th: Shutdown mrcd1-32 and `gpu.q`, move the nodes ahead of time to the new Facility.
   - May 27th: wind down of the `std.q` and `fast.q`
   - May 28st: Merced cluster Down for the day (hopefully less than a few hours). Move networking and storage. 
   - May 29nd : fast, std and long partially back online. 
   - May 30rd-June14th : long.q will have a high priority to catch up with jobs pending over the past few weeks.

Tips on Research Computing (TORC): 
   - During the wind-down period, **set a time limit for your job**, 

If Slurm knows that your job takes less than X amount of time and *will finish before the HEAD node moves* your job will not be held pending. e.g: `#SBATCH --time=2-05:12:00` (2 days 5 hours, 12 minutes, can be submitted until late on may 20th and might still find time to run).

If Slurm **cannot prove** your job will finish before the nodes get moved – **your job will be put on hold**. Thus: Set at timelimit for your job.

# Helping with the move: 

We'd love to have your muscle and brain to help with the move. It's a good experience to see an actual cluster, get into our new data center and have the new MERCED cluster imprint on you. Let us know you are interested and keep an Eye on the message of the day when logging to the MERCED cluster. For questions/concerns please contact schadalapaka@ucmerced.edu (or) mbussonnier@ucmerced.edu 





## First time using the MERCED cluster ? 

First you need to [request an account](https://it.ucmerced.edu/content/merced-cluster-new-user-account), then we recommend for you to continue with [[Getting Started]] then [[Introduction to slurm]]. 
For further assistance, please see [Getting Help Section](https://github.com/ucmerced/merced-cluster/wiki/Getting-Help-With-Research-Computing)
