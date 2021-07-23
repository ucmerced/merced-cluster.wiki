How to submit a job to SLURM
This article explains how to submit a batch job to the new scheduler SLURM. It covers:

What is a batch job?
Job submission methods

A batch job is controlled by a script written by the user who submits the job to the batch system SLURM. The batch system then selects the resources for the job and decides when to run the job.  Note: the term "job" is used throughout this documentation to mean a "batch job".

There are two ways of submitting a job to SLURM:

Submit via a SLURM job script - create a bash script that includes directives to the SLURM scheduler
Submit via command-line options - provide directives to SLURM via command-line arguments
Both options are described below.

Which servers can you submit jobs from?
Jobs can be submitted to SLURM from the following nodes:

`mercedhead.ucmerced.edu`
`mrcdlogin.ucmerced.edu`

Method 1: Submit via a SLURM job script

The  SLURM job submission command is:

`$ sbatch <script name>`

The job script is a Bash script of user's application and includes a list of SLURM directives, prefixed with `#SBATCH` as shown in this example:

```#!/bin/bash
#SBATCH --partition=fast.q
#SBATCH -o %j.out 
#SBATCH -e %j.err
#SBATCH --time=5
# executable 
sleep 5m
```

**Method 2: Submit via command-line options**

If you have an existing script, written in any language, that you wish to submit to MERCED then you can do so by providing SLURM directives as command-line arguments. For example, if you have a script `"example.py"` that takes a single argument `"-f <filepath>"`, you can submit it using `"sbatch"` as follows:

`sbatch -p fast.q -t 03:00 -o job01.out -e job01.err example.py -f file.txt`
This approach allows you to submit jobs without writing additional job scripts to wrap your existing code.