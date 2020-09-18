### Trimming reads using Trimmomatic software tool

* Ensure to be on one of the interactive nodes and not in the login node in HARDAC. To navigate to interactive node, use command: `srun --pty bash -i`
* Use the command:

```
java -jar /data/reddylab/software/trimmomatic/binary/Trimmomatic-0.32/trimmomatic-0.32.jar PE \
    -phred33 \
    path_to_file\input_forward.fastq.gz \
    path_to_file\input_reverse.fastq.gz \
    path_to_file\output_forward_paired.fatsq.gz path_to_file \
    output_forward_unpaired.fastq.gz \
    path_to_file\output_reverse_paired.fastq.gz path_to_file \
    output_reverse_unpaired.fastq.gz \
    ILLUMINACLIP: NexteraPE-PE.fa SLIDINGWINDOW:4:15 MINLEN:36
```

* This command generates 4 new files in the corresponding directory - trimmed, trimmed and unpaired for both forward and reverse strands

### Trimming reads using trimmomatic.cwl pipeline

* Navigate to one of the interactive nodes in HARDAC
* Install the latest version of cwltool in your environment. Detailed documentation on how to install cwltool can be found [here]
(https://github.com/common-workflow-language/cwltool). If cwltool is already installed in the conda environment, you can check if the installation works correctly using the command: `cwltool --version`
* trimmomatic.cwl script can be run using the command: <br/>
  `cwltool trimmomatic.cwl [input-job-settings]`
* Details about the inputs and settings can be stored in a .yml file or can be directly given in the command line. Typical input file for the trimmomatic.cwl workflow should contain the following details:
> phred: {} \
> headcrop: \
> end_mode: {SE or PE} \
> input_read1_fastq_file: 
> > class: File \
> > path: path/to/first_fastq_input_file 
>
> minlen: \
> input_read2_fastq_file: 
> > class: File \
> > path: path/to/second_fastq_input_file 
>
> sliding window: \
> illuminaclip: \
> input_adapters_file: 
> > class: File \
> > path: path/to/adapters_file 
>
> trimmomatic_jar_path: path/to/.jar file