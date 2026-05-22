# Reflection questions

## 1. How is the quality of your data?

The raw Illumina data has overall good quality. Both R1 and R2 passed most FastQC checks, especially per-base quality, sequence quality and GC content. Around 21 million reads were present in each file, with a GC content of ~41%.

Some warnings appeared for duplication levels and per-base sequence content, but no major failures were detected, so the data was considered reliable for downstream analyses.


## 2. What can generate the “fails” in FastQC that you observe in your data? Can these cause problems later?

There were no major fails, only some warnings. These can be caused by sequencing bias, repetitive regions, or high duplication levels.

Such issues can sometimes affect mapping or expression analysis, but since the overall quality was good, the impact is probably small in this dataset.


## 3. How many reads were discarded after trimming?

Before trimming there were about 20.98 million reads, and after trimming around 19.91 million paired reads remained.

This means that roughly 1.07 million reads (~5%) were removed.


## 4. How can trimming affect future analyses?

Trimming removes low-quality bases and short reads, which usually improves downstream analyses like mapping and assembly.

Since only a small fraction of reads was removed, the effect on coverage is likely minor while the improvement in quality is beneficial.


## 5. How is the quality after trimming?

The quality improved slightly after trimming because low-quality bases and very short reads were removed.

The raw data already had good quality, but trimming helps make the dataset more reliable for downstream analyses.


## 6. What quality thresholds were used and why?

The parameters `SLIDINGWINDOW:4:20` and `MINLEN:50` were used.

This means reads were trimmed if the average quality in a 4-base window dropped below a Phred score of 20, and reads shorter than 50 bp were removed.

A quality score of 20 corresponds to about a 1% error rate and is commonly used in sequencing analyses.


## 7. What information can you get from the assembler output?

The assembler output provides information such as total assembly size, number of contigs, N50 and coverage.

In this project, the assembly was around 16.9 Mb with 48 contigs and an N50 of ~2.1 Mb, which gives an idea of assembly continuity and fragmentation.


## 8. What intermediate steps generate useful assembly information?

Several Flye steps produce useful output. The repeat graph step shows how repetitive regions are handled, while the contigger step generates contigs and assembly statistics.

The polishing step also provides useful information about coverage and corrected sequences.


## 9. How many contigs do you expect and how many did you obtain?

Ideally, a chromosome-scale assembly would contain relatively few contigs, potentially approaching one contig per chromosome.

In this project, 48 contigs were obtained, meaning the assembly is still fragmented. This is expected since only chromosome 3 was assembled.


## 10. Do different assemblers give the same results?

No, different assemblers can produce different results because they use different algorithms and handle repeats/errors differently.

Some assemblers may generate longer contigs, while others produce more fragmented assemblies.


## 11. What are k-mers?

K-mers are short DNA sequences of length *k* used to build assembly graphs.

Small k-mers are more sensitive and work better with lower coverage, but they can create more ambiguity. Large k-mers are more specific and reduce ambiguity, but require higher coverage.

There is therefore a trade-off between sensitivity and accuracy.


## 12. What does read correction do before assembly?

Read correction tries to fix sequencing errors before assembly by comparing overlapping reads and identifying consistent patterns.

This improves read quality and can lead to a more accurate assembly.


## 13. How does your assembly compare to the reference assembly?

The assembly had a total length of ~16.9 Mb, 48 contigs and an N50 of ~2.1 Mb. BUSCO showed low completeness (~9.4% complete BUSCOs).

However, this is expected because only chromosome 3 was assembled rather than the full genome, meaning many BUSCO genes are missing by design.


## 14. Is your assembly better or worse than the public reference?

The public reference genome is likely more complete and continuous because it represents a full genome assembly.

However, the chromosome 3 assembly is still useful for this project since it contains relatively long contigs and a reasonable N50.


## 15. What features are detected by the annotation software?

The software predicts features such as genes, coding sequences and proteins.

In this project, around 3447 genes and 3989 proteins were predicted. Predictions supported by RNA-seq evidence or homology are generally more reliable than unsupported predictions.


## 16. How can you evaluate functional annotation quality?

One way is to check how many genes receive functional assignments.

About 2052 proteins received EggNOG annotations, suggesting that many predicted proteins have biologically meaningful functions. Conserved domains identified by HMMER also support annotation quality.


## 17. How many features were detected and how do they compare to the authors’ results?

Around 3447 genes and 3989 proteins were predicted, with about 2052 functionally annotated proteins.

This is likely fewer than in the published study because only chromosome 3 was analyzed instead of the full genome.


## 18. Why are some proteins annotated as hypothetical proteins?

Many predicted proteins are labeled as hypothetical because they lack strong similarity to characterized proteins in databases.

This is common in de novo genome annotation, especially for less studied organisms. Additional BLAST searches or domain analyses could improve annotation quality.


## 19. What percentage of reads mapped back to the contigs?

The RNA-seq mapping rate was relatively low, around 8–9%.

This is expected because the reads originated from the whole genome, while the reference only included chromosome 3.


## 20. What do coverage differences across the genome mean?

Coverage differences likely reflect differences in gene expression.

Regions with high coverage correspond to highly expressed genes, while regions with low coverage are weakly expressed or not expressed.


## 21. Were there major differences between replicates?

No major differences were observed. Replicates within each condition clustered relatively closely together and had similar BAM file sizes.

This suggests that the data is reasonably reproducible.


## 22. What is the distribution of counts per gene?

Most genes had relatively low counts, while a smaller number of genes showed very high expression.

Out of 3447 genes, around 2335 had at least one read and about 2078 had 10 or more reads. Counts below ~10 are often considered unreliable for expression analysis.


## 23. Why could your expression results differ from the published article?

Differences could come from using only chromosome 3 instead of the full genome, as well as differences in preprocessing, mapping strategy, annotation quality or filtering parameters.

Even small parameter differences can affect which genes become significant.


## 24. How do the samples cluster together?

The PCA plot showed a clear separation between control and heat-treated samples. PC1 explained 69% of the variance, indicating a strong effect of heat treatment on gene expression.

Replicates from the same condition clustered relatively close together, suggesting good consistency.


## 25. How were the differential expression results sorted?

The results were sorted by adjusted p-value (`padj`).

Adjusted p-values account for multiple testing and help identify the most statistically significant genes.


## 26. Is normalization necessary?

Yes, normalization is important in RNA-seq analysis to account for differences in sequencing depth and library size between samples.

DESeq2 performs normalization automatically using size factors.


## 27. How could the statistical power be improved?

Statistical power could be improved by including more biological replicates, increasing sequencing depth and using the full genome instead of only chromosome 3.

Improved annotation quality and better filtering of low-count genes could also help.

# III) Plotting Synteny with a Related Genome

## 1. If two regions share many homologous genes but in different orders, are they syntenic? Why/why not?

Yes, they can still be considered partially syntenic because the regions likely originated from the same ancestral genomic region. However, conserved gene order usually indicates stronger synteny. Differences in gene order can happen due to evolutionary events such as inversions, translocations or rearrangements.

## 2. Why is gene order (and not just sequence similarity) important for identifying evolutionary relationships?

Gene order gives additional information about chromosome organization and genome evolution. Even if genes are similar in sequence, conserved gene order provides stronger evidence that regions are evolutionarily related and inherited from a common ancestor.

## 3. What does it imply if two syntenic blocks are conserved between two distantly related organisms?

It suggests that these genomic regions are evolutionarily important and have remained stable over long evolutionary timescales. Conserved syntenic blocks often indicate functional or structural importance in the genome.

## 4. In your synteny analysis with a related genome, what syntenic blocks did you find? What does it suggest?

Several conserved syntenic blocks were identified between the polished chromosome 3 assembly of *Niphotrichum japonicum* and the related moss *Ceratodon purpureus*. The alignments were fragmented and spread across multiple regions rather than forming one continuous diagonal line. This suggests that some genomic regions are conserved between the species, while other regions have diverged structurally during evolution.

---

# IV) Chloroplast genome

## 1. Assemble the chloroplast genome using illumina reads from the entire genome. How many contigs does the assembly contain? Run QUAST and using assembly statistics alone how might you infer how complete it is?

The chloroplast genome was assembled using GetOrganelle from the whole-genome Illumina reads. The final assembly consisted of one contig with a total length of 123,717 bp. QUAST analysis showed an N50 of 123,717 bp, no ambiguous bases (N’s) and a GC content of 28.27%.

The assembly appears highly complete because it consists of a single long contig with no gaps or ambiguous bases, which is expected for a chloroplast genome assembly.

## 2. Go to GeSeq and annotate the chloroplast genome. What did the annotation show?

The chloroplast genome was annotated using GeSeq with the chloroplast land plant reference database together with Chloë, tRNAscan-SE and ARAGORN.

The annotation identified typical chloroplast genes, including photosystem genes (*psa*, *psb*), ATP synthase genes (*atp*), RNA polymerase genes (*rpo*), ribosomal proteins, tRNAs and rRNAs. The OGDRAW visualization also showed the expected chloroplast structure with LSC, SSC and IR regions.

## 3. Calculate the gene density of the chloroplast and chromosome 3 assembly, how do they differ? Why?

The chloroplast genome contained 355 annotated gene features in 123,717 bp, corresponding to approximately 2869 genes/Mb.

The chromosome 3 assembly contained 3447 predicted genes in around 16.93 Mb, corresponding to approximately 204 genes/Mb.

The chloroplast genome therefore had a much higher gene density. This is expected because chloroplast genomes are compact and contain much less repetitive and non-coding DNA compared to nuclear chromosomes.

## 4. Map the original Illumina reads back to your chloroplast assembly and calculate coverage depth across the genome. Is coverage uniform across the LSC, SSC and IR regions?

The original Illumina reads were mapped back to the chloroplast assembly using Bowtie2 and coverage depth was calculated with SAMtools.

The average coverage was approximately 15,096x, with coverage generally being relatively uniform across the genome. Some regions showed slightly increased coverage, likely corresponding to the inverted repeat (IR) regions, since these regions are duplicated in the chloroplast genome.

## 5. Perform a reference-based comparison against a related chloroplast genome. Were any structural differences observed?

The chloroplast assembly was compared to published chloroplast genomes using BLASTn. The top hit was the published *Niphotrichum japonicum* chloroplast genome (NC_085544.1), with 100% query coverage and 99.98% sequence identity.

No major inversions, rearrangements or missing regions were observed, suggesting that the assembly is highly complete and structurally very similar to the published reference genome.