Users can run their [Matlab](https://www.mathworks.com/products/matlab.html) code on MERCED. MERCED provides Matlab versions 2016b and 2018b to users.

## Matlab on MERCED
After logging into MERCED, users can check and load Matlab versions currently available on MERCED by running the following code. For more information on modules, check [modules on MERCED](https://github.com/ucmerced/merced-cluster/wiki/Getting-Started#modules).

```sh
# check what matlab modules are available for use
module avail

# run one of the following to load matlab module into your session
module load matlab/<version>    # replace <version> with the one you want to use
```

## Running Matlab interactively
**Note: Do not run computationally intensive Matlab session on HEAD node.**

Please request a compute node for doing computationally heavy interactive work on MERCED. For requesting compute node, check [queues on MERCED](https://github.com/ucmerced/merced-cluster/wiki/Getting-Started#running-jobs--queue-details).

Users can start an interactive command line session of Matlab using -
```sh
matlab -nodisplay -nosplash
```

To exit an interactive Matlab session, enter `quit` or its equivalent `exit`, which will take users back to bash command prompt. (Check [terminate Matlab session](https://www.mathworks.com/help/matlab/ref/quit.html))


## Running Matlab as jobs
Users can also run their Matlab script as a job on MERCED. Here is the SLURM submission file template for running various Matlab commands as jobs.

```sh
#! /bin/bash

##SBATCH --nodes=1
#SBATCH --ntasks=24    # users could ask a max of 20 / 24 / 48 cores per node depending on MERCED hardware configuration
#SBATCH -p fast.q 
#SBATCH --mem-per-cpu=96G
##SBATCH --time=0-00:15:00     # 15 minutes
#SBATCH --output=regular.stdout
#SBATCH --job-name=test
#SBATCH --export=ALL

# This submission file will run a simple set of commands. All stdout will
# be captured in matlab_example.qlog (as specified in the SGE command -o above).
# This job file uses a shared-memory parallel environment and requests 8
# cores on a single node. This job will also run a global script called
# merced_node_print that will let the user log the node where a job is
# run. For more info on this script, cat /usr/local/bin/merced_node_print.

# whoami
# pwd
# uptime
# merced_node_print -d

module load matlab/matlab_2016b   # OR module load matlab/matlab_2018b
# example 1
matlab -nodisplay -nodesktop -nosplash -r "ver; exit;"

# example 2
matlab -nodisplay -nodesktop -nosplash -r "license('test', 'optimization_toolbox'); exit;"

# example 3
matlab -nodisplay -nodesktop -nosplash -logfile /path/to/test_matlab.log < test_matlab.m

#For running parallel MATLAB (Please make sure that your software supports parallelization before using Parallel Matlab)
matlab -nosplash -nodisplay -dmlworker -logfile /path/to/test_matlab.log < test_matlab.m
```

Users can supply `-h` parameter to `matlab` to review all input parameters to `matlab` command i.e. `matlab -h`.