## How to access Jupyterhub

* GCB has installed and made available a [jupyterhub](https://jupyter.org/hub) server to facilitate the usage of Jupyter notebooks in HARDAC. You will need access to HARDAC to access Jupyterhub

* Use your netID and password to log in: https://jupyterhub.genome.duke.edu (make sure you are connected to the DUHS VPN).

* If you are logging in to Jupyterhub for the first time, it is necessary to symlink the lab directory to a folder in your home directory in HARDAC for it to appear in Jupyterhub folders. This can be done using the command:
  
     `ln -s /data/reddylab reddylab_data` 

* The above step ensures that all directories in **_/data/reddylab/_** are available in the **_reddylab_data_** folder in Jupyterhub