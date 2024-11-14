# Welcome to OASIS RCC! 
The new computing solution powered by the SoM. This is a list of things you might find helpful while you transition to the new system. 

## General RCC "gotchas"
- Request for OASIS help using [ServiceNow](https://duke.service-now.com/sp?id=sc_cat_item&sys_id=5abcacde1b2c0910d08e433fbd4bcbee). Use the link provided or search for "OASIS Computing".
- Use `ssh <NetID>@rcc-login` to connect to the cluster (VPN-ed or wired)
- In RCC `--account`s are required to run jobs (the SLURM scheduler will not accept your `srun` or `sbatch` commands). Use `reddylab` unless you have a good reason.
- User groups are defined and managed on [Grouper](https://groups.oit.duke.edu/grouper), and they have *terribly long* Unix group names. On the flip side, it should be possible and easier to manage groups with members from several labs   

## Jupyter notebooks: from JupyterHub to Open OnDemand
The new cluster provides access via jupyter notebooks powered by OpenOnDemand. You can access the portal here (requires VPN): https://rcc-ondemand.dhe.duke.edu/ 
It is now possible to use arguments and runtime options when spawning Jupyter notebooks. For example, you can now request more memory or CPUs for your notebook jobs, keep the job alive for longer or change your working directory. 

In addition to Jupyter notebooks, it is now possible to run VS Code and Rstudio servers from the cluster, which expands cluster usability with multiple flexible interfaces. 

## Clean `/home/<NetID>` home folder
The `/data/reddylab` folder in HARDAC was fully migrated over to `DCC`, but your `$HOME` directory was not preserved. You need to reconfigure your shell with whatever preferences you had there (e.g. configuation files like ~/.bashrc and ~/.tmux.conf, symbolic links to `/data/reddylab` and other folders, etc.). 

If you use Jupyter notebooks, you will need to install the jupyter kernels. Just activate the environment containing the `python` or `R` kernels you want to install:

```sh
$ mamba activate /data/reddylab/Alex/software/miniforge3/envs/keith_encode
```

 and follow the next steps:
 - **R**: in the R terminal, run the following (from [here](https://github.com/IRkernel/IRkernel)):
 ```sh
 $ R
 > IRkernel::installspec(name = 'irKeithEncode', displayname = 'R (keith_encode)')
 ``` 
 - **python**: in the command line, run this (full documentation [here](https://ipython.readthedocs.io/en/latest/install/kernel_install.html)):
 ```sh
 $ python -m ipykernel install --user --name py3keithencode --display-name "Python3 (keith_encode)"
 ```
