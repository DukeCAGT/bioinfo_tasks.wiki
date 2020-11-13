When using dual-indexing in your sequencing samples (e.g. Paired-end sequencing with UMIs in RNA-seq or STARR-seq samples), the standard demultiplexing strategy in BaseSpace breaks and consequently, all the reads end up Undetermined.

Lets assume the following SampleSheet.csv where UMIs are placed in i7, which is represented by Ns in the index1 column:

```
[Header],,,,,,,,,
IEMFileVersion,4,,,,,,,,
Investigator Name,Keith,,,,,,,,
Experiment Name,KS79,,,,,,,,
Date,28-Jun-19,,,,,,,,
Workflow,GenerateFASTQ,,,,,,,,
Application,FASTQ Only,,,,,,,,
Assay,STARR-seq,,,,,,,,
Description,,,,,,,,,
Chemistry,Amplicon,,,,,,,,
PhiXPercent,5,,,,,,,,
,,,,,,,,,
[Reads],,,,,,,,,
26,,,,,,,,,
26,,,,,,,,,
,,,,,,,,,
[Data],,,,,,,,,
Sample_ID,Sample_Name,Sample_Plate,Sample_Well,I7_Index_ID,index,I5_Index_ID,index2,Sample_Project,Description
LS_Input_SSORI_1,LS_Input_SSORI_1,,,i7_UMI,NNNNNN,i5_7,ACATAGCG,,
LS_Input_SSORI_2,LS_Input_SSORI_2,,,i7_UMI,NNNNNN,i5_8,GTGCGATA,,
LS_Input_SSORI_3,LS_Input_SSORI_3,,,i7_UMI,NNNNNN,i5_9,CCAACAGA,,
LS_Input_SSORI_4,LS_Input_SSORI_4,,,i7_UMI,NNNNNN,i5_10,TTGGTGAG,,
LS_Input_SSORI_5,LS_Input_SSORI_5,,,i7_UMI,NNNNNN,i5_1,AGCGCTAG,,
LS_Input_SSORI_6,LS_Input_SSORI_6,,,i7_UMI,NNNNNN,i5_2,GATATCGA,,
LS_Input_SSORI_7,LS_Input_SSORI_7,,,i7_UMI,NNNNNN,i5_3,CGCAGACG,,
LS_Input_SSORI_8,LS_Input_SSORI_8,,,i7_UMI,NNNNNN,i5_4,TATGAGTA,,
```

As mentioned, this will not demultiplex well in Basespace.

There are 2 work arounds:

1. Using the MiSeq to perform the demultiplexing step. The software is called MiSeq Reporter and you will be using the small computer integrated into the Miseq, which slows things down a bit, but it works. The files will need tobe retrieved in a USB drive from the MiSeq machine. This is the simplest option. Do the following steps:

      a. Navigate to the MiSeq Analysis run folder on the D drive. For example:

      `D:\Illumina\MiSeq Analysis\141007_M001_0016_000000000-AB8A8`

      b. Delete the file called queuedforanalysis.txt (or QueuedForAnalysis.txt) in the run folder. Deleting this file from the run folder triggers MiSeq Reporter to start analysis. This file will reappear (as QueuedForAnalysis.txt) with current data and time stamp, indicating that MiSeq Reporter has started analyzing the run. 

2. Copying the run files from BaseSpace using basemount available in hardac-xfer.genome.duke.edu and using the command-line tool bcl2fastq (module load bcl2fastq will provide this command). You will need to create a mount point for basemount:
```
$ basemount --config Mitchell.MiSeq /path/to/tmp_mount_point
$ cp -r /path/to/tmp_mount_point/Runs/KS79 /path/to/copied/data/
```
Once the run is accesible, you can unmount the BaseMount access point:

`$ basemount --unmount /path/to/tmp_mount_point`

Now, you will need to delete the Ns from the UMI index column of the SampleSheet.csv for the next step. otherwise bcl2fastq will not work (this is why demultiplexing in BaseSpace does not work). In other words, the SampleSheet.csv should only specify the barcode (for example, if columns index_2 for i7 has the barcodes, index_1 for i5 must be empty).

```
[Header],,,,,,,,,
IEMFileVersion,4,,,,,,,,
Investigator Name,Keith,,,,,,,,
Experiment Name,KS79,,,,,,,,
Date,28-Jun-19,,,,,,,,
Workflow,GenerateFASTQ,,,,,,,,
Application,FASTQ Only,,,,,,,,
Assay,STARR-seq,,,,,,,,
Description,,,,,,,,,
Chemistry,Amplicon,,,,,,,,
PhiXPercent,5,,,,,,,,
,,,,,,,,,
[Reads],,,,,,,,,
26,,,,,,,,,
26,,,,,,,,,
,,,,,,,,,
[Data],,,,,,,,,
Sample_ID,Sample_Name,Sample_Plate,Sample_Well,I7_Index_ID,index,I5_Index_ID,index2,Sample_Project,Description
LS_Input_SSORI_1,LS_Input_SSORI_1,,,,,i5_7,ACATAGCG,,
LS_Input_SSORI_2,LS_Input_SSORI_2,,,,,i5_8,GTGCGATA,,
LS_Input_SSORI_3,LS_Input_SSORI_3,,,,,i5_9,CCAACAGA,,
LS_Input_SSORI_4,LS_Input_SSORI_4,,,,,i5_10,TTGGTGAG,,
LS_Input_SSORI_5,LS_Input_SSORI_5,,,,,i5_1,AGCGCTAG,,
LS_Input_SSORI_6,LS_Input_SSORI_6,,,,,i5_2,GATATCGA,,
LS_Input_SSORI_7,LS_Input_SSORI_7,,,,,i5_3,CGCAGACG,,
LS_Input_SSORI_8,LS_Input_SSORI_8,,,,,i5_4,TATGAGTA,,
```
Modify the file RunInfo.xml under <PROJECT_NAME>/Files/RunInfo.xml, adding the number of bases in the UMI to the cycles of the read adjacent to the UMI (read1 in this example). Remove the unused index. 

```
<?xml version="1.0"?>
<RunInfo xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" Version="2">
  <Run Id="190628_M03884_0349_000000000-CFG3N" Number="349">
    <Flowcell>000000000-CFG3N</Flowcell>
    <Instrument>M03884</Instrument>
    <Date>190628</Date>
    <Reads>
      <Read NumCycles="32" Number="1" IsIndexedRead="N" />
      <Read NumCycles="8" Number="3" IsIndexedRead="Y" />
      <Read NumCycles="26" Number="4" IsIndexedRead="N" />
    </Reads>
    <FlowcellLayout LaneCount="1" SurfaceCount="2" SwathCount="1" TileCount="14" />
  </Run>
</RunInfo>
```

Then, run bcl2fastq with the modified SampleSheet.csv:

```
$ bcl2fastq \
    --create-fastq-for-index-reads \
    --use-bases-mask y32,i8,y26 \
    -R /path/to/run/Files \
    -p 1 \
    --output-dir /path/to/output \
    --sample-sheet SampleSheet.no_ns.csv
```

Finally, we need to decompose the file containing reads for R1+UMI in two separate files (using awk in the command line)

```
# Break R1 reads in 2 files, adjust substr indices accordingly
for ii in *R1*fastq.gz;
do
    gzip -dc ${ii} | awk 'NR%2==0{print substr($1, 1, 26)}NR%2!=0{print}' | gzip -c > ${ii/_R1_/_read1_}
    gzip -dc ${ii} | awk 'NR%2==0{print substr($1, 27, 32)}NR%2!=0{print}' | gzip -c > ${ii/_R1_/_UMI_}
done

# Rename read1
for ii in *read1*fastq.gz;
do
    mv ${ii} ${ii/_read1_/_R1_}
done
```

If you chose solution #1, there will be files for the index as I1 in addition to R1, R2 and the UMI file. However, for solution #2, the following should be noted:
* files with R1 tags will have reads for mate 1
* files with R2 tags will have the UMIs
* files with R3 tags will have reads for mate 2
* files with I1 tags will have the barcodes
 




