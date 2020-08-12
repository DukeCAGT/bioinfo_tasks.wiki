## How to set up Miniconda environment in HARDAC

Each user in HARDAC can have their own [Conda environment](https://conda.io/en/latest/index.html). We use lightweight Miniconda installation for Python 2.7 which can be found in:
 _/data/reddylab/software/miniconda2/bin/conda_

### Step-by-step guide:

1. SSH into HARDAC using: `ssh <net-id>@hardac-login.genome.duke.edu`

2. Create a conda configuration file '.condarc' in your $HOME directory. This is to avoid the occurrence of error due to lack of enough space when you attempt to download your initial packages in your $HOME directory using the command:

   `$ cat $HOME/.condarc
      pkgs_dirs:
          - /data/reddylab/reddytest/tmp`

3. Create your own conda environment cloning the **base** environment:

   `/data/reddylab/software/miniconda2/bin/conda create --prefix
    /data/reddylab/software/miniconda2/envs/YOURNAME --clone base`

   During the installation, you should see something like:

    `Source: /data/reddylab/software/miniconda2/envs/base`

    `Destination: /data/reddylab/software/miniconda2/envs/YOURNAME`

   This will create a conda environment called **YOURNAME** under the common path  
   _/data/reddylab/software/miniconda2/envs/_. 

4. Activate your environment: The following commands are used to activate the conda environment we created from the above step. It is important to understand that to use and modify the environment, we need to **get into it** which in conda jargon is called **Activate**. Conversely, if you want to stop using the environment you should **deactivate** it with _source deactivate_.

   `source /data/reddylab/software/miniconda2/bin/activate             /data/reddylab/software/miniconda2/envs/YOURNAME`

5. Add the activate command to your .bashrc (Optional). This step ensured that every time you open a new shell you will be using your own python environment. Also, with that you can avoid the long absolute paths to the _conda_ and _source_ commands. 

   `conda -e "source /data/reddylab/software/miniconda2/bin/activate YOURNAME" >> $HOME/.bashrc`

   You can create and have multiple environments.Although you should only be able to modify your own environments, you can use other environments.

