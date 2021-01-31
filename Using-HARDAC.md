### How to login to HARDAC (**H**igh-throughput **A**pplied **R**esearch **D**ata **A**nalysis **C**luster) 

* The login node for HARDAC is hardac-login.genome.duke.edu. It is possible to ssh directly if your computer is on DHTS network by:
    - Open Terminal or Git Bash and type in the command:

        `ssh <net-id>@hardac-login.genome.duke.edu `

    - Enter password and you will be able to see the hardac-login prompt

* If you are not on a DHTS network, then the preferred way is to [connect to VPN](https://github.com/DukeCAGT/bioinfo_tasks/wiki/VPN)and then follow the above steps. 
_(If you cannot log on to hardac-login.genome.duke.edu, please contact gcb-help@duke.edu and ask for access to HARDAC.)_

* The login node can be used to make, remove or access different directories, but make sure to navigate to one of the interactive nodes for running any job. This can be done using the command: `srun --pty bash -i`

### How to move data to/from HARDAC

* Be sure to use the dedicated transfer node (hardac-xfer.genome.duke.edu) for file transfers into and out of the cluster. File transfers can be done via sftp, scp or rsync over ssh. Also, keep in mind your home directory only has 5GB, so send all output to the lab directory. 

* It is possible to transfer data into and out of HARDAC's GPFS scratch storage from workstations connected to the Duke Medicine network or Duke Medicine VPN using scp or rsync. Numerous Windows programs can also be used for scp, including WinSCP, FileZilla and pscp (a standlone binary that closely resembles the unix scp command).

* scp and sftp are both used from a Terminal window. The basic syntax of scp is

    `scp [from] [to]`

#### Transfer file into HARDAC

* To push a single file from your local system to HARDAC: 
_(Assuming the example netid abc123 and the file is transferred to **myFolder** in **reddylab**, following is to be run on the terminal)_

    `scp myfile.txt abc123@hardac-xfer.genome.duke.edu:/data/reddylab/myFolder`

