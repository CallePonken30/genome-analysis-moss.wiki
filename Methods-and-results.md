## Here I will write my methods and results

# Methods & Results

## Quality control (FastQC)

FastQC was used to check the quality of the Illumina reads before and after trimming.  
The raw dataset contained about 21 million reads, with lengths between 30–150 bp and a GC content of ~41%.

After trimming, the number of reads dropped slightly to around 19.9 million, and the shortest reads (<50 bp) were removed. GC content stayed basically the same.

So nothing weird here. Just a small cleanup step, which is what we want.



## Trimming and filtering (Trimmomatic)

Trimmomatic was used to remove low-quality bases and short reads.

You can see from the FastQC comparison that mainly short reads and probably some low-quality ends were removed. The drop in total reads (~1 million) is not huge, so the input data was already pretty good.

Overall, trimming improved read quality without losing too much data.



## Genome assembly (Flye)

Genome assembly was performed using Flye on Nanopore long reads.

The final assembly:
- 48 contigs
- total size ~16.9 Mb
- **N50 ~2.1 Mb**
- largest contig ~3.6 Mb
- mean coverage ~578×

So overall, pretty solid for a chromosome-level subset. Not fully contiguous, but that’s expected.


## Assembly polishing (Pilon)

The assembly was polished using Pilon with Illumina reads mapped back to the genome.

Coverage during polishing was high (~288×), which is good.

A large number of corrections were made:
- many SNPs
- quite a lot of small insertions and deletions

So polishing clearly did something. At the same time, the number of contigs and total size (~17 Mb) stayed basically the same, meaning only the sequence accuracy improved, not the structure.



## Assembly quality evaluation (QUAST and BUSCO)

### QUAST

QUAST was used to compare the assembly before and after polishing.

Results:
- contigs: 48 → 48
- total length: ~16.90 Mb → ~16.93 Mb
- N50: ~2.097 Mb → ~2.102 Mb
- GC: ~42% (stable)

So small improvements.



### BUSCO

BUSCO was run using the *embryophyta_odb10* dataset.

Results:
- Complete: ~9.4%
- Missing: ~90%

At first this looks bad, but it actually makes sense.  
This is only chromosome 3, not a full genome, so most conserved genes are simply not present in this dataset.

So the low BUSCO score reflects that the assembly is partial, not that it is low quality.

## Structural annotation (AUGUSTUS vs BRAKER)

Structural annotation was first attempted using BRAKER, but earlier issues related to GeneMark configuration prevented a successful run. As an alternative, AUGUSTUS was initially used to perform ab initio gene prediction on the polished chromosome 3 assembly using the Arabidopsis thaliana model.

AUGUSTUS results:
Predicted genes: ~2700

This is a reasonable number for a single chromosome. However, since AUGUSTUS relies only on sequence information, it does not incorporate RNA-seq evidence. This means that exon–intron structures and gene boundaries are more uncertain, and some predicted genes may not reflect true transcriptional units.

After resolving the configuration issues, BRAKER3 was successfully run using RNA-seq data as extrinsic evidence. This allowed gene prediction to be guided by actual transcriptional signals.

BRAKER results:
Predicted genes: ~3400
Predicted transcripts: ~4000

Compared to AUGUSTUS, BRAKER produced slightly more genes and a higher number of transcripts, reflecting alternative splicing and more detailed gene structures. Importantly, BRAKER predictions include exon–intron boundaries supported by RNA-seq alignments, which improves biological accuracy.

A clear difference between the methods was also observed during read assignment. Using AUGUSTUS annotation, only ~3% of RNA-seq reads could be assigned to genes, whereas BRAKER annotation increased this to ~6–7%. This indicates that BRAKER gene models better match the actual transcriptional landscape.

Overall, BRAKER provides a more reliable and biologically relevant annotation compared to AUGUSTUS.

## Functional annotation (HMMER)

Functional annotation was performed using HMMER (hmmscan) against the Pfam database (version 35.0). InterProScan was not available on UPPMAX, so HMMER was used as an alternative to identify conserved protein domains.
Gene prediction was first carried out using AUGUSTUS. In addition to the initial AUGUSTUS run that generated gene models (GFF), a second run was performed with protein output enabled in order to extract predicted protein sequences. These protein sequences were then used as input for the HMMER analysis.

A total of ~11,800 domain matches were identified across the predicted protein set. Approximately 1699 out of 2653 proteins (~64%) contained at least one recognizable domain.

The most common domains included leucine-rich repeats (LRR), pentatricopeptide repeats (PPR), WD40 repeats, and zinc-finger domains, which are associated with protein–protein interactions and gene regulation.
These results indicate that a substantial fraction of the predicted gene models could be functionally annotated.

Approximately 5600 domain matches had E-values below 1e-5, indicating a large number of highly confident annotations. The presence of well-characterized domains such as HSP70, lipoxygenases, and glucan synthases further supports the biological validity of the predicted gene models.

## Differential expression analysis (DESeq2)

Differential expression analysis was performed using DESeq2 on RNA-seq data from control and heat-treated samples. Gene counts were generated using featureCounts based on BRAKER annotation.
After filtering low-count genes, 669 genes were included in the analysis.

Results:
Significant genes (padj < 0.05): 220

This corresponds to roughly one third of the analyzed genes showing differential expression. Several genes showed strong changes in expression, with log2 fold changes above ±3, indicating a clear transcriptional response to heat stress.

Using BRAKER-based annotation improved the quality of the expression analysis compared to AUGUSTUS, as more reads could be assigned to genes. This leads to more reliable quantification and increases confidence in the detected differentially expressed genes.

Overall, the results are consistent with expectations, as heat stress is known to induce large-scale transcriptional changes, particularly in genes related to stress response, protein folding, and signaling.

