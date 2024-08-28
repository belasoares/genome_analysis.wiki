## Project plan

### Aim of the project
The paper that I'm working with is "Systems biology of industrial oxytetracycline 
production in _Streptomyces rimosus_: the secrets  of a mutagenized hyperproducer" (https://doi.org/10.1186/s12934-023-02215-x). The main aim of their study was to compare the production of oxytetracycline between the wild-type strain _Streptomyces rimosus_ ATCC 10970 (R7) and the mutant hyperproducing strain _S. rimosus_ HP126 in a multiomics analysis. They also compared the wild-type strain to a novel chassis strain HP126 ∆v3 (DV3) that they created, which showed an enhanced production of the antibiotic bhimamycin.

For this project, the goal is to - in a similar manner - perform transcriptomics and differential expression analyses of the R7 and HP126 strains. Before proceeding with the analyses, de novo assembly of the long reads and polishing with the short reads should be achieved. The function of each coding sequence is intended to be identified and directly traced back to the results that will be obtained from the transcriptomics.

### Data analysis
Initially, a trimming our raw data should be performed to filter out bases with low sequencing quality and to improve the output we get from the read mapping, which is done using a tool that align the reads on a reference genome. The quality of the data should be checked before and after performing the read trimming. Our data contains long DNA reads from Nanopore and short DNA reads from Illumina MiSeq. The RNA reads were generated from Illumina NextSeq. After trimming the DNA data from Illumina with Trimmomatic (including quality control with FastQC before and after trimming), the assembly will be done on the NanoPore data using FLYE. Trimmomatic has an estimated running time of < 5 min/sample (2 cores), FastQC ~ 15 min and FLYE 2 h (2 cores), which is achievable during at least one lab session. Since NanoPore has a higher error rate, a polishing step will be ran with Pilon (< 5 min (2 cores)) using the short reads from Illumina and long reads from NanoPore. The FLYE-assembled NanoPore will then be corrected with the polished data. Evaluating the final assembly can be done with QUAST (< 1 min (2 cores)) or MUMmerplot (< 1 min (2 cores)). To structurally and functionally annotate the genes that the assembled genomes may encode, the software pipeline Prokka is to be used (< 10 min (2 cores)). 

The mapping of the RNA reads will be done with the package BWA, which includes the following steps: genome indexing (< 1 min (2 cores)), DNA paired-ends reads (< 10 min (2 cores)) and RNA paired-end reads (< 15 min/sample (2 cores)). Lastly, the differential expression analysis can be initiated. First, the RNA reads mapped against each gene has to be counted using featureCounts (< 5 min/sample (2 cores)) or HTSeq (< ~30 min/sampe (2 cores)). In R, the package DESeq2 will be used to perform the differential expression analysis which estimates the variance-mean dependence under different conditions. A statistical test (included in the R package?) will be done to see if there is a significant difference in the expression between the wild-type and mutant strain. At any point during the analysis, synteny comparison with the wild-type genome can be achieved with BLAST (< 1 min (2 cores)). A visual comparison of the relevant genes can be done with a volcano plot or heatmap. If more time is given, refinement of the assembly and annotation is encouraged as well as an analysis of the metabolism involved in oxytetracycline biosynthesis.

### Time frame
The quality control and trimming was achieved in one day during the first mandatory lab session, where the most time-consuming process was submitting a successful batch script to SLURM. The jobs took, as expected, just a few minutes for FastQC and ~30 min for Trimmomatic (I performed these steps on R7, HP126 and DV3 by mistake). DNA assembly with FLYE and polishing with Pilon should be done in the next lab session (12/04). If there is enough time, evaluation with QUAST or MUMmerplot and annotation with Prokka can be performed during the same lab session or during the next (16/04). In this lab session, time should also be dedicated to update the wiki in Github and revising what has been done so far to prepare for the upcoming seminar (18/04). On 18/04, there is another lab session where I would continue from where I last ended and eventually start with the differential expression analysis. I assume that the mapping with BWA might take some time to figure out and run, so I will take my time for this step given that I also managed to finish the last part of the DNA assembly. On 23/04, I would like to start with the DESeq2 analysis in R and either finish it the same day or continue with it on the next lab session on 25/04. Depending on how far I have come, I want to finalize the differential expression analysis, perform synteny comparison with BLAST and evaluate my results to see if they fulfill the expectations of my hypothesis. If everything goes well, I want to perform the extra analyses on the next lab sessions. In the "worst case" scenario where the results might look bad or not live up to my hypothesis, I will at least have the next lab sessions to go back for troubleshooting and redoing the analyses. 

### Data management
The data that I will be handling is long- and short reads of DNA (from NanoPore and Illumina MiSeq, respectively) and RNA-seq from Illumina NextSeq. I'm planning to follow a similar data management as the one provided in the Student manual and create separate folders for each analysis step. Within each analysis step (such as preprocessing and assembly), I will also include subfolders that are based on the softwares that will be used and contain their results. A separate folder for the code that has been used in each analysis (most of them will probably be batch scripts in my case) will be made as well as a folder for the different types of data used (raw data, trimmed data and metadata). The metadata will be obtained from the published paper and stored in a spreadsheet, containing information about which strain belongs to which SRA accession, what type of tissue they originate from and during which stage, sequencing method etc. 

### Hypotheses
I expect to obtain a significant difference from the statistical test, possibly due to the mutant strain experiencing a higher rate of expression than the wild-type strain. The expressions should differ the most among the genes that are responsible for the production of oxytetracycline. We should also be able to observe duplication of chromosomal regions and genomic rearrangements such as deletions and inversions.

## Results

### Quality control of DNA-seq
_2024-04-07_
Quality control of the raw DNA data from Illumina was performed with FastQC. The DNA data were sequenced from three different samples of the HP126 and R7 strains each (A, B and C). As expected, the quality dropped towards the 3' ends for all of the sequenced strains. However, the reverse reads had slightly worse results than the forward reads. Below, images of the quality statistics plots from the FastQC report of sample A (HP126) is shown here as an example:

![FastQC_A_forward](https://github.com/user-attachments/assets/ee576744-5b4b-489b-9e62-379874748a12)
_Figure 1._ Quality assessment of the DNA forward reads from sample A. **(A)** Quality scores (Phred score) across all bases of the reads. The upper and lower whiskers represent the 90% and 10% points and the blue line indicates mean value. **(B)** Quality score distribution over all sequences, where the curve represents the average quality per read. **(C)** Sequence content across all bases of the reads. **(D)** GC distribution over all sequences, where the red curve represents GC count per read and the blue curve represents the theoretical distribution. 

The plot in (A) shows that most of the quality scores fall between 38 and 20 with just a very few below 20. This indicates that the reads are of high quality. (B) also shows us that the average quality per read is high. In (C), the nucleotide distribution is steady across the plot. The last plot in (D) has only a slightly skewed GC counts per read. 

![FastQC_A_reverse](https://github.com/user-attachments/assets/40201eac-500d-443f-995e-9b529eef7742)
_Figure 2._ Quality assessment of the RNA reverse reads from sample A.

In (A), we can see that the quality scores drop a lot more below 20 towards the 3' end. The rest of the plots in (B), (C) and (D) are similar to the plots in Figure 1 for the forward reads, and are overall of high quality. Since a lot more reads had a quality score below 20, these reads would need to be filtered out before including them in the genome assembly.

### Trimming and QC of DNA-seq
_2024-04-08_
Trimmomatic was used to trim the lower quality ends of the reads. The Phred quality score threshold (Q-score) was set to Q20, which is the standard 
acceptable minimum quality. The arguments LEADING and TRAILING was therefore set to 20, where the former removes low quality bases from the beginning and the latter removes low quality bases from the end. SLIDINGWINDOW:<windowSize>:<requiredQuality> cuts the average quality that is within a specific window, which was set to 4:20. The <windowSize> is the number of bases that the trimming should average across and 4 seemed like a reasonable number, as it should not be too high so we can actually manage to remove the very few reads that are of low quality. MINLEN was set to 100, as we want the minimum length of the reads to allow for more overlap between sequences and increase contiguity in our future assembly. FastQC was performed once again of the trimmed DNA data. The lowest quality score of the HP126 data was at Q22 for the forward paired read and ~Q20 for the reverse paired read (with outliers ranging to Q19). For R7, the lowest score was at ~24Q for the forward paired read and ~20Q for the reverse paired read (ranging to Q19).

### NanoPore assembly
_2024-04-12_
De novo assembly of the NanoPore DNA data was performed with Flye. The argument --nano-raw was used with our raw nanopore data, which was already provided in the project folder.

### Pilon
_2024-04-24_
Alignment of the raw DNA reads from Illumina to the Flye assembly was performed with bwa, of which the output alignment was used as an input for Pilon together with the Flye assembly. First, the assembled NanoPore genome was indexed and aligned against the DNA Illumina reads with the high-performance BWA-mem algorithm which has a requirement of sequence reads ranging from 70-100 bp. Then, the alignment was sorted and converted to bam. In Pilon, the --genome argument took the NanoPore assembly, -bam took the alignment and --output created the final improved assembly. This was therefore done as a part of the improvement of the NanoPore assembly, through correction with the high-quality reads from Illumina. 

### QUAST
_2024-05-02_
The evaluation of the polished HP126 assembly was done with QUAST. The -r argument took the reference genome file, which was provided in the project folder and the --large argument was also added for the inclusion of optimal parameters when analyzing larger genomes. Not sure if this parameter was actually needed in our case, as I later realized it is usually used for eukaryotes. Some important metrics from the summary report:
* Total number of bases in the assembly: **8772161**
* Total number of contigs in the assembly: **4**
* Length of the largest contig: **6996127**
* Reference length: **9619655**
* GC (%): **72.00**
* Reference GC: **71.93**
* Genome fraction (%): **90.953**
* Largest alignment: **6996127**
* N50: **6996127**
* L50: **1**
* Misassemblies: **0**
* Mismatches per 100 kbp: **0.18**
* Indels per 100 kpb: **1.93**

Within all the size categories between >= 0 bp and >= 50000 bp, there are 4 contigs that make up the entire assembly which suggests high contiguity. The largest contig is 6,996,127 bp, making up a large part of the genome which is in line with the assembly having a high contiguity and possibly also being of good quality. The assembly length (8,772,161 bp) is close to the reference length (9,619,655 bp) and hopefully managed to capture the most relevant parts of the genome, where ~91% of the reference genome is covered by the assembly. The N50 statistics represents the sequence length of the shortest contig that, along with other contigs, covers 50% of the total assembly length. In this case, N50 is represented by the largest contig 699,612,7 which indicates that this particular contig contains at least 50% of the total assembly length. L50 also confirms that one single contig managed to reach the N50 threshold. The largest alignment covers 6,996,127 bp and matches the largest contig, indicating a close similarity to the reference genome. No misassemblies were reported and the mismatches per 100 kpb also shows a low value of 0.18. The latter metric does not distinguish between SNPs and single-nucleotide errors that may have occurred from the reads or the assembly algorithm, but since the value is so low I assume it is negligible and wont have a significant impact on the accuracy. The indels per 100 kpb represent the average number of single nucleotide insertions or deletions and showed a relatively low value of 1.93. If this metric represent the actual number of indels that have occurred in the HP126 strain (and not the difference between the assembly and the reference genome), then it could be an expected value as there are 13 known deletions or insertions in the intergenic region according to the study (Beganovic _et al._ 2023). As suggested by these metrics, the assembly of the HP126 strain seems to be of an overall high quality. The assembly is representative of the reference genome and is highly contiguous, with only minimal errors or regions that might not have been completely captured. 

### Prokka
_2024-05-15_
The annotation of the HP126 genome assembly was performed with Prokka. The --prefix argument allows you to add a filename output prefix, --genus allows you to add the genus, --species the species name, --strain the strain name (HP126) and --usegenus to use genus-specific BLAST databases. Statistics related to the annotated features from HP126.txt (output file):
* organism: **Streptomyces rimosus HP126**
* contigs: **4** 
* bases: **8772161**
* CDS: **7640**
* rRNA: **21**
* tRNA: **90**
* tmRNA: **1**

I compared the annotations from my genome assembly with the reference genome provided in the project folder. The GFF file for the reference genome was obtained here: https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/024/218/735/GCA_024218735.1_ASM2421873v1/. The fasta files of the genomes were visualized together with their corresponding GFF file in Artemis. A total of 8247 CDS have been identified in the reference genome, while only 7640 CDS were captured in my genome assembly. This was already expected since my genome assembly were of smaller length than the reference genome, which was discovered with QUAST as mentioned before. Whether the particular CDS that were captured actually contain most of the important genes that are involved in the hyperproduction of oxytetracycline, remains unclear until we perform the differential expression analysis. 

### Quality control of RNA-seq
_2024-05-15_
Quality control of the raw RNA data from Illumina was performed with FastQC. The overall quality of the reads were not perfect, but adequate to proceed with for the next analysis step. The RNA data were sequenced from three different samples of HP126 and R7 each (A, B and C). The reads from HP126 looked quite similar except for B and A where the quality dropped below a Phred score of 20 towards the 3' end of the reverse reads. For R7, the forward reads of all samples had satisfactory Phred scores except for the reverse reads where the quality also dropped below 20 towards the 3' end. Below, images of the quality statistics plots from the FastQC report of sample B (HP126) is shown here as an example:

![FastQC_B_forward](https://github.com/belasoares/genome_analysis/assets/165164158/ee12901a-1328-44d5-b43a-92f75a2b4d80)
_Figure 3_. Quality assessment of the RNA forward reads from sample B. **(A)** Quality scores across all bases of the reads. The upper and lower whiskers represent the 90% and 10% points and the blue line indicates mean value. **(B)** Quality score distribution over all sequences (Phred score), where the curve represents the average quality per read. **(C)** Sequence content across all bases of the reads. **(D)** GC distribution over all sequences, where the red curve represents GC count per read and the blue curve represents the theoretical distribution. 

The plot in (A) shows that the mean quality score falls between 32 and 36, which indicates that the reads are of high quality. (B) also shows us that the average quality per read is high. In (C), however, the nucleotide distribution is not steady across the plot. In (D), we can see that the GC counts per read is a bit skewed. Whether these observations are due to biological reasons or technical errors, is not something I can draw conclusions about due to limited knowledge. These reads will therefore not be pre-processed as the quality scores are high enough.

![FastQC_B_reverse](https://github.com/belasoares/genome_analysis/assets/165164158/5700d55f-0847-45bd-bd91-e583114fb03e)
_Figure 4_. Quality assessment of the RNA reverse reads from sample B.

In (A), we can see that the mean quality score drops below 20 towards the 3' end. The GC counts per read (D) is even more skewed than the forward reads. Results that look more like this would probably need to be pre-processed before proceeding with the next analysis step. Since the RNA mapping is supposed to be done with raw RNA reads, I will skip this step.

### RNA mapping
_2024-08-25_
The raw RNA reads were mapped against a reference genome, which was the HP126 assembly in my case. First, the reference genome has to be indexed. The reads can then be mapped against the reference genome using the BWA-mem algorithm. The sequence lengths of the RNA reads are between 25-75, where a majority of them range between around 70-76 bp according to the Sequence Length Distribution graph from the FastQC report. This was the case for all of the strains. The BWA-mem algorithm is designed for reads ranging from 70, and is generally recommended as it has a better performance than BWA-backtrack. Since most of the reads were of the desired length, it was decided to use BWA-mem in the analysis.

### Read count
_2024_08_25_
The RNA reads mapped against each gene was counted using HTSeq, where the output from the previous analysis step was used as an input. The .gff file from the annotation step includes CDS (coding sequence) and an ID attribute, so the option -t <feature type> was set to CDS and -i <id attribute> was set to ID. The read count was done for each sample in strain HP126 and R7.

### Differential expression analysis
_2024_08_25_
The output from the HTSeq analysis (count data) were .txt files that were downloaded locally and read into R studio. The data was prepared for a differential expression analysis with the package DESeq2. The different conditions were "mutant" and "wildtype", representing HP126 and R7 respectively. A DEseq dataset object was created, using the count data that was merged into a list, column names and the different conditions in the DESeqDataSetFromMatrix function. This object was used as an input for the dds function and the DESeq2 analysis could be performed. A few of the first genes had 0 counts, so the head of the results were printed ordered by the p-value just to get an idea of what some of the most important differences may look like:

![image](https://github.com/user-attachments/assets/fd725df4-43b6-47fb-91c6-10fa2f07a674)

_Figure 5_. 
Output from printing the results using the head function, which returns the six first rows. 

Here, we are mainly interested in the log2FoldChange and pvalue columns. The log2FoldChange estimates the fold change between the two conditions (wildtype and mutant), which is expressed in a log2 scale. If the value is negative, it is an indication that the gene is downregulated in the wildtype compared to the mutant. A positive value is in the same way an indication of an upregulated gene. The pvalue is the p-value from the Wald test, where a low p-value suggests that the observed difference in the gene expression between the wildtype and mutant strain is statistically significant. In other words, it is not likely to occur by random chance. The padj column may also be of importance, as it adjusts the p-value using the Benjamini-Hochberg adjustment which accounts for the fraction of false positives. The genes GHHFKCOO_01809, GHHFKCOO_00460, GHHFKCOO_06668 and GHHFKCOO_02447 have negative values in log2FoldChange with highly significant p-values (below 0.05), meanwhile GHHFKCOO_05033 and GHHFKCOO_05034 have positive values with highly significant p-values. These particular genes may be especially important for the production of oxytetracycline. According to the paper, the oxytetracycline gene cluster was strongly upregulated in the mutant strain HP126 with a fivefold increase on average. 

![Skärmbild 2024-08-28 013437](https://github.com/user-attachments/assets/258c6916-4891-4743-a414-284aab4980a0)

_Figure 6._ Principal component analysis (PCA plot) where PC1 on the X-axis explains 97% of the variance in the dataset, and PC2 on the Y-axis explains 1% of the variance.

The "mutant" and "wildtype" clusters are clearly separated along PC1 in the plot. Since PC1 accounts for the majority of the variance and contributes to this clear distinction between the groups, it also managed to capture the biological explanation for this that we already are aware of. Meaning, this distinction is caused by the difference in gene expression between the two strains which further confirms our hypothesis. 

A volcano plot was also conducted in R to visualize the genes.

![image](https://github.com/user-attachments/assets/fe314f6b-877c-4c8c-81c7-57da8480465e)

_Figure 7._ Volcano plot where the X-axis represents the fold change between two conditions on a log2 scale, and the Y-axis the negative logarithm (base 10) of the p-value from the statistical test. Each data point represents a gene.

At the level where the data points become red or blue represents the significant threshold 0.05, where points that reside higher in the plot are increasingly statistically significant. Those that are to the right of the plot (red) show the genes that are supposedly significantly upregulated in the mutant, and the points to the left of the plot (blue) show the genes that are downregulated. The points that reside the highest in the plot have the lowest p-values and may represent the genes that are the most involved in the the production of oxytetracycline. We are therefore not as interested in the genes that reside in clusters near zero in the plot, even though they may be right above the threshold. In the .gff annotation file obtained from Prokka, the locus tags can be used to identify potential genes and their gene products. For the labelled genes in the volcano plot, this is what were found: 

**GHHFKCOO_01809**: _Gene_ = snpA_1, _Product_ = Extracellular small neutral protease

**GHHFKCOO_00460**: _Product_ = hypothetical protein

**GHHFKCOO_06668**: _Gene_ = snpA_2, _Product_ = Extracellular small neutral protease

**GHHFKCOO_02447**: _Product_ = hypothetical protein

**GHHFKCOO_05033**: _Gene_ = drrB_6, _Product_ = Daunorubicin/doxorubicin resistance ABC transporter permease protein DrrB

**GHHFKCOO_05034**: _Gene_ = drrA_8, _Product_ = Daunorubicin/doxorubicin resistance ATP-binding protein DrrA 

**GHHFKCOO_02447**: _Product_ = hypothetical protein

**GHHFKCOO_02922**: _Product_ = hypothetical protein

**GHHFKCOO_03113**: _Gene_ = bkdA_1, _Product_ = 3-methyl-2-oxobutanoate dehydrogenase subunit alpha

**GHHFKCOO_06645**: _Product_ = hypothetical protein

**GHHFKCOO_02861**: _Product_ = hypothetical protein

The genes snpA_1 and snpA_2 coding for the extreacellular proteases are known to hydrolyze proteins with a preference for Tyr or Phe in the P1' position, according to UniProt. These genes were downregulated in my findings but were not mentioned in the paper. What is mentioned, is that cellular morphology has previously shown to influence oxytetracycline production in S. rimosus. Changes that were related to morphological development, cell wall composition and sporulation was observed in the paper. Whether these extracellular proteases could be involved in these changes remain unclear and would require further analysis and validation. The gene products from drrB_6 and drrA_8 are a part of the ABC transporter complex DrrAB that are involved in daunorubicin and doxorubicin resistance. DrrB is responsible for energy coupling to the transport system and binds ATP or GTP, and DrrA is probably responsible for the translocation of the substrate across the membrane according to UniProt. The genes coding for those are upregulated according to my findings, but are also not mentioned in the paper. The gene product from bkdA_1 is 3-methyl-2-oxobutanoate dehydrogenase subunit alpha, which is a component of the branched-chain alpha-ketoacid dehydrogenase (BCKADH) complex. The complex catalyzes the overall conversion of branched-chain alpha-ketoacids to acyl-CoA and CO2. In Figure 8 from the paper, we can see that Acyl-CoA eventually forms Acetyl-CoA in the catabolic pathway of fatty acids. Acetyl-CoA is one of the precursors to oxytetracycline and this makes our findings related to the bkdA_1 gene relevant. It also makes sense that this gene would be downregulated in the wildtype strain relative to the mutant strain. Otherwise, I would say that the other findings were a bit unclear about their potential involvement in oxytetracycline production. There were also a lot of hypothetical proteins that could possibly also have a meaningful impact on the production or other biological differences that sets these strains apart.
 
### Synteny comparison
_2024_08_26_
Synteny comparison between the mutant assembly (HP126) and the wild-type reference genome (R7) was done using BLAST and visualizing it in Artemis Comparison Tool (ACT). Since I already have a reference genome which was provided in the project folder, I could create my own BLAST database from this reference genome. The command makeblastdb was used to do this and specifying the argument -dbtype nuc with nucl, as we want to compare the nucleotide sequences using nBLAST. Then, nBLAST was run, where the argument -query took my mutant assembly, -db took the reference database and -outfmt took 6 which outputs the results in a tabular format without any comment lines. The output contains information such as query sequence ID, mismatches, E-valie, alignment length etc. After running nBLAST, the output file was used as the comparison file together with the sequence files for the mutant assembly and the reference genome in ACT. 


![image](https://github.com/user-attachments/assets/7398954b-a00d-4ac1-9b47-3e1986c7be97)

_Figure 8._ Visualization of the synteny comparison between the mutant assembly HP126 and the reference genome R7 in ACT. The light red lines indicate synteny between the genomes and the blue lines indicate inversions.

Some synteny can be observed between the genomes, which represent conserved genes between the mutant and the wildtype reference genome. Some regions had higher levels of synteny than others, such as within the bases 112800 - 115200 and 232000 - 244000 which were observed at a close-up, and these genomic regions are usually subjected to selective pressures that preserves vital biological functions. It could be an indication of homology, such as orthologous genes if they are closely related species. The blue lines suggest that there have been genomic rearrangements such as inversions, which is what we expected to observe. According to the paper, the HP126 strain exhibits large genomic rearrangements from duplication and deletion events. The left terminal chromosomal region (550.7 kb) had undergone duplication and inversion at the new right chromosome end. The rearrangements are supposedly due to its natural genetic instability and single nucleotide changes. They have shown to affect the gene expression in HP126 by enhancing it, and most likely contribute to its ability to overproduce. 