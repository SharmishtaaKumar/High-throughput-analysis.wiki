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
