## Cell Ranger DNA  

This is a pipeline which will process the Chromium Single Cell DNA sequencing to align, identify copy number variation (CNV), and heterogeneity on the different cells.  

Along the five piplines avaliable in Cell Ranger, we will be using the following pipelines:  

*   cellranger-dna mkfastq   
	*   Which uses the illumina *bcl2fastq* and correctly demultiplex the 10x genomics samples to FASTQ files.   
  
  
**Terminology**  
*   Sample:  
	*   A seupenstion of cells extracted from a single source. eg: blood, liver tissue   
*   Library:  
	*   single sample prepared from 10x barcoded sequencing.  
  

