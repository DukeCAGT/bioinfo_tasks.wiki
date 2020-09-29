### Introduction

Trimmomatic is a fast, multithreaded command line tool that is used for trimming and cropping Illumina (FASTQ) data as well as to remove adapters. Trimmomatic works with FASTQ files compressed using either 'gzip' or 'bzip2' which are identified by use of '.gz' or '.bz2' file extensions. Trimmomatic performs a variety of useful trimming tasks for Illumina paired-end and single ended data. There is a variety of trimming tasks that can be performed using trimmomatic, where the selection of the steps and the associated parameters are entered on the command line. Different trimming steps available are:

* ILLUMINACLIP: Cut adapter and other Illumina-specific sequences from the read
* SLIDINGWINDOW: Performs a sliding window trimming approach. This starts scanning at the 5' end and clips the reads once the average quality within the window falls below a threshold
* MAXINFO: An adaptive quality trimmer which balances read length ad error rate to maximize the value of each read
* LEADING: Cut bases off the start of a read, if below a threshold quality
* TRAILING: Cut bases off the end of a read, if below a threshold quality
* CROP: Cut the read to a specified length by removing bases from the end
* HEADCROP: Cut the specified number of bases from the start of the read
* MINLEN: Drop the read if it is below a specified length
* AVGQUAL: Drop the read if the average quality is below the specified level
* TOPHRED33: Convert quality scores to Phred-33
* TOPHRED64: Convert quality scores to Phred-64

More explanations on the different parameters and the use of the tool can be found in the [trimmomatic user manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf).

### Trimming reads using Trimmomatic software tool

* Ensure to be on one of the interactive nodes and not in the login node in HARDAC. To navigate to interactive node, use command: `srun --pty bash -i`
* Use the command:

```
java -jar /data/reddylab/software/trimmomatic/binary/Trimmomatic-0.32/trimmomatic-0.32.jar PE \
    -phred33 \
    /path_to_file/input_forward.fastq.gz \
    /path_to_file/input_reverse.fastq.gz \
    /path_to_file/output_forward_paired.fastq.gz /path_to_file/output_forward_unpaired.fastq.gz \
    /path_to_file/output_reverse_paired.fastq.gz /path_to_file/output_reverse_unpaired.fastq.gz \
    ILLUMINACLIP: NexteraPE-PE.fa SLIDINGWINDOW:4:15 MINLEN:36
```

* This command generates 4 new files in the corresponding directory - trimmed, paired
 and unpaired for both forward and reverse strands

* The different arguments for this command are:
  * java -jar - which calls the java interpreter as Trimmomatic is coded in Java and _/data/reddylab/software/trimmomatic/binary/Trimmomatic-0.32/trimmomatic-0.32.jar_ indicates the path to the .jar file in HARDAC
  * PE indicates that the sequencing is Paired-end. It can be SE if it the sequencing is Single-ended
  * ILLUMINACLIP uses the NexteraPE-PE.fa which is the fasta file's name that contain the adapters sequence
  * SLIDINGWINDOW:4:15 scans the reads in a 4 base window and if the mean quality drops under 15, the read is trimmed
  * MINLEN:36 is the minimum length of trimmed or controlled reads. In this case, if the reads is smaller than 26, it is discarded

The values of the parameters are specific to the example given above. It will change according to the project's requirements. 

### Trimming reads using trimmomatic.cwl pipeline

* Navigate to one of the interactive nodes in HARDAC
* A working instance of `cwltool` is needed. Do one of the following:
    * Use the `cwltool` found in the `cwl10` conda environment:
    ```
    $ source /data/reddylab/software/miniconda2/bin/activate cwl10
    ``` 
    * Install the latest version of cwltool in your environment. Steps on how to install cwltool can be found in the [documentation](https://github.com/common-workflow-language/cwltool). If cwltool is already installed in the conda environment, you can check if the installation works correctly using the command: `cwltool --version`
* trimmomatic.cwl script can be run using the command: <br/>
  `cwltool /data/reddylab/software/cwl/GGR-cwl/v1.0/trimmomatic/trimmomatic.cwl [input-job-settings]`
* Details about the inputs and settings can be stored in a .yml file or can be directly given in the command line. Typical input file for the trimmomatic.cwl workflow should contain the following details:
```
phred: 33
trailing: 1
end_mode: {SE or PE}
input_read1_fastq_file: 
    class: File
    path: <PATH/TO/first_fastq_input_file.R1.fastq> 

input_read2_fastq_file: 
    class: File
    path: <PATH/TO/first_fastq_input_file.R2.fastq>
sliding_window: 4:15
minlen: 15
illuminaclip: 2:30:15
input_adapters_file: 
    class: File
    path: path/to/adapters_file 

trimmomatic_jar_path: <PATH/TO/trimmomatic.jar>
```

Examples for both usage of trimmomatic can be found in the [TrimReads section](https://github.com/DukeCAGT/bioinfo_tasks/tree/master/Scripts/TrimReads)