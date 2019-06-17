## Cell Ranger

The pipeline is designed to use the single cell output and align the reads, generate feature-barcode matrices and then perform gene expression analysis by clustering.  
 

Along the five piplines avaliable in Cell Ranger, we will be using the following pipelines:  

*   cellranger mkfastq   
	*   Which uses the illumina *bcl2fastq* and correctly demultiplex the 10x genomics samples to FASTQ files.   

*   cellranger count   
	*   This uses the FASTQ files generated from the above, and will align the reads, filter it, and then do the barcode and UMI counting.   
	*   It uses the Cell barcaodes to generated the feature barcode matrics and determine the clusters and then perform gene expression analysis.  
	*   The `count` command will take input from multiple sequencing runs on the same GEM well.   
	*   This also process the *Feature Barcoding* data alongside Gene Expression data.   

  
  
We will be using [Cell Ranger pipeline ](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/what-is-cell-ranger)

**Terminology**  
*   Sample:  
	*   A seupenstion of cells extracted from a single source. eg: blood, liver tissue   
*   Library:  
	*   single sample prepared from 10x barcoded sequencing.  
  

