# Our Wiki has moved to our newly published documentation page! Please [click here](https://ucmerced.github.io/hpc_docs/#/) to get redirected! 
Jupyter is available on the Merced head node. 

1) Ask Research IT for an account on the merced cluster
2) you can now head to `https://merced.ucmerced.edu/jupyter/` and login with your cluster credentials. 
3) Optionally Create a custom environment to use Python, or use other jupyter available kernels: 

```
$ module load anaconda3
$ conda create -n A_Name ipykernel
...
$ source activate A_Name
$ python -m ipykernel install --user --name A_Name
```

This new environment should appear in your Jupyter environment on Merced; You can can create notebook with this new environment, or change the environment of existing kernel. 

You can also update packages in these environment , read more on the [conda documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)

** Avoid running large jobs on the head node. **

If you need to use the compute nodes, you may want to rely on a library like [Dask](https://dask.org/).

**Python on merced**

You can use any Python library on Merced using conda as stated in the Jupyter section above. 

To create a custom environment to use Python do the following **once** per environment. 

```
$ module load anaconda3
$ conda create -n A_Name python=3.7
[... snip ... ]
```

Any time you wish to work in this environment you can do: 
```
$ module load anaconda3
$ source activate A_Name
(A_Name) $ # use conda or pip to install all the libraries you like.
```

Note: `anaconda3` can manage python2 environments;

In your submit script, do not forget to do the following before any command involving Python.

```
module load anaconda3
source activate A_Name
```

You can also update packages in these environment , read more on the [conda documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html), we also advise you to use [conda-forge](https://conda-forge.org/) if you need even more recents versions of your Python packages. 


** (Interactive) Python parallel computing with Dask on Merced.** 

If you are using Jupyter and/or Python on Merced, you may want to do some parallel computation, even with interactive work. 

We recommend to install and setup [Dask](https://dask.org/) to do so.  Dask will provide you with workers that can run on the compute node while your interactive session can be on the head node. One advantage is that you can use Dask on your personal computer and only need minimal to no changes to run on merced. 

**STEP 1 Get familiar with Dask.**

You need to know how to work with dask and to create a dask `client`. Refer to [dask]() documentation.

**STEP 2 **

On merced you want to have access to
[dask_jobqueue](https://jobqueue.dask.org/en/latest/generated/dask_jobqueue.SLURMCluster.html) and SLURMSluster. Instead of creating a client without any parameter start with the following:

```
from dask_jobqueue import SLURMCluster
cluster = SLURMCluster(
    queue='fast.q', # or std.q, preempt.q, gpu.q...
    cores=1, #  up to 24
    memory="10 GB" # up to 240 on merced.
)
```

Now you can `scale` your cluster by asking for example 4 workers with above configuration.

```
cluster.scale(jobs=4) 
```

Now you can create clients who will use those workers:

```
from dask.distributed import Client
client = Client(cluster)
```


**TIP: run the same code on merced and your laptop**
```
import socket
hostname = socket.gethostname()
if hostname.startswith('merced') or hostname.startswith('mrcd'):
    from dask_jobqueue import SLURMCluster
    cluster = SLURMCluster(...)
else:
    cluster = None

from dask.distributed import Client
client = Client(cluster)
```

**Pre-emptible queue.**

If you are doing interactive work you may leave the workers idle for most of the time, preventing others to use resources. At the same time it would be great to use many core and a lot of RAM. 

We are thus experimenting with a preemptible queue on Merced. 

The preemptible queue works as follow: 

 - By submitting something on `preempt.q` you will have far few restrictions than on other queues with the understanding that if another job comes around and needs the resources your job has 30 seconds to finish what it is doing and will otherwise get killed and resources taken over.

As Dask is resilient to individual worker failure, this make it a perfect candidate for initeractive exploratory work.


