# Our Wiki has moved to our newly published documentation page! Please [click here](https://ucmerced.github.io/hpc_docs/#/) to get redirected! 

**A Brief User Guide to the MERCED High Performance Cluster**

**Requesting an account**

Request an account via the UC Merced [IT website Research Computing website](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=643ea9ff1b67a0543a003112cd4bcba3&form_id=280d8bb04f72f6006137d0af0310c7b0). Accounts and Basic usage of the Merced Cluster is provided free of charge. 


**Introductory comments**

The purpose of this document is to provide a brief introduction to the
Multi-Environment Research Computer for Exploration and Discovery (MERCED)
high-performance computing cluster. The MERCED cluster runs with the
[CentOS](https://www.centos.org/) operating system, a standard flavor of
Linux, and employs the [Slurm](https://slurm.schedmd.com/) job scheduler and
queueing system to manage job runs. General use details for CentOS, Linux, and
Slurm are widely available on the world-wide-web. With this in mind, the goal
of this brief guide is to provide new MERCED users with a simple set of steps
to get started and to describe system-specific details necessary for running
calculations.  

**Mandatory acknowledgement**

All MERCED users must agree to acknowledge the MERCED Cluster and the
supporting NSF grant (ACI-1429783) in talks, posters, manuscripts, and other
forms of dissemination relying on results obtained from time on MERCED. An
example acknowledgement section is: 

```
This research [Part of this research] was conducted using [MERCED cluster (NSF- MRI, #1429783) / Pinnacles 
(NSF MRI, # 2019144) / Science DMZ (NSF- CC* #1659210)] at the Cyberinfrastructure and Research Technologies 
(CIRT) at University of California, Merced.
```

From time to time the Committee on Research Computing (CoRC) may request a
report of publications and presentations authored by MERCED users that have
included results of calculations on MERCED. This information may be used by
CoRC in advertising and report documents, future proposals, and/or other
materials related to research computing at UC Merced. Failure to respond to
CoRC report requests and/or failure to acknowledge MERCED usage in research
dissemination  may result in suspension or termination of one or more user
accounts associated with the non-compliant PI’s group.  

**Getting a MERCED account**

The daily maintenance of the MERCED cluster is presently shared by HPC
Director Sarvani Chadalapaka and chemistry professor Hrant Hratchian.
Accounts and usage of the Merced Cluster is provided
free of charge. 

The standard convention is for new users to be assigned a MERCED usernames
matching their UCM IDs. Furthermore, all user accounts must be associated with
a UCM faculty member or other Principal Investigator (PI). Each PI account has
at least one user group and one queue project associate with is, which may be
used by all group members. PI’s must notify the system administration staff
when students, postdoctorals, and other group members depart the University and
should no longer have access to MERCED. All data stored in a user accounts will
be accessible at all times by the associated PI.  

**Accessing MERCED**

The standard method for connecting to MERCED is by Secure Shell <code>ssh</code> commands.
Once you've requested an account you will be provided with your password.
You will have to change your password on first login. 

You can request for your account to have access to Jupyter and the JupyterHub instance for access via a web-browser.

**open a terminal application.**

On Mac and Linux you can use the built-in terminal application; on Windows you can use [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) or [Moba XTERM](https://mobaxterm.mobatek.net/) to open a terminal.

```bash
ssh <username>@merced.ucmerced.edu  
```

Using ssh to connect to MERCED places a user on the login, or head, node. **Do
not run  computationally intensive processes on the head node**. File
preparation/editing, compiling, simple analyses, and other low computational
cost activities are appropriate on the head node, but, again, other types of
work should be submitted to the cluster via the available queue system.  Users
may also connect to MERCED using an x-terminal to spawn graphics based programs
such as gnuplot, gimp, etc. For more information using x-terminals for such
uses, contact the MERCED system administration team.

**Getting around. **

In the following we will assume you have some familiarity with linux; if you do not feel free to book a consultation with the IT team; but a lot of resources are available on the internet. 

After login in on the merced cluster you can run the following command to see the available content:

```
$ ls
help data scratch
```

Those are 3 folders that you will start with. 
 - Store in `data` all that is research grade data that need to be backed-up and safe. 
 - Put in `scratch` everything that is temporary; all files older than 5 weeks are removed from `scratch`. Use if for jobs checkpoints or similar.
 - help is the content of [this GitHub repository](https://github.com/ucmerced/merced-cluster) which is regularly synchronized with the cluster. It contains examples jobs and tests scripts. 

**Run your first job.**

Unlike with your computer you cannot just run a program on a supercomputer. It is a shared resources, so you need to wait in line when running a process for more than a few minutes. 

Let's see how to run our first job. in the `help` folder you will find `projectile.exe` and `sample.sub`. The former one is a compiled binary that compute the trajectory of a projectile, the later is a set of instruction that tell the super computer how to run `projectile.exe`; copy both to your home folder denoted `~`:

```
$ cp ~/help/projectile.exe ~/
$ cp ~/help/sample.sub ~/
```

Let's edit `sample.sub`:

```diff
 #SBATCH --nodes=1
 #SBATCH --ntasks=1
 #SBATCH --cpus-per-task=1
 #SBATCH --mem-per-cpu=1G
 #
 #SBATCH --partition fast.q 
 #SBATCH --time=0-00:15:00     # 0days 15 minutes
 #
 #SBATCH --output=myjob_%j.stdout
 #
 #SBATCH --job-name=test
 #SBATCH --export=ALL

 # This submission file will run a simple set of commands. All stdout will be
 # captured in mmyjob_XXXX.stdout (as specified in the Slurm command above).
 # This job file uses a shared-memory parallel environment and requests 1 cores
 # on a single node.This script loads PGI compiler module named "pgi"

 whoami
+date
 module load pgi
+./projectile.exe
+sleep 600
```

We've highlighted the lines you need to modify. If you are unfamiliar with the terminal you can use `$ nano sample.sub` to edit this file. At the bottom of the screen are the shortcut to same, and quit `^W` (Ctrl+W, then enter) to save, and `^X` (Ctrl-X) to quit.

Let's quickly describe the files; the first 4 lines tell the super computer how many machine you are requested; how many tasks you expect to run, how many CPU per task, and how much memory per task. 
So far we will not go beyond 1 machine (or node). Most of these are indicative of what you _expect_ to use. We will make sure you have _at least_ that available to run your program. If you use more we'll be unhappy; if you use way more you may get kicked out of the cluster. If you do not set --mem-per-cpu, be sure to use the --mem=? option to set how much memory you expect your job will use in total. Leaving both of these options may lead to your job not being scheduled to run.

For parallelized MPI jobs, #SBATCH --constraint=ib should be used for the job to be scheduled on nodes with low-latency infiniband connection. This allows easier communication between nodes.




**Monitoring MERCED cluster**
You can see the MERCED cluster status at http://merced.ucmerced.edu.
**Modules**

Many software and library packages require specific user environment settings
for successful execution or use. The Modules Environment package provides a
straightforward mechanism for users to dynamically load and manage such
environment settings on MERCED. For example, to load the environmental
variables and other settings necessary for using the Intel compiler one
executes the command  module load intel  A complete guide to the use of Modules
can be found by using the command  man module  at the command line on MERCED.
Here, we outline the five basic uses of Modules we expect users will find most
useful.  Most commonly, users will make use of options avail, load, list,
unload, and swap. A table describing each of these Modules options is given
below. Examples using Modules are given in a number of submission scripts shown
below in the section on Running Jobs & Queue Details.

<table>

<tbody>

<tr>

<td> 

**Command** 

</td>

<td>

**Description**

</td>

</tr>

<tr>

<td > <code>module avail</code></td>

<td >This command lists all available modules.</td>

</tr>

<tr>

<td ><code>module load &lt;mod_name&gt;</code> </td>

<td >This command loads the environment corresponding to <code> &lt;mod_name&gt;</code>.

</td>

</tr>

<tr>

<td ><code>module list</code></td>

<td >This command provides a list of all modules currently loaded into the 
user environment.

</td>

</tr>

<tr>

<td ><code>module unload &lt;mod_name&gt;</code></td>

<td >This command unloads  the environment corresponding to 
<code>&lt;mod_name&gt;</code>.

</td>

</tr>

<tr>

<td ><code>module swap &lt;mod_1&gt; &lt;mod_2&gt;</code></td>

<td >This command unloads the environment corresponding to <code>&lt;mod_1&gt;</code> and loads that 
corresponding to <code>&lt;mod_2&gt;</code>.

</td>

</tr>

</tbody>

</table>

**Software and libraries**

MERCED offers a number of software packages and libraries for all users. A
complete catalog of software and libraries available on MERCED is being
developed and will be made available in the near future. The command  `module
avail` can be used to see a full list of available Modules Environments
packages, which provides a near complete list of shared packages. Additionally,
users may build code locally in one’s account so long as such codes and usage
are consistent with applicable Federal law, State law, and University policies.
Note that code and data placed on MERCED by a user can be shared with all
members of the relevant PI user group by setting the desired read, write, and or
executable permissions. For example, if a user in UC Merced Prof. Suzanne
Sindi’s group has built an executable program named our_program that others in
the group wish to use, the command  `ls -l`  can be used to check on the user
group assignment and permissions. If the program is not assigned to the
ucm_ssindi user group and/or the user group does not have executable
permission, the owner can use the following commands from within the directory
housing our_program  `chgrp ucm_ssindi our_program chmod g+x our_program`  

**Running jobs & queue details**

Production calculations must be run using MERCED’s queueing and scheduling
system. As stated earlier, computationally intensive calculations should never
be run on the head node. MERCED makes use of Slurm. Detailed information
regarding Slurm is available from a number of online resources. This section
provides a brief description of the Slurm system, an overview of the specific
queueing environment employed on MERCED, and a set of example submission
scripts.  The table below provides a brief overview of available queues and
standard maximum resource limitations.1 The available queues are designed to
balance use and accessibility to the cluster for all users. Three of the queues
– std.q, fast.q, and long.q – are distinguished from one another by the
required wall time of the submitted job. The fourth available queue is the
gpu.q queue. Requesting this queue is necessary for calculations that require a
node with GPUs. If a submitted job does not complete before reaching the
maximum wall time limit, the queue system will terminate the calculation. In an
effort to provide a balanced access to compute cycles on MERCED, the course queue
resource limitations and user-level queue resource limitations become
increasingly restrictive. Therefore, users are advised to use the most limiting
queue that satisfies their computational needs. In other words, users should not
default their work to long.q. It is essential for the best use of MERCED that users
develop an awareness of their resource needs.

<table>

<tbody>

<tr>

<td >

**Queue**

</td>

<td >

**Max Wall Time**

</td>

<td >

**Max Cores**

</td>

<td >

**Description**

</td>

</tr>

<tr>

<td >std.q</td>

<td >24 hrs.</td>

<td >800</td>

<td >This queue is a general use queue.</td>

</tr>

<tr>

<td >fast.q</td>

<td >4 hrs.</td>

<td >300</td>

<td >This queue is a queue for fast jobs.</td>

</tr>

<tr>

<td >long.q</td>

<td >14 days</td>

<td >200</td>

<td >This queue is a queue for long-running jobs.</td>

</tr>

<tr>

<td >gpu.q</td>

<td >14 days</td>

<td >unlimited</td>

<td >This queue is used to request nodes with available

GPU cards. Some care is required to ensure resource requirements are properly communicated with the scheduler when queueing jobs in the GPU queue. To use this queue, users must first request access from MERCED system administrators via email sent to [helpdesk@ucmerced.edu.](mailto:helpdesk@ucmerced.edu)

</td>

</tr>

</tbody>

</table>

The command sbatch, which is shown below, is used to submit jobs to the queue. Additional commands to work with and monitor the queue/scheduler include those shown in the table below.

<table>

<tbody>

<tr>

<td >

**Command**

</td>

<td >

**Description**

</td>

</tr>

<tr>

<td ><code>squeue</code></td>

<td > 

reports the state of jobs or job steps.

</td>

</tr>

<tr>

<td ><code>sinfo</code></td>

<td >reports the state of partitions and nodes managed by Slurm</td>

</tr>

<tr>

<td ><code>scancel</code></td>

<td >used to cancel a pending or running job or job step. It can also be used to send an arbitrary signal to all processes associated with a running job or job step.</td>

</tr>

<tr>

<td ><code>strigger</code></td>

<td >used to set, get or view event triggers.</td>

</tr>

</tbody>

</table>

_1The listed queue resource limitations are based on planned limitations. Queue resource limitations may vary for specific users and user groups according to node buy-in, project needs, current resource use, and/or administrative needs. Contact the system administration team for clarification or to request a variance from standard limitations._  
_Typical use of the queue system begins by writing a submission script that will be handed to the queue and scheduling system. The submission script is comprised of two sections: (1) a list of SGE options and resource requirements to guide the scheduler’s assignment of the job to one or more production nodes; and (2) a standard shell script that carries out the user desired calculation. To submit a submission script call my_job.sub to the queue, one uses the following command:_  
**sbatch my_job.sub**

```bash
#!/bin/bash  
#SBATCH --mail-user=UCMercedNetID@ucmerced.edu  
#SBATCH --mail-type=ALL  
#SBATCH --nodes=1  
#SBATCH --ntasks=20
#SBATCH --partition std.q  
#SBATCH --mem=96G  
#SBATCH --time=0-00:15:00 # 15 minutes  
#SBATCH --output=test1.qlog  
#SBATCH --job-name=test1  
#SBATCH --export=ALL

# This submission file will run a simple set of commands. All stdout will
# be captured in test1.qlog (as specified in the Slurm command --output above).
# This job file uses a shared-memory parallel environment and requests 20
# cores (--ntasks option) on a single node(--nodes option). This job will also run a global #script called
# run. For more info on this script, cat /usr/local/bin/merced_node_print.
#  

whoami

pwd

uptime
hostname
datetime
```

**About MERCED**

A team of 17 UC Merced faculty prepared and submitted a Major Research
Instrumentation (MRI) grant to the National Science Foundation (NSF) in early
2014\. The NSF awarded this proposal in August 2014 (NSF Award ACI-1429783).
Funding from the NSF-MRI grant and associated institutional cost sharing yields
a total initial spending budget of $615,842\. This MRI proposal requested
support for acquisition of a high performance computing (HPC) system to support
scientific computing research and training activities at UC Merced and in
support of regional interactions with faculty and students at nearby
institutions, including the University of the Pacific, California State
University Fresno, and California State University Stanislaus.  Individual
research programs involving computing at UCM are especially diverse, ranging
from quantum chemistry to the history of medieval China and from
calculation-intensive femtosecond modeling of nanoscale friction to
data-intensive statistical analysis of high-volume genomic data. As one might
expect, the most advantageous computing environment for one these groups is
often different than that for another. Recognizing this reality, and supporting
experimentation with as-yet under-utilized hardware configurations for various
applications, this funded NSF-MRI proposal supported the acquisition of the
MERCED cluster.  In further support of the involved scientific research
pillars, a key role of the MERCED cluster will be to bridge the gap between the
modest sized resources that can reasonably be maintained by an individual
faculty-led research group and extensive national supercomputer sites such as
the XSEDE system (see www.xsede.org). More specifically, we anticipate MERCED
offering a number of scientific and training opportunities. These include: (1)
the ability to rapidly reconfigure software and hardware as needed for specific
projects; (2) the option to run very long-time calculations that cannot be
easily adapted to standard queues offered at most supercomputer environments;
(3) the ability to generate and analyze very large data sets locally, avoiding
long communication delays; and (4) the capacity to train students on a full set
of computational skills needed to be competitive for jobs as independent
researchers. We also note that demonstrated software integrity, stability, and
scalability are often a required component of allocation requests at major
supercomputer sites. The MERCED cluster will provide the
necessary resources to carry out such validation studies locally at UC Merced.
Finally, the MERCED cluster will provide outstanding support for training and
education. As mentioned above, HPC related research plays an important role in
the work carried out in the groups at UC Merced. In addition to our Ph.D. and
postdoctoral training programs, UC Merced has an active record of undergraduate
education and research. Many of the senior personnel of this proposal are also
involved with REU and undergraduate research mentoring programs that focus on
scientific computing. The MERCED cluster will provide an excellent resource for
those programs. We also expect the MERCED cluster to be used by students taking
courses related to scientific computing.
