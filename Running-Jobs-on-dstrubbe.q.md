# Running Jobs on dstrubbe.q

## Using dstrubbe.q

dstrubbe.q is the partition used by the [Strubbe Ab Initio Laboratories (SAIL)](http://sail.ucmerced.edu/) group. This partition is open to members of the group and its use is usage is managed by [David Strubbe](https://naturalsciences.ucmerced.edu/people/david-strubbe). To run a job in dstrubbe.q, use the [sbatch option](https://slurm.schedmd.com/sbatch.html#SECTION_OPTIONS) `#SBATCH -p dstrubbe.q` or `#SBATCH --partition=dstrubbe.q` in the header section of the job script (as shown below). 

To find the properties of the partition, type the [slurm command](https://slurm.schedmd.com/scontrol.html#SECTION_DESCRIPTION) `scontrol show partition dstrubbe.q` in the command line. Many properties will be displayed, the most useful of which is probably the list of nodes that are on the partition (currently, Nodes=mrcd[79-86,89-92,114] is shown). These nodes were acquired at different times and use a slightly different configuration of cores and memory. For single-core jobs, this is not an issue. For many-core jobs, especially parallel jobs such as those using [Quantum ESPRESSO](https://www.quantum-espresso.org/) or [BerkeleyGW](https://berkeleygw.org/), this is a problem that requires special attention when setting up the job queue. To check the current status of the jobs being ran on dstrubbe.q nodes, use the [slurm command squeue](https://slurm.schedmd.com/squeue.html#SECTION_DESCRIPTION): `squeue -p dstrubbe.q`. This command is useful to see how many jobs are ahead of yours if you were to submit it. To check the status of the nodes use the [slurm command sinfo](https://slurm.schedmd.com/sinfo.html#SECTION_DESCRIPTION): `sinfo -p dstrubbe.q`. This will show the current status of the nodes. Common states for the nodes are mix (the node is being partially utilized), alloc (the node is currently allocated to a job), down (the node is under maintenance and is unavailable), and idle (the node is not used and is ready for a job).

### dstrubbe.q Nodes
There are three types of nodes used by dstrubbe.q, the main difference is the number of cores in each node. mrcd[79-86] use 24 cores, mrcd[89-92] use 32 cores, and mrcd114 uses 40 cores. Using the correct nodes for your parallel job is important in maintaining efficiency and in preventing unexpected behavior. For example, if you run a 24-core job on a 32-core node and use `#SBATCH --exclusive`, then the extra 8 cores will be unused or your code may simply fail.

To circumvent this issue, it is useful to specify which node is being used when using multiple core jobs on dstrubbe.q. To specify the nodelist, use the [nodelist option](https://slurm.schedmd.com/sbatch.html#SECTION_OPTIONS) (#SBATCH --nodelist=mrcd[..]). The number of cores used is stored in the variable `${SLURM_NTASKS}`. You can use this in the `mpirun` command to use all of the requested cores in one command (See example job script).

You can run a job without specifying `--nodelist` and it will use whatever cores are available.

### Other Specific SBATCH Options
There are a few options and variables that may be helpful to use when running massively parallel codes like Quantum ESPRESSO. 

- The `--constraint=ib` option is important for parallel jobs, but more important on the fast.q. It assures that only nodes that are connected using the fastest connection available and thus spend less time "talking."
- `--exclusive` is used to prevent other jobs from running on the node your job is running on. In multi-core jobs, other jobs on the node (if configured improperly) may use resources from your job and may severely slow its performance. This may be removed for single-core jobs. 
- `--mem` sets the maximum amount of [RAM](https://en.wikipedia.org/wiki/Random-access_memory) your job will use. Setting it to 0 means it will use up the entire nodes' memory, which is desired if the node will only be occupied by your job (i.e. using `--exclusive`). If you are using only part of a node, use a number which estimates the amount of memory your job will use (e.g. `--mem=10G` for 10 gigabytes).

## Example job script
Below is an example job script that uses the 32-core nodes mrcd[89-90]. It uses the above specifications and completes a few tasks. It first reports the names of the nodes used, then loads the Quantum ESPRESSO v6.6 module, 
and finally runs `pw.x` with 64 cores.

```
#!/usr/bin/env bash

#SBATCH --job-name=QE_EXAMPLE
#SBATCH --partition=dstrubbe.q
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=32
#SBATCH --nodelist=mrcd[89-90]
#SBATCH --time=1:00:00
#SBATCH --constraint=ib
#SBATCH --exclusive
#SBATCH --mem=0

echo -n "Nodes used: "
echo ${SLURM_NODELIST}

module load quantum-espresso/6.6

nCores=${SLURM_NTASKS}
mpirun -n $nCores pw.x < moS2.scf.in &> moS2.scf.out
```
## Diagnosing Common Problems
### When submitting a job:
```
sbatch: error: Batch job submission failed: Requested node configuration is not available
```
This means that the nodes requested do not fit the parameters requested of sbatch. For example, you may have requested more tasks-per-node than cores that are available on the node.
```
sbatch: error: Memory specification can not be satisfied
sbatch: error: Batch job submission failed: Requested node configuration is not available
```
This episode further specifies that too much memory was requested of the node. Use `scontrol show node mrcd[..]` to find the amount of memory under the variable `mem= .. M` in Mb.
### On the job queue:
```
(ReqNodeNotAvail)
```
This job status appears when the job has requested nodes that are unavailable because they are either down, under maintenance, or not responding. If this status appears, confirm the status of the node using `sinfo -p dstrubbe.q`
```
(Resources)
```
This status means that the job is simply waiting for other jobs to finish and nodes to clear up. You can use `sinfo -p dstrubbe.q` to confirm that the nodes requested are currently under use.
### As a failed run (in the slurm output file):
```
slurmstepd: error: Detected 4 oom-kill event(s) in step 2400734.batch cgroup. Some of your processes may have been killed by the cgroup out-of-memory handler.
```
The "out-of-memory" error message means that the job required more memory than was allotted. This might happen if `mem` in `sbatch` was set to a small value (remember it requires units of M for Mb or G for Gb, or else raw bytes are assumed!). If your job is using an entire node, set the value to `mem=0`. If this is still not enough memory, you may need to use more nodes.
```
slurmstepd: error: *** JOB 2400735 ON mrcd114 CANCELLED AT 2021-12-08T20:11:46 DUE TO TIME LIMIT ***
```
The "time-limit" error message is simple to understand, but underlying causes may be difficult to diagnose. The first thing to check are any output files that were generated by ESPRESSO or the code being used. Was reasonable progress made given the time limit achieved? If so, the simplest solution may be that a wall time was set too short in the job script. If not, there may be some incorrect input into the code. Otherwise the problem may be with the node configuration: is `--exclusive` active? Were enough nodes supplied for your job? Too MANY nodes? Was the entire node used or just part of it (the entire node is preferable for parallel jobs)?