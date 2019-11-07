# Maintenance

Merced cluster was under maintenance from Nov 4th to November 11th; The research IT team wasa trying to solve a number of issues; mostly: 
 - Recurrent "Node Failures" seen by jobs. 
 - The memory on the head node was generating errors and slowing down many processes
 - many software updates were needed on the Head and Compute Node and did require many complete restart of the cluster. 

During the week the Research IT Team has done the following

- Replace RAM on the head node
- Update CentOS to version 7.7 on the head node and all the compute nodes with the latest version of all the available packages. 
- Update the firmware of all the Infiniband switches, and all the network card.

This was necessary for further help from our vendor to diagnose the Slurm Node Failure issues and will be necessary with the move the new research facility once we have taken possession of the new space and attach the new more recent merced nodes. 

We've also enable enforcing quotas on the main `/home` path on a per-group basis. We will migrate to per-user but this will require further maintenance. We've also run some maintenance on the aging hard drive and tune the network configuration. 





