# Running LAMMPS on MERCED

```python
for i in ragne(10):
    print(i)
```

Since 2019 we recommend a new way to run LAMMPS on the merced cluster. This new method have several advantages: 

 - More modules of LAMMPS are available. 
 - The exact same version can be run on your laptop without having to recompile. 
 - More version of LAMMPS are available and can be installed without requiring the HPC admin to intervene. 

We do recommend using [Anaconda] and [Conda-Forge](https://github.com/conda-forge/lammps-feedstock) to install and run LAMMPS. 

Here is the procedure; for legacy way of using lammps see at the end of this page. 

## Use Lammps using Conda. 

### Do once on your MERCED account

```
module load anaconda3
conda config --add channels conda-forge
```

### Do once per different lammps version you wish to use


```
conda create -n lammps python=3.7 lammps --yes
```

You know have an environment called  `lammps` in which latest lammps is installed.

### Submission scripts

Add the fllowing at the top of your submission scripts to use the installed lammps: 

```
module load anaconda3
source activate lammps
```

Now all the `lmp_mpi` and `lmp_serial` calls will use LAMMPS as installed in the lammps environment. 

You can create multiple environment with multiple version of lammps and use identical commands to install the same version of lammps on your own machine. 

You can read how to manage your own conda environment with the [conda documentation](https://github.com/conda-forge/lammps-feedstock), simply issue a <code>module load anaconda3</code>, and follow the instructions to create/activate environments. </p>


# Legacy Lammps installation/


Old version of [LAMMPS](https://lammps.sandia.gov/) has been keep on MERCED cluster as a module and can be loaded using</p>
## Loading LAMMPS

You can load a specific verion of lammps with the `module load lammps/lammpsXYZ` command, where XYZ is LAMMPS version

## LAMMPS18 and more recent ##

When using LAMMPS18 and more recent, we recommend users anaconda and conda-forge as regular version get release and can be installed without having to request it to the administrators. See first sections f this page. 


<h2>Submitting LAMMPS Jobs</h2>
<p>Both single core and multi-core LAMMPS jobs can be run on the cluster.</p>
<p>Single core LAMMPS example job submission script:</p>
<pre>#!/usr/bin/env bash

#SBATCH --job-name=Sim-8
#SBATCH --partition=std.q
#SBATCH --mem=1G
#SBATCH --export=ALL
module load lammps/lammps16
srun --hint=nomultithread lmp_mpi &lt; Project.txt7 &gt; output_9_1.txt
</pre>
<p>Note that single core LAMMPS is invoked using <em>srun --hint=nomultithread</em> option.</p>
<p>Multi-core (single node) LAMMPS example job submission script:</p>
<pre>#!/usr/bin/env bash

#SBATCH --job-name=Sim-8
#SBATCH --partition=std.q
#SBATCH --mem=1G
#SBATCH --export=ALL
#SBATCH --ntasks=24

module load lammps/lammps16

mpirun -np 24 lmp_mpi -in Project.txt7 &gt; output_25_1.txt
</pre>
<p>Multi-Core _and multi node_ LAMMPS example job:</p>
<pre>#!/usr/bin/env bash

#SBATCH --job-name=Sim-8
#SBATCH --partition=std.q
#SBATCH --mem=1G
#SBATCH --export=ALL

# note the new --nodes, and -per-node changes. 
#SBATCH --nodes=3
#SBATCH --ntasks-per-node=24

module load lammps/lammps16
mpirun -n 72 lmp_mpi -in Project.txt7 &gt; output_25_1.txt
</pre>
<p><strong>Note:</strong> It might be efficient to run your MPI jobs exclusively on an entire node WITHOUT sharing the node with other users. In that case, you can add</p>
<pre>#SBATCH --exclusive
</pre>
<p>option in your submission script.</p>
<p>Using</p>
<pre>--exclusive</pre>
<p>flag will restrict other users to access the node and hence it is important to be extra-cautious while using the option.</p>
<p> </p>
<h2> </h2>
