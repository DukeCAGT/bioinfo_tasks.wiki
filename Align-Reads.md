Bowtie2 is an ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences. 

#### Align reads using the tool Bowtie2

* Ensure to be on one of the interactive nodes in HARDAC using the command `srun --pty bash -i`
* Once on the interactive node, load the bowtie2 aligner using: `module load bowtie2`
* The usage for bowtie2 tool is given below:

`bowtie2 -x /path/to/index_file.fasta -U /path/to/input_forward_strand.fastq /path/to/input_reverse_strand.fastq -S /path/to/output_file.sam`

If the index file for the reference genome isn't present in the directory, indexing can be done by:

`bowtie2-build /path/to/reference_genome_file.fasta /path/to/reference_genome_file.fasta.index`

The **bowtie2-build** command generally outputs 6 files: reference_genome_file.1.bt2, reference_genome_file.2.bt2, reference_genome_file.3.bt2, reference_genome_file.4.bt2, reference_genome_file.rev.1.bt2, reference_genome_file.rev.2.bt2

More details and explanations for various parameters and usage can be found in the [Bowtie2 manual](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml)