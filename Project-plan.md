## Project plan

### Aim of the project
The paper that I'm working with is "Systems biology of industrial oxytetracycline 
production in _Streptomyces rimosus_: the secrets  of a mutagenized hyperproducer" (https://doi.org/10.1186/s12934-023-02215-x). The main aim of their study was to compare the production of oxytetracycline between the wild-type strain _Streptomyces rimosus_ ATCC 10970 (R7) and the mutant hyperproducing strain _S. rimosus_ HP126 in a multiomics analysis. They also compared the wild-type strain to a novel chassis strain HP126 ∆v3 (DV3) that they created, which showed an enhanced production of the antibiotic bhimamycin.

For this project, the goal is to - in a similar manner - perform transcriptomics and differential expression analyses of the R7 and HP126 strains. Before proceeding with the analyses, de novo assembly of the long reads and polishing with the short reads should be achieved. The function of each coding sequence is intended to be identified and directly traced back to the results that will be obtained from the transcriptomics.

### Data analysis

Initially, a trimming our raw data should be performed to filter out bases with low sequencing quality and to improve the output we get from the read mapping, which is done using a tool that align the reads on a reference genome. The quality of the data should be checked before and after performing the read trimming. Our data contains long DNA reads from Nanopore and short DNA reads from Illumina MiSeq. The RNA reads were generated from Illumina NextSeq. After trimming the DNA data from Illumina with Trimmomatic (including quality control with FastQC before and after trimming), the assembly will be done on the NanoPore data using FLYE. Trimmomatic has an estimated running time of < 5 min/sample (2 cores), FastQC ~ 15 min and FLYE 2 h (2 cores), which is achievable during at least one lab session. Since NanoPore has a higher error rate, a polishing step will be ran with Pilon (< 5 min (2 cores)) using the short reads from Illumina and long reads from NanoPore. The FLYE-assembled NanoPore will then be corrected with the polished data. Evaluating the final assembly can be done with QUAST (< 1 min (2 cores)) or MUMmerplot (< 1 min (2 cores)). To structurally and functionally annotate the genes that the assembled genomes may encode, the software pipeline Prokka is to be used (< 10 min (2 cores)). 

The mapping of the RNA reads will be done with the package BWA, which includes the following steps: genome indexing (< 1 min (2 cores)), DNA paired-ends reads (< 10 min (2 cores)) and RNA paired-end reads (< 15 min/sample (2 cores)). Lastly, the differential expression analysis can be initiated. First, the RNA reads mapped against each gene has to be counted using featureCounts (< 5 min/sample (2 cores)) or HTSeq (< 10 min (1 core)). In R, the package DESeq2 will be used to perform the differential expression analysis which estimates the variance-mean dependence under different conditions. A statistical test (included in the R package?) will be done to see if there is a significant difference in the expression between the wild-type and mutant strain. At any point during the analysis, synteny comparison with the wild-type genome can be achieved with BLAST (< 1 min (2 cores)). A visual comparison of the relevant genes can be done with a volcano plot or heatmap. If more time is given, refinement of the assembly and annotation is encouraged as well as an analysis of the metabolism involved in oxytetracycline biosynthesis.

### Time frame


### Data management

### Hypotheses

I expect to obtain a significant difference from the statistical test, possibly due to the mutant strain experiencing a higher rate of expression than the wild-type strain. The expressions should differ the most among the genes that are responsible for the production of oxytetracycline. We should also be able to observe duplication of chromosomal regions and genomic rearrangements such as deletions and inversions.

## Results

### Quality control
_2024-04-07_

### Trimming and QC
_2024-04-08_