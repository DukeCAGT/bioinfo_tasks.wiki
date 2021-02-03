### How to use GCB UCSC trackhub server

The trackhub server was created by GCB in Spring 2016 for hosting UCSC genome browser tracks and IGV tracks. It is available at _trackhun.genome.duke.edu_.

* First navigate to HARDAC login node and then the transfer node using the following commands (assuming abc123 is your netID):

    ```
    ssh abc123@hardac-login.genome.duke.edu
    ssh abc123@hardac-xfer.genome.duke.edu
     ```

* Once logged in to the transfer node in HARDAC, you can ssh into the trackhub server using the command: 

    `ssh abc123@trackhub.genome.duke.edu`

*  You can navigate to your labspace using `cd /nfs/trackhub/reddylab/` and create a new directory (myDirectory) for transferring files to be visualized in UCSC or IGV.

* To upload files to the server, first exit the trackhub serve r and log onto hardac-xfer. from there, you can transfer the required files to the trackhub server node by:

    ` scp myFile.bw abc123@trackhub.genome.duke.edu:/nfs/trackhub/reddylab/myDirectory `

* The uploaded data will be accessible/loadable to UCSC here: http://trackhub.genome.duke.edu/reddylab/myDirectory/myFile.bw

* If you are not able to access it, you should ssh back to the trackhub server via hardac-xfer and change permissions: 

     `chmod o+rx -R myDirectory/`