By default, the only available kernel in JupyterHub notebooks is a GCB managed Python3. It is possible to install your own kernels with the packages and modules that fits each user's need (eg., Python2 conda environment or R kernel).  

### How to install python kernel from a conda environment

* It is necessary to have a conda environment of your own to start with installing IPython kernels. If not, please refer to [Conda-Python environments Wiki](https://github.com/DukeCAGT/bioinfo_tasks/wiki/Conda-Environment) page. This is one recommended way of managing your Python environment. 

* Now, assuming you have a conda environment named **revathy** with Python2 and all the packages needed are available with this conda environment, below given is the way to make the kernel available in JupyterHub:
```

$ source /data/reddylab/software/miniconda2/bin/activate revathy
(revathy) $ conda install ipykernel # or pip intstall ipykernel
(revathy) $ conda -m ipykernel install --user --name python2-revathy --display-name "Python2 (revathy)"

```

* Once this step is successfully executed, you can navigate to JupyterHub in your browser and from the **Kernel** drop-down menu, select **Change kernel** option. A list of kernels already present in your environment would appear as a drop-down menu. From the list, choose Python2 (revathy) ad your desired kernel. 

* This would restart that particular Jupyter notebook with the new kernel selected. 


### How to install an R kernel

It is possible to use R in Jupyter notebooks. All you need to do is to install the Kernel. Many people manage their R environments differently, so we will leave that out of this tutorial. Keep in mind that you will install the Kernel and have the packages from whichever R you use to run the following commands. 

Given below is an example the R installation available with my conda environment is used. (Note that conda can also manage R installations). 

```

$ source /data/reddylab/software/miniconda2/bin/activate r_conda
$ R
# The  following commands should be run inside the R command line
install.packages('devtools')
devtools::install_github('IRkernel/IRkernel') # or devtools::install_local('IRkernel-master.tar.gz')
IRkernel::installspec(name = 'ir32', display name = 'R 3.2 (r-conda)') # to register the kernel in the current R installation

```