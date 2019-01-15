**27th November 2018**

We were all assigned our individual project groups, and since we didn’t understand the research goal, we sent a message to the Siddharth. He replied and gave us a workflow to follow which was - 
Since we have raw sequencing data we had to Quality Control(QC). After QC, he told us to do alignment(read mapping), read counting, gene expression normalisation and  differential gene analysis pathway.

The main research idea is to find the which of the genes are contributing to phenotypic expression and if there is a correlation between the gene and the function of the organ. In this case Siddharth has told us to carry out the comparison between the E15.5 and the P29, which are transcriptional data(particularly in organ development) from the mouse embryo at 15.5 weeks and Postnatal 29th week.

**28-29th November**

Reading literature on Quality Control and the various packages available: like FASTQC. (Andrews, Simon. "FastQC: a quality control tool for high throughput sequence data." (2010))
Presentation of the project to fellow peers

**1st-2nd December**

Read the papers - "High-resolution mapping of transcriptional dynamics across tissue development reveals a stable mRNA–tRNA interface"

**3rd December**

Discussed how to proceed next, what steps to do quality control(QC). We decided to use FASTQC, since it gave us further knowledge as to whether we should trim the sequences, demultiplex it or remove adapter sequences.
The results showed that our read quality score was mostly above 20. Obtained results for all 4 samples, with their replicates. Don't seem to have to edit the sequence so far, no trimming, no removal of adapter sequences or demultiplexing.

**4-5th December**

Since we have the processed data for the following from Tophat2 and HTseq-count, we decided to parse and directly do differential analysis using DESeq2. Writing script for the same. 

But Siddharth told us to do read mapping again since Tophat2 is old and there are better faster aligners like HISAT2.

**6th December**Mapping reads to reference genome with HISAT2 (obtaining bam files)

Used the HISAT2 option on galaxy (https://usegalaxy.org/?tool_id=toolshed.g2.bx.psu.edu%2Frepos%2Fiuc%2Fhisat2%2Fhisat2%2F2.1.0%2Bgalaxy3&version=2.1.0%2Bgalaxy3&__identifer=do7f1y782yk )
Uploaded the files on galaxy, each sample had two Fastq files; since paired end. 
For each sample, by select in-built reference genome as Mouse:mus musculus:mm9. I chose mm9 since they used the same as reference in the paper, while using Tophat2.
Selected paired library option, uploaded both the fastq files; corresponding to each sample.
Rest of the parameters were default, execute. The bam and bai files were downloaded and uploaded on uppmax.
Each result can be viewed various platforms; reads obtained were bam files and bai files, visualised them mapped to the reference genome using UCSC browser.


**7th December**
Had the presentation today, presented the results of quality control and Read mapping step we have done so far. Have to do comparison between E15.5 and P29 stage and their results for HISAT2. 

**10th December**
Reading up on the different stages of mouse organ development and how the genes in chromosome 12 are varying in different developmental stages.

**14th December**
We attended the seminar oh how to make a good poster and what needs to be included. Have noted most of the important points to be included.

**5-7th January**
The HTSeq analysis, which Vilde were working on, didn't work cause of the annotation files. Hence we decided to use the already available and processed data given to do further analysis. We got the results from the DEseq, and the differentially up-regulated and down-regulated genes were sorted in postnatal vs embryonic stage. The differential expression analysis provided us with an unbiased set of up regulated and down regulated genes. But they were so many genes significantly expressed (FDR=0.05). Hence we decided to carry out gene set enrichment analysis to get an idea about the processes these genes were involved or the pathways.
Gene set enrichment analysis was also carried out, and we observed that various gene sets were up regulated, down-regulated and non-directional, i.e. all the genes in the set weren't altered in the same way(either up-regulated or down regulated).

**8-9th January**
I started working on designing the poster and also focus on the biological relevance of the differential expression analysis and gene set enrichment analysis. Added the introduction, method and results to the poster. And I submitted it for printing. 


