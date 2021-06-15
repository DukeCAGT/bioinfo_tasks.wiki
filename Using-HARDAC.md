The HARDAC cluster (**H**igh-throughput **A**pplied **R**esearch **D**ata **A**nalysis **C**luster) is designed for high-throughput analysis of large genomic data-sets. (For more information, visit [website](https://genome.duke.edu/cores-and-services/computational-solutions/compute-environments-genomics))

The available nodes in HARDAC can roughly fall into 4 categories:
1. **Login node**: This is the node that you ssh into for logging into the cluster. It can be used for making, accessing or removing directories/files in the cluster. (More information of [How to login](#how-to-login-to-hardac) in the next section)
2. **Interactive node**: It is necessary to navigate to an interactive node to run any job in HARDAC. **Slurm** is used as the job scheduler in HARDAC (Tutorials for slurm commands can be found [here](https://slurm.schedmd.com/tutorials.html)). Navigating to an interactive node can be done using the command: `srun --pty bash -i`. **sinfo** can be used to get information of all interactive nodes present in HARDAC. 
3. **Transfer node**: The HARDAC cluster hosts a dedicated transfer node, _hardac-xfer.genome.duke.edu_ that mounts a number of storage volumes under the /nfs directory. Utilities like cp or rsync can be used to transfer data between these network storage volumes and HARDAC's GPFS scratch storage. (Navigate to [How to move data to or from HARDAC](#how-to-move-data-to-or-from-hardac) section for a step-by-step guide of transferring data) 
4. **Trackhub**: GCB has created a server dedicated to hosting genome browser tracks, _trackhub.genome.duke.edu_. (Navigate to [GCB UCSC trackhub server page](https://github.com/DukeCAGT/bioinfo_tasks/wiki/Trackhub-server) for more info)

### How to login to HARDAC 

* The login node for HARDAC is hardac-login.genome.duke.edu. It is possible to ssh directly if your computer is on DHTS network by:
    - Open Terminal or Git Bash and type in the command:

        `ssh <net-id>@hardac-login.genome.duke.edu `

    - Enter password and you will be able to see the hardac-login prompt

* If you are not on a DHTS network, then the preferred way is to [connect to VPN](https://github.com/DukeCAGT/bioinfo_tasks/wiki/VPN) and then follow the above steps. 
_(If you cannot log on to hardac-login.genome.duke.edu, please contact gcb-help@duke.edu and ask for access to HARDAC.)_

### How to move data to or from HARDAC

* File transfers are done using the transfer node (hardac-xfer.genome.duke.edu) via sftp, scp or rsync over ssh. Also, keep in mind your home directory only has 5GB, so send all output to the lab directory while transferring. 

* It is possible to transfer data into and out of HARDAC's GPFS scratch storage from workstations connected to the Duke Medicine network or Duke Medicine VPN using scp or rsync. Numerous Windows programs can also be used for scp, including WinSCP, FileZilla and pscp (a standlone binary that closely resembles the unix scp command).

* scp and sftp are both used from a Terminal window. The basic syntax of scp is

    `scp [from] [to]`

#### Transfer files into HARDAC

* To push a single file from your local system to HARDAC: 
_(Assuming the example netid abc123 and **myFile.txt** is transferred from **/Users/abc123/Documents** folder in local to **myFolder** in **reddylab**, following is to be run on your **local terminal**)_

    `scp myFile.txt abc123@hardac-xfer.genome.duke.edu:/data/reddylab/myFolder`

* To push an entire directory from your local system to HARDAC:

   `scp -r path/to/myDirectory abc123@hardac-xfer.genome.duke.edu:/data/reddylab/myFolder`


#### Transfer files from HARDAC to local

* To pull a single file from HARDAC into your local:
_(Assuming the example netid abc123 and **myFile.txt** is transferred from **myFolder** in **reddylab** to **/Users/abc123/Documents** folder in your local system, following is to be run on your **HARDAC terminal**)_

    `scp abc123@hardac-xfer.genome.duke.edu:/data/reddylab/myFolder/myFile.txt /Users/abc123/Documents`
    
    `scp abc123@hardac-xfer.genome.duke.edu:/data/reddylab/myFolder/myFile.txt .`
_(This will transfer the file into the current working directory in your local machine)_

* To pull an entire directory from HARDAC into your local _(myFolder directory from HARDAC into Documents in local)_:
  
    `scp -r abc123@hardac-xfer.genome.duke.edu:/data/reddylab/myFolder /Users/abc123/Documents`

### HARDAC Modules

Global software installation isn't a good solution for users because users often need different dependencies and to pin the dependency versions. "Environment Modules" helps solve this problem.

Environment Modules

- Already on HARDAC cluster
- Must be activated to use
- Only higher profile software provided
- no per-user licensed software

`module` does not work on login node, only on worker nodes -- don't run jobs on login! 

Use `module` command to manage modules:  
`module avail` - list all modules  
`module avail [term]` - search for modules with term  
`module load [module]` - activate a module  
`module unload [module]` - deactivate a module  
`module purge` - deactivate all currently active modules  

#### R

To create and use new libraries for R 
1.  create a new directory in your lab's /data directory, like
`mkdir /data/reddylab/env/r_libs` . 
2. load up the R module: `module load R/3.6.1-gcb03`. 
3. export the new directory to the R_LIBS_USER environment var: `export R_LIBS_USER=/data/reddylab/env/r_libs:$R_LIBS_USER`
