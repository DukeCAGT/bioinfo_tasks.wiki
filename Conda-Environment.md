## How to set up Miniconda environment in HARDAC

Each user in HARDAC can have their own [Conda environment](https://conda.io/en/latest/index.html). We use lightweight Miniconda installation for Python (python 2.7 and python 3.6) which can be found in:
 * Python 2.7: _/data/reddylab/software/miniconda2/bin/conda_
 * Python 3.6: _/data/reddylab/software/miniconda3/bin/conda_

Briefly, conda is a Python package manager that includes it's own Python and built in capabilities to create and manage virtual environments. You can think in these virtual environments as **isolated boxes** where you can install, remove and modify Python packages without affect the root Python installation. To install packages, you can use either the native "**conda install _package-name_**" command or "**pip install _package-name_**" (or if you have access to the sources you can use setuptools or python setup.py install). In any case, the packages will go under your user-specific environment folder. 

A **base** conda environment has been created that contains a number of libraries and tools that are commonly used. This is going to serve as the base of your environment. Given below is a step-by-step guide of how to do it. 

**NOTE:** All of the below given steps are for creating a Python3 conda environment (hence miniconda3). To create Python2 conda environment, change **`/data/reddylab/software/miniconda3/bin/conda`** path to **`/data/reddylab/software/miniconda2/bin/conda`** in all steps where the former path is used.

### Step-by-step guide:

1. SSH into HARDAC using: `ssh <net-id>@hardac-login.genome.duke.edu`

2. Create a conda configuration file '.condarc' in your $HOME directory. This is to avoid the occurrence of error due to lack of enough space when you attempt to download your initial packages in your $HOME directory using the command:

   ```
   $ cat $HOME/.condarc pkgs_dirs: - /data/reddylab/reddytest/tmp
   ```

3. Create your own conda environment cloning the **base** environment:

   ```
   /data/reddylab/software/miniconda3/bin/conda create --prefix
   /data/reddylab/software/miniconda3/envs/YOURNAME --clone base
   ```

   During the installation, you should see something like:

    ```
    Source: /data/reddylab/software/miniconda3/envs/base
    Destination: /data/reddylab/software/miniconda3/envs/YOURNAME
    ```

   This will create a conda environment called **YOURNAME** under the common path  
   _/data/reddylab/software/miniconda3/envs/_. 

4. Activate your environment: The following commands are used to activate the conda environment we created from the above step. It is important to understand that to use and modify the environment, we need to **get into it** which in conda jargon is called **Activate**. Conversely, if you want to stop using the environment you should **deactivate** it with _source deactivate_.

```
$ source /data/reddylab/software/miniconda3/bin/activate /data/reddylab/software/miniconda3/envs/YOURNAME
```

5. Add the activate command to your .bashrc (Optional). This step ensured that every time you open a new shell you will be using your own python environment. Also, with that you can avoid the long absolute paths to the _conda_ and _source_ commands. 

```
$ echo -e "source /data/reddylab/software/miniconda3/bin/activate YOURNAME" >> $HOME/.bashrc
```

   You can create and have multiple environments.Although you should only be able to modify your own environments, you can use other environments.

