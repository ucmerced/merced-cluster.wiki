Everyone should have access to the module that contains [conda](http://hpcwiki.ucmerced.edu/knowledgebase/installing-conda-locally/), which is a package/virtual environment manager that can install a binary version of R along with commonly used packages.

# How to create a virtual environment and install R into it?


```
module load anaconda3
conda create -n my-R -c r r-essentials   #creates a virtual environment named my-R and installs R with some common packages
source activate my-R                     #activates the previously created virtual environment with R installed
R                                        #Start interactive R shell
install.packages(“readr”)                #This is the command to use within the interactive R shell to install new packages
```

**Every time you submit a job that needs R you will need to put this at the top of the job script:**

```
module load anaconda3
source activate my-R
```

The binary version of R in anaconda is just an already compiled version for
linux. It should be identical to the version you would compile from source.

Here is an example job script with line numbers

```
1 #!/bin/bash -l
2 #SBATCH --partion std.q
3 #SBATCH --nodes=1
5 #SBATCH --ntasks=1
4 #SBATCH --cpu-per-tasks=1
6 #SBATCH --time=10:00
6 module load anaconda3
7 source activate my-R
8 Rscript Some_R_script.R
```

**Line 1:**   Indicates which shell is used to execute the job script. You will
likely never need to change this line

**Line 2:**   This option indicates which job queue to submit your job to. There
are currently three queues available that vary by how many cores you can request
and how long the job will run.

**Line 3,4,5** Indicates that we want 1 machine, are going to run only a single
task on that machine, and



**Line 8:**   This sets what kind of parallel environment you want and how many cores you need. We currently have two parallel environments, smp and mpi. Since you are using R it is likely you will want smp, which stands for shared memory process. This indicates it will be running on one node. The number that follows is the number of cores you want. Each node has 20 cores and the number you need depends on if your R script can take advantage of multiple cores.



**Line 9:**   This lines causes emails to be sent when the job begins and when it finishes.

**Line 10:** This loads the anaconda module which is required to activate your R virtual environment

**Line 11:** Activates a virtual environment call my-R. I gave instructions on how to create this environment in the previous email

**Line 12:** This line is actually running the R script.

Assuming that you name the above script my.R.job.sub you would submit it to the queue by running qsub my.R.job.sub. You can check the status of your job using qstat.


