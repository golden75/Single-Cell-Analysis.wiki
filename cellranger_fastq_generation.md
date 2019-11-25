## FASTQ File Generation Using Cellranger mkfastq   
  
First step of the workflow is to demultiplexing the sequencer files which are called BCL files (basecall files).   
In here it will create *fastq* files for each of the flowcells. During the run it will be using Illumina `bcl2fastq` program to do the conversion.  
  
*   This will recongnize the well (A1) in the samplesheet as SI-GA-A1, and merge the sequences with the four oligos (GGTTTACT, CTAAACGG, TCGGCGTC, AACCGTAA) into fastq files.  
  
In this run, I have two 10x libraries, which each was created using a individual chip channel. This was then multiplexed into a single flowcell, which after sequencing will give the BCL files.   
Then using the `mkfastq` pipeline, it will be seperated into each individula library of FASTQ files.   

Also you can have a one 10x library run on two flowcells which generates seperate BCL files. Which then can run on the `mkfastq` seperately to generate the FASTQ files and then can be combined during the rest of the pipeline.  
 
   
**cellranger mkfastq** command options   
```Usage:
    cellranger mkfastq --run=PATH [options]   

Arguments:
    run                     Path of Illumina BCL run folder.

Options:
# Sample Sheet
    --id=NAME               Name of the folder created by mkfastq.  If not
                            supplied, will default to the name of the flowcell
                            referred to by the --run argument.
    --csv=PATH
    --simple-csv=PATH       Path to a simple CSV with lane, sample and index
                                columns, which describe the way to demultiplex
                                the flowcell. The index column should contain a
                                10x sample set name (e.g., SI-GA-A12)

# bcl2fastq Pass-Through
    --delete-undetermined   Delete the Undetermined FASTQ files left by
                                bcl2fastq.  Useful if your sample sheet is only
                                expected to match a subset of the flowcell.
    --output-dir=PATH       Same as in bcl2fastq. Folder where FASTQs, reports
                                and stats will be generated.
    --project=NAME          Custom project name, to override the samplesheet or
                                to use in conjunction with the --csv argument.

# Martian Runtime
    --jobmode=MODE      Job manager to use. Valid options:
                            local (default), sge, lsf, or a .template file
    --localcores=NUM    Set max cores the pipeline may request at one time.
                            Only applies when --jobmode=local.
    --localmem=NUM      Set max GB the pipeline may request at one time.
                            Only applies when --jobmode=local.
    --mempercore=NUM    Set max GB each job may use at one time.
                            Only applies in cluster jobmodes.

```  


In this current run, the once the single-cell taging had been done, the Illumina sequencing was done using Next-Seq System, which had 4 lanes.  
So the two samples (ISC, organoid) were mutiplexed (mixed and put into the each of the lanes), to be sequenced.  Where the two sampes had the following index-id:  
```
ISC        SI-GA-G1
organoid   SI-GA-H1
```  
To summerize the run, all 4 lanes had the above two samples, sequenced. 

Now for a `cellranger mkfastq ` run a csv samplesheet is needed.  It should contain Lane, Sample and Index columns.  
```
Lane,Sample,Index
1,ISC,SI-GA-G1
2,ISC,SI-GA-G1
3,ISC,SI-GA-G1
4,ISC,SI-GA-G1
1,organoid,SI-GA-H1
2,organoid,SI-GA-H1
3,organoid,SI-GA-H1
4,organoid,SI-GA-H1
```   
**Lane** :  lanes of the flowcell to process.  
**Sample**   : Sample name, this will be the prefix to all ghe generated FASTQ, and will corresponds to the ``--sample`` arguemnt inall down stream analysis.  
**index**: 10x sample index set that was used in the library construction. eg: SI-GA-G1   
  
  
### cellranger mkfastq command   
```bash
#!/bin/bash
#SBATCH --job-name=cellranger_mkfastq
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 8
#SBATCH --mem=40G
#SBATCH --partition=general
#SBATCH --qos=general
#SBATCH --mail-type=ALL
#SBATCH --mail-user=
#SBATCH -o %x_%A.out
#SBATCH -e %x_%A.err

hostname

module load bcl2fastq/2.20
module load cellranger/2.1.1

cellranger mkfastq --id=sample1 \
        --run=../Files \
        --csv=cellranger_sample1.csv \
        --output-dir=FASTQ_OUTS \
        --localcores=8 \
        --localmem=40
```  

This will produce the output files in:  
```
FASTQ_OUTS/HWC3FBGX9/
├── ISC
│   ├── ISC_S1_L001_I1_001.fastq.gz
│   ├── ISC_S1_L001_R1_001.fastq.gz
│   ├── ISC_S1_L001_R2_001.fastq.gz
│   ├── ISC_S1_L002_I1_001.fastq.gz
│   ├── ISC_S1_L002_R1_001.fastq.gz
│   ├── ISC_S1_L002_R2_001.fastq.gz
│   ├── ISC_S1_L003_I1_001.fastq.gz
│   ├── ISC_S1_L003_R1_001.fastq.gz
│   ├── ISC_S1_L003_R2_001.fastq.gz
│   ├── ISC_S1_L004_I1_001.fastq.gz
│   ├── ISC_S1_L004_R1_001.fastq.gz
│   └── ISC_S1_L004_R2_001.fastq.gz
└── organoid
    ├── organoid_S2_L001_I1_001.fastq.gz
    ├── organoid_S2_L001_R1_001.fastq.gz
    ├── organoid_S2_L001_R2_001.fastq.gz
    ├── organoid_S2_L002_I1_001.fastq.gz
    ├── organoid_S2_L002_R1_001.fastq.gz
    ├── organoid_S2_L002_R2_001.fastq.gz
    ├── organoid_S2_L003_I1_001.fastq.gz
    ├── organoid_S2_L003_R1_001.fastq.gz
    ├── organoid_S2_L003_R2_001.fastq.gz
    ├── organoid_S2_L004_I1_001.fastq.gz
    ├── organoid_S2_L004_R1_001.fastq.gz
    └── organoid_S2_L004_R2_001.fastq.gz
```  


