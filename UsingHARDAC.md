### How to login to HARDAC (**H**igh-throughput **A**pplied **R**esearch **D**ata **A**nalysis **C**luster) 

* The login node for HARDAC is hardac-login.genome.duke.edu. It is possible to ssh directly if your computer is on DHTS network by:
    - Open Terminal or Git Bash and type in the command:

        `ssh <net-id>@hardac-login.genome.duke.edu `

    - Enter password and you will be able to see the hardac-login prompt

* If you are not on a DHTS network, then the preferred way is to [connect to VPN](https://github.com/DukeCAGT/bioinfo_tasks/wiki/VPN)and then follow the above steps. 
_(If you cannot log on to hardac-login.genome.duke.edu, please contact gcb-help@duke.edu and ask for access to HARDAC.)_

* The login node can be used to make, remove or access different directories, but make sure to navigate to one of the interactive nodes for running any job. This can be done using the command: `srun --pty bash -i`

### How to move data to/from HARDAC

