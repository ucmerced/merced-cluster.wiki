Jupyter is availlable on the merced head node. 

1) Ask Reaseach IT to opt-in. We'll add your user to the `jupyter` group (`usermod -a -G jupyter <yourusername>`). 
2) you  can now head to `https://merced.ucmerced.edu/jupyter/` and login with your cluster credentials. 
3) Create a custom enviroment to use Python: 

```
$ module load anaconda3
$ conda create -n python3 ipykernel
...
$ source activate python3
$ python -m ipykernel install --user
```