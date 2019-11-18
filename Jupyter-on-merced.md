Jupyter is availlable on the merced head node. 

1) Ask Reaseach IT to opt-in. We'll add your user to the `jupyter` group (`usermod -a -G jupyter <yourusername>`). 
2) you  can now head to `https://merced.ucmerced.edu/jupyter/` and login with your cluster credentials. 
3) Create a custom enviroment to use Python: 

```
$ module load anaconda3
$ conda create -n A_Name ipykernel
...
$ source activate python3
$ python -m ipykernel install --user --name A_Name
```

This new environment should appear in your Jupyter environment on Merced; You can can create notebook with this new environment, or change the environment of existing kernel. 

You can also update packages in these environment , read more on the [conda documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)

# Avoid running large jobs on the head node. 

If you need to use the compute nodes, you may want to rely on a library like [Dask](https://dask.org/).