[SLURM](https://slurm.schedmd.com) is a "workload manager" that schedules and runs everyone's batch jobs on the RCC and DCC clusters. It also manages resources usage of those jobs.

We interact with SLURM in a variety of ways. Full documentation for each command can be found at [the SLURM website](https://slurm.schedmd.com/man_index.html). SLURM also provides a helpful [cheat sheet](https://slurm.schedmd.com/pdfs/summary.pdf).

## Foreground commands

Run foreground and interactive commands with [`srun`](https://slurm.schedmd.com/srun.html):
- `--account` specify the SLURM account associated with a job  
- `-p` selects the Slurm partition ("compute", "gpu") to run the job on.  
- `--pty` runs the job in pseudo-terminal.  

Jobs are charged per-lab. To change which lab is charged for a job, run `run` with the `--account=[lab name]` option.

Examples:  
`srun hostname`  
runs the `hostname` command on any node in the default partition

`srun --account=reddylab -p compute hostname`  
runs the `hostname` command on any node in the all partition

`srun --account=reddylab -p interactive --pty bash`  
runs `bash` in a pseudo-terminal on a node in the special interactive partition. This is useful for developing and debugging scripts.

## Background commands

Run background commands with [`sbatch`](https://slurm.schedmd.com/sbatch.html). `sbatch` options are similar to `srun`. `sbatch` can create slurm-[job id].out and slurm-[job id].err files that will have the stdout and stderr outputs of the batch job. 

Jobs are charged per-lab. To change which lab is charged for a job, run `run` with the `--account=[lab name]` option.

## Job control

Check the status of job with [`squeue -u [netid]`](https://slurm.schedmd.com/squeue.html).

Cancel jobs with [`scancel`](https://slurm.schedmd.com/scancel.html).

`scancel [jobid]`
cancels a particular job

`scancel -u [netid]`
cancels all jobs for user netid, including interactive jobs

## Job inspection
When a job is finished it will be in accounting list. Check with [`sacct`](https://slurm.schedmd.com/sacct.html).

`sacct` example:
`sacct -o JobName,State,MaxRSS,ReqMem,Elapsed`  
This shows how much memory the job used (`MaxRSS`) and how much was requested (`ReqMem`). You can use the output of `sacct` to fine-tune scripts used with `sbatch`.

`seff` gives you a few efficiency statistics associated with a job (better suited to be run on COMPLETED jobs)
```sh
$ seff <SLURM_JOB_ID>
```

Example:
```sh
$ seff 121291
Job ID: 121291
Cluster: slurm
User/Group: aeb84/domain users
State: COMPLETED (exit code 0)
Nodes: 1
Cores per node: 8
CPU Utilized: 1-02:49:47
CPU Efficiency: 97.83% of 1-03:25:28 core-walltime
Job Wall-clock time: 03:25:41
Memory Utilized: 223.91 GB
Memory Efficiency: 24.12% of 928.16 GB
```

## Slurm Cluster Information

[`sinfo`](https://slurm.schedmd.com/sinfo.html) prints information about all partitions  
`sinfo -p [partiton]` prints information about [partition]

## Slurm Scripts

Users can add special comments to shell scripts that slurm will use to set options. These `#SBATCH` comments are in lieu of running sbatch with the comment values as command line options. Any sbatch option documented in the [man page](https://slurm.schedmd.com/sbatch.html) can be used with a `#SBATCH` comment in the batch file.
e.g., 
```
#SBATCH --mem=400M
```
sets the requested memory to 400 MB

```
#SBATCH --mail-type=END
#SBATCH --mail-user=j.doe@duke.edu
```
emails j.doe@duke.edu when the job finishes

Run tasks serially from sbatch shell script using srun to run each step.
```
#!/bin/bash
srun hostname
srun whoami
```

### [Array jobs](https://slurm.schedmd.com/job_array.html)

`sbatch --array` will run multiple jobs in parallel

```
#!/bin/bash

#SBATCH --mem=400M
#SBATCH --array=1-5%2
echo $SLURM_ARRAY_TASK_ID
```
runs a total of five tasks, two at a time. each task just echos the value of  $SLURM_ARRAY_TASK_ID

```
#!/bin/bash

#SBATCH --mem=400M
#SBATCH --array=1-5%2

IDX=$SLURM_ARRAY_TASK_ID
FILENAME=$(ls data/*.fasta | awk NR=$IDX)
echo $FILENAME
```
runs a total of five tasks, two at a time. each task picks a filename from the list of fasta files in the data directory using AWK