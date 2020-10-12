Bowtie2 is an ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences. 

#### Align reads using the tool Bowtie2

* Ensure to be on one of the interactive nodes in HARDAC using the command `srun --pty bash -i`
* Once on the interactive node, load the bowtie2 aligner using: `module load bowtie2`
* The usage for bowtie2 tool is given below:

```
bowtie2 \
    -x /path/to/reference_genome_file \
    -1 /path/to/input_forward_strand.fastq \
    -2 /path/to/input_reverse_strand.fastq \
    -S /path/to/output_file.sam
```

If the index file for the reference genome isn't present in the directory, indexing can be done by:

```
bowtie2-build /path/to/reference_genome_file.fasta /path/to/reference_genome_file.index
```

The **bowtie2-build** command outputs 6 files, using the same rootname: reference_genome_file.1.bt2, reference_genome_file.2.bt2, reference_genome_file.3.bt2, reference_genome_file.4.bt2, reference_genome_file.rev.1.bt2, reference_genome_file.rev.2.bt2

There are two main modes while aligning your reads: local and end-to-end. In *local* mode, for each read bowtie2 will try to align a subset of the read (a substring which length can be defined with the *--seed* argument) and expand the alignment. Often, the best alignment is shorter than the length of the read. In contrast, in *end-to-end* mode, the whole read will need to align against the indexed reference genome, even with mismatches and/or gaps. Depending on the application, you might want to align end-to-end or locally. For instance, aligning fixed-length gRNA reads, you might want to do so in end-to-end mode (against a custom made index).   

Bowtie2 has a lot of different configurations that defines how it gets ran. More details and explanations for various parameters and usage can be found in the [Bowtie2 manual](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml)