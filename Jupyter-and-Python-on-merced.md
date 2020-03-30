[[_TOC_]]

Jupyter is available on the merced head node. 

1) Ask Reaseach IT to opt-in. We'll add your user to the `jupyter` group (`usermod -a -G jupyter <yourusername>`). 
2) you  can now head to `https://merced.ucmerced.edu/jupyter/` and login with your cluster credentials. 
3) Create a custom enviroment to use Python: 

```
$ module load anaconda3
$ conda create -n A_Name ipykernel
...
$ source activate A_Name
$ python -m ipykernel install --user --name A_Name
```

This new environment should appear in your Jupyter environment on Merced; You can can create notebook with this new environment, or change the environment of existing kernel. 

You can also update packages in these environment , read more on the [conda documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)

# Avoid running large jobs on the head node. 

If you need to use the compute nodes, you may want to rely on a library like [Dask](https://dask.org/).

# Python on merced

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
