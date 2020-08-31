### QC reads using the tool FastQC:

* The fastqc tool can be accessed in your environment using the command: `module load fastqc`
* Once this step is successful, executing the following code will generate QC reports (as .html) on the input fastq files: \
  `fastqc /path/to/input/fastq_file.txt`
* Multiple fastq file names can be given as input to get QC reports of all files in a single run

### QC reads using qc.cwl pipeline

