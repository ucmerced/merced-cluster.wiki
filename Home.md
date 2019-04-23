# Welcome to the Merced-Cluster wiki!

Feel free to edit these pages, all previous version are kept forever so if
anything goes wrong we can alway fix pages relatively easily. You can also
[request help](https://it.ucmerced.edu/services?field_service_service_catalog_tid=5)
with the research IT team. 


## MoRC – May 2019. 

The Merced Cluster will Physically Move Over to the Research Container (aka MORC) during the month of May. This will lead to a Lower Obtainable Resource for Computing (LORC). That is to say the Merced Cluster will have less core, and slower disk than usual for about 3 weeks (duration of the move). The timeline is approximatively the following; 

   - May 7th: wind down of the `long.q`
   - May 17th: wind down of the `full.q`
   - May 20th: wind down of the `std.q` and `fast.q`
   - May 21st: Merced cluster Down for the day (hopefully less than a few hours). 
   - May 22cd-June7th : long.q will have a high priority to catch up with jobs pending over the past few weeks.

Tips on Research Computing (TORC): 
   - During the wind-down period, **set a time limit for your job**, is slurm know that your jojb takes less than X time and *will finish before May 21st* you job will not be held pending. e.g: `#SBATCH --time=2-05:12:00` (2 days 5 hours, 12 minutes, can be submitted until late on may 20th and might still find time to run).

# Helping with the move: 

We'd love to have your muscle and brain to help with the move. It's a good experience to see an actual cluster, get into our new data center and have the new Merced cluster imprint on you. Let us know you are interested and keep an Eye on the message of the day when logging to the Merced cluster. 






## First time using the Merced cluster ? 

First you need to [request an account](https://it.ucmerced.edu/content/merced-cluster-new-user-account), then we recommend for you to continue with [[Getting started]] then [[Introduction to slurm]]
