## Overview
Here I will document every time I work on the project :)  

### 2026-03-31
Today I started my Wiki, and wrote the first daily log ;). I also created the basic structure of my project directory with analysis data docs figures and my README and gitignore. Some of these steps were prepared on an earlier day before I created my daily log. I also worked on and completed my project plan. 
I linked the whole genome sequence files from the project to my data/raw_data directory (files: CRR809859_f1.fq.gz  CRR809859_r2.fq.gz). Then I started to preprocess the raw data with FastQC allocating 2 cores and 1 hour. I did the same with the chr 3 data, but for 2 hours which was too long.

I encountered no problems.

The next steps are that I have to clean up my project plan more and dive deeper into this project. I also have to do further steps in the genome project. I will also do the trimming and next steps in the preprocessing.

### 2026-04-07
Hello :) Today I continued working on the preprocessing and did the next step of the project. I first completed the trimming of the chr3 Illumina reads using Trimmomatic and verified the results with FastQC. The trimmed reads looked good and no issues were detected.

I then started working on the genome assembly using Flye with the Nanopore reads (chr 3). Initially, I encountered several issues where the job either failed early or was killed during execution. I increased the resources significantly and reran the job using 64 GB of memory and a longer time limit (12 hours).

With these updated settings, the assembly job was successfully submitted and is currently running overnight.

No major issues remain at this stage, but I need to take resources more into account.

### 2026-04-08
I checked the Assembly and it ran and looks good :) I began doing the code for polishing using Pilon and submitted it on 4 cores for four hours, but Pelle is having maintenance done so it will begin at 20:00. I updated my GitHub as well.

### 2026-04-12
Today I did Busco and Quast.


First, I ran QUAST to compare the original assembly with the polished one. The results showed that the number of contigs stayed the same (48), which is good since polishing should not change the structure. There was a small increase in total length (~16.90 Mb → ~16.93 Mb) and a slight improvement in N50 (~2.097 Mb → ~2.102 Mb). GC content stayed basically the same. So overall, small improvements, which is expected after polishing.

After that, I ran BUSCO using the embryophyta_odb10 dataset. The results showed around 9.4% complete BUSCOs and about 90% missing. At first this looked pretty bad, but it actually makes sense because this assembly only represents chromosome 3 and not the full genome. So most conserved genes are simply not present here. However, I got a lot of files...

I also updated my methods and results folder to reflect what I have done so far.

### 2026-04-15

Today I started working on the RNA-seq part.

I linked the transcriptomic reads from the project directory into my own folder structure under data/raw_data/rna/. I separated the control and heat-treated samples.

After that, I mapped the RNA-seq reads to my polished chromosome 3 assembly using HISAT2. Once the reads were aligned, I converted them into sorted BAM files with samtools. In the end, I merged all the samples into one combined BAM file (rna_all.sorted.bam), which I’ll use as input/evidence for BRAKER.

The mapping step worked fine overall, no major issues. The alignment rate was around 9%. Tt makes sense because the reads are from the whole genome and I’m only mapping against chromosome 3.

Next step is to run BRAKER for the genome annotation.

### 2026-04-19

Today I set up and initiated the BRAKER run for structural genome annotation on chromosome 3. I configured the job using 4 CPU cores and 12 hours runtime on UPPMAX.

The job started successfully and entered the GeneMark-ET step, which uses RNA-seq data as evidence for gene prediction. Everything seems to be running as expected so far, and I am monitoring the progress through the BRAKER log file.

The next step will be to let the run finish and then evaluate the predicted gene models.

I attempted to run BRAKER for structural annotation using RNA-seq data as evidence. The job started correctly and reached the GeneMark-ET step, but failed due to a missing GeneMark license on UPPMAX.

### 2026-04-20

After confirming this with the TA (thank you for the help Rustem :)), I switched approach and instead used AUGUSTUS for ab initio gene prediction. I ran AUGUSTUS on the polished chromosome 3 assembly and successfully generated a GFF file with predicted gene models.

The run completed without issues and resulted in around 2700 predicted genes.

### 2026-04-21

Today I worked on functional annotation. Since InterProScan was not available on UPPMAX, I used HMMER with the Pfam database instead.
To be able to run HMMER, I first ran AUGUSTUS again with protein output enabled (unlike the initial run which only produced gene models). I then extracted the predicted protein sequences and used them as input for hmmscan.

The analysis identified over 11,000 domain matches, with around 64% of the proteins containing at least one conserved domain. The most common domains were LRR, PPR, and WD40, which are typical for plant-related genomes.

### 2026-04-22

I performed differential expression analysis using DESeq2. After counting reads with featureCounts, I compared control and heat-treated samples.

A total of 669 genes were analyzed after filtering, and 220 genes were found to be significantly differentially expressed. Several genes showed strong up- and downregulation, indicating a clear response to heat stress.

### 2026-04-24

Today I reran BRAKER after fixing the earlier issues with the species name and existing files. The previous run had stopped because of conflicts in the Augustus config directory, so I cleaned that up and used a new species name. This time the run completed successfully without errors.

The output looks good – I got around 3400 genes and ~4000 transcripts, which is slightly higher than with AUGUSTUS. The gene structures also look more realistic, since BRAKER uses RNA-seq data. Overall, this step improved the quality of the annotation a lot.

### 2026-04-25

AUGUSTUS. The read assignment improved quite a bit (around 6–7% compared to ~3% before), which suggests that the new gene models fit the RNA data better.

I then ran DESeq2 again using the updated counts, which completed quickly and produced the expected output files.
At the same time, I started the eggNOG functional annotation using the BRAKER protein sequences. This step is still running, but so far everything looks normal.

### 2026-04-26

The eggNOG run finished and worked without problems. It annotated about 2050 proteins, which seems reasonable.
After that I checked the results and then linked them to the DESeq2 output. The IDs didn’t match at first (gene vs transcript IDs), so I fixed that by removing the .t1 part.

Then I could match the datasets and got ~1100 annotated hits among the significant genes. From this I identified important genes, especially heat stress related ones like HSPs, chaperones and peroxidases.

So this step made the results more interpretable, since I could connect expression changes to actual biological functions.

### 2026-04-27

I tried to do some extra preprocessing (trimming the whole genome reads), but that didn’t really work out. The files became way too large and slow to handle, so I decided to skip that and just continue with the existing data instead.

After that, I ran GetOrganelle. The pipeline did read recruitment, extension, and then assembly using SPAdes with multiple k-mer sizes. The run finished without crashing, which was good, and it produced output files. However, the log showed that the assembly graph was a bit complicated and couldn’t be fully resolved into a clean circular genome. Instead, it produced two possible scaffold paths.

I then reran the analysis to see if I could improve the result, but the rerun ended up looking almost identical to the first one. The graph was still not fully resolved, and again two scaffold paths were produced.
Both runs gave one scaffold per path, with the same length (~123,717 bp), so even though it’s not perfectly resolved, the result seems stable.

### 2026-05-04

I evaluated the chloroplast assembly using QUAST to check contiguity and completeness statistics. The assembly contained one contig with an N50 equal to the full assembly length and no ambiguous bases (0 Ns), which suggested a near-complete chloroplast genome assembly. The assembly did not appear circular, which was noted for later discussion.

Later during the day I started mapping the original whole-genome Illumina reads back to the chloroplast assembly using Bowtie2 and SAMtools to investigate coverage depth across the genome.

### 2026-05-05

I continued the chloroplast analysis by finishing the coverage mapping and depth calculations. Bowtie2 was used to align the original Illumina reads against the chloroplast assembly and coverage depth was calculated using samtools depth. The average coverage was very high (~15,000x), which is expected for chloroplast genomes because they are present in many copies per cell.

I generated a coverage plot in R to visualize read depth across the chloroplast genome. Coverage was overall relatively uniform, although some variation was observed, possibly corresponding to repeat or inverted repeat regions.

I also uploaded the chloroplast assembly to GeSeq/Chlorobox for annotation and generated an OGDRAW chloroplast genome map. The annotation identified CDS regions, rRNAs and tRNAs. Gene density was compared between the chloroplast assembly and chromosome 3 assembly, showing that the chloroplast genome had much higher gene density due to its compact structure and lower amount of repetitive DNA.

### 2026-05-06

I started the synteny analysis section of Paper II. Downloaded a related moss genome assembly (Ceratodon purpureus) from NCBI and uploaded the genomic FASTA file to UPPMAX. A new analysis directory (analyses/10_synteny) was created for the comparison.

I wrote and submitted a SLURM batch script (code/21_synteny_chr3.sbatch) using minimap2 to compare the polished chromosome 3 assembly against the C. purpureus genome assembly. The output was stored as a .paf alignment file for downstream visualization.

An R script was also included in the workflow to generate a synteny dotplot PDF showing alignment patterns between the assemblies. The purpose of the analysis was to investigate conserved syntenic blocks and overall structural similarity between the moss genomes.

### 2026-05-07

Continued the synteny analysis for Paper II. The minimap2 alignment between the polished chromosome 3 assembly and the *Ceratodon purpureus* genome finished successfully and generated a `.paf` alignment file.

An R script was used to create a synteny dotplot PDF visualizing the alignments between the genomes. The plot showed several conserved alignment blocks, although the alignments were fragmented and distributed across multiple regions instead of forming one continuous diagonal line.

The results suggest partial conservation between the moss genomes together with structural divergence and differences in genome organization. The synteny section and interpretation text for the report were also started.


### 2026-05-11

I continued improving the structural and functional annotation workflow for the chromosome 3 assembly by adding repeat masking before RNA mapping and gene prediction.

First, RepeatMasker was run on the polished chromosome 3 assembly to generate a soft-masked genome assembly (`polished_chr3.fasta.masked`). The purpose was to reduce the influence of repetitive regions during downstream gene prediction.

After repeat masking, a new HISAT2 index was generated from the masked assembly. All RNA-seq samples (control and heat-treated replicates) were then remapped against the masked genome using HISAT2, followed by sorting and indexing with SAMtools. The individual BAM files were merged into a combined RNA alignment file for annotation.

BRAKER3 was rerun using the masked genome assembly together with the masked RNA-seq alignments. The annotation completed successfully and produced improved RNA-supported gene predictions. The final masked BRAKER annotation predicted:

- 3388 genes
- 3945 transcripts/protein sequences

The results were compared with the earlier unmasked BRAKER run:

- Unmasked BRAKER proteins: 3989
- Masked BRAKER proteins: 3945

The relatively small difference suggested that the original annotation was already fairly stable, while repeat masking likely removed some repeat-associated or low-confidence predictions.

Functional annotation was then rerun using eggNOG-mapper on the masked BRAKER protein sequences. The masked annotation produced:

- 2062 annotated protein hits

compared to:

- 2052 annotated hits from the unmasked annotation

This slight increase in successful functional annotations suggested that repeat masking improved the biological specificity of the predicted protein set.

The masked BRAKER and masked eggNOG results were kept as the final annotation workflow for the project.