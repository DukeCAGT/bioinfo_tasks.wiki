### How to use UCSC trackhub server

There is a trackhub server to host UCSC genome browser tracks and IGV tracks. It is available at _trackhub-01.oit.duke.edu_.

* It is accessible within the DHTS VPN network:
```sh
$ ssh <NET_ID>@trackhub-01.oit.duke.edu
```

*  You can navigate to your lab space using `cd /nfs/trackhub/reddylab/` and create a new directory (myDirectory) for transferring files to be visualized in UCSC or IGV.

* To upload files to the server, you can transfer the required files to the trackhub server node by:

```sh
$ scp myFile.bw abc123@trackhub-01.oit.duke.edu:/nfs/trackhub/reddylab/myDirectory `
```
* The uploaded data will be accessible/loadable to UCSC here: http://trackhub-01.oit.duke.edu/reddylab/myDirectory/myFile.bw
