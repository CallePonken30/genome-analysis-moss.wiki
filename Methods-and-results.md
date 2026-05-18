## Here I will write my methods and results

# 1. Data preprocessing and quality control

## 1.1 Sequencing data

Chromosome 3 Illumina paired-end reads were used for preprocessing, assembly polishing and later downstream analyses. The raw dataset contained 20,979,851 reads for both R1 and R2, with a GC content of 41%.

After trimming with Trimmomatic, 19,912,710 paired reads remained. The GC content stayed the same after trimming, which suggests that the trimming mainly removed low-quality bases and short reads without changing the overall sequence composition.

| Dataset | Reads before trimming | Reads after trimming | GC content |
|---|---:|---:|---:|
| Chr3 Illumina R1 | 20,979,851 | 19,912,710 | 41% |
| Chr3 Illumina R2 | 20,979,851 | 19,912,710 | 41% |

## 1.2 Quality control and trimming

FastQC was used to check the quality of the raw and trimmed Illumina reads, and the results were summarized using MultiQC. Trimmomatic was then used to trim low-quality bases and remove short reads before downstream analyses.

Overall, the read quality looked good both before and after trimming. Around one million reads were removed during trimming, which is not a very large reduction considering the size of the dataset. The GC-content distribution also stayed very similar after trimming (Figure 1), suggesting that the preprocessing step did not introduce any major bias into the data.


<img width="2400" height="1500" alt="illumina_raw_vs_trimmed_quality" src="https://github.com/user-attachments/assets/4f969905-885b-468b-86fe-1cf74702f31b" />

**Figure 1.** Mean per-base sequence quality of chromosome 3 Illumina reads before and after trimming. 

<img width="2400" height="1500" alt="illumina_raw_vs_trimmed_gc_content" src="https://github.com/user-attachments/assets/871d92a0-cb5f-4ce2-9a1e-2d9f54622110" />

**Figure 2.** GC-content distribution of chromosome 3 Illumina reads before and after trimming. The distributions remain highly similar after trimming, indicating that the overall sequence composition was preserved.


# 2. Chromosome 3 assembly and polishing

## 2.1 Assembly with Flye

Chromosome 3 was assembled from Nanopore long reads using Flye. Long reads were used because they are better suited for de novo assembly and can span longer genomic regions than short Illumina reads.

The assembly resulted in 48 contigs with a total length of about 16.9 Mb. The largest contig was around 3.6 Mb and the N50 was about 2.1 Mb, which suggests that the assembly was fairly continuous, although not completely assembled into one chromosome.

<img width="923" height="726" alt="Flye_Graph" src="https://github.com/user-attachments/assets/a185d08e-09fb-4699-8daf-f502d83b7046" />

**Figure 3.** Flye assembly graph of the chromosome 3 Nanopore assembly. The graph contains several connected components and branching structures, indicating repetitive regions and unresolved connections within the assembly.

## 2.2 Assembly polishing with Pilon

The chromosome 3 assembly was polished using Pilon with Illumina reads mapped back to the assembly. The purpose of this step was to improve base-level accuracy, since Illumina reads have lower error rates than Nanopore reads.

After polishing, the number of contigs stayed the same, which is expected because polishing mainly corrects sequence errors rather than changing the overall assembly structure. The total length increased slightly from 16,904,946 bp to 16,927,962 bp, and the N50 increased slightly from 2,097,893 bp to 2,101,818 bp.

| Assembly metric | Before polishing | After polishing |
|---|---:|---:|
| Number of contigs | 48 | 48 |
| Number of contigs ≥10 kb | 40 | 41 |
| Total length | 16,904,946 bp | 16,927,962 bp |
| N50 | 2,097,893 bp | 2,101,818 bp |
| GC content | 42.04% | 41.86% |

<img width="3000" height="1800" alt="quast_polishing_summary" src="https://github.com/user-attachments/assets/d300e1a0-af33-4bfe-93cd-c3a362ddf076" />

**Figure 4.** QUAST comparison of the chromosome 3 assembly before and after Pilon polishing. The number of contigs stayed the same, while N50 and total length increased slightly after polishing.

## 2.3 Assembly completeness with BUSCO

BUSCO was used to estimate completeness of the polished chromosome 3 assembly using the embryophyta_odb10 dataset. The result showed 9.4% complete BUSCOs, 0.4% fragmented BUSCOs and 90.1% missing BUSCOs.

At first this looks like a very low completeness score. However, this is expected because the analysis was only performed on chromosome 3, while BUSCO compares against genes expected across a more complete plant genome. Therefore, many BUSCO genes are missing simply because they are located on other chromosomes and not included in this assembly.

<img width="2100" height="1500" alt="busco_chr3_summary" src="https://github.com/user-attachments/assets/6685aedc-8955-4932-b27c-224ddbf53275" />

**Figure 5.** BUSCO completeness of the polished chromosome 3 assembly using the embryophyta_odb10 dataset. The low complete BUSCO value is expected because only chromosome 3 was assembled, not the full genome.

## 3. Structural and functional annotation

### 3.1 Gene prediction and repeat masking

Gene prediction was first attempted using AUGUSTUS, and later improved using BRAKER3 with RNA-seq evidence. Before the final BRAKER3 run, the polished chromosome 3 assembly was soft-masked with RepeatMasker. This was done to reduce the effect of repetitive regions during gene prediction.

RepeatMasker only masked a small part of the assembly. In total, 188,852 bp were masked, corresponding to 1.12% of chromosome 3. No interspersed repeats were detected.

| RepeatMasker metric | Value |
|---|---:|
| Bases masked | 188,852 bp |
| Percentage masked | 1.12% |
| Total interspersed repeats | 0 bp |
| Interspersed repeats (%) | 0.00% |

The final repeat-masked BRAKER3 annotation predicted 3388 genes and 3945 transcripts/protein sequences. Since the results were similar to the earlier unmasked BRAKER run, the annotation seemed relatively stable. However, the repeat-masked version was kept as the final workflow because it is more appropriate for eukaryotic gene prediction.

### 3.2 Functional annotation with eggNOG

Functional annotation was performed using eggNOG-mapper on the protein sequences predicted by the final BRAKER3 annotation. Of the 3945 predicted proteins, 1901 received a functional annotation, while 2044 had no clear annotation.

<img width="2100" height="1500" alt="annotation_status_summary" src="https://github.com/user-attachments/assets/9fa8ce87-2a04-43c1-93e0-ac779cccf291" />

**Figure 6.** Functional annotation status of BRAKER-predicted proteins. Around half of the predicted proteins received an eggNOG annotation, while the remaining proteins had no clear functional annotation.

The annotated proteins were then grouped into eggNOG COG categories. The largest category was proteins with unknown function, which is common in de novo genome annotation. Other common categories included protein turnover/chaperones, signal transduction, replication/repair, transcription and translation.

<img width="2400" height="1500" alt="image" src="https://github.com/user-attachments/assets/c646d6a4-c50b-4165-807b-d81702740f8a" />
<img width="2700" height="1800" alt="09_eggnog_COG_categories" src="https://github.com/user-attachments/assets/3d68323f-bc01-46e8-b9d1-958d5a92d688" />

 7.** Main eggNOG COG categories among functionally annotated BRAKER-predicted proteins. Several common categories were related to regulation, protein turnover and basic cellular processes.

# 4. Differential expression analysis

## 4.1 RNA-seq mapping and DESeq2 analysis

RNA-seq reads from control and heat-treated samples were mapped against the polished chromosome 3 assembly using HISAT2. Differential expression analysis was then performed using DESeq2 in order to identify genes responding to heat stress.

The PCA analysis showed a clear separation between control and heat-treated samples (Figure 8). PC1 explained 69% of the variance, while PC2 explained 19% of the variance. The clustering pattern suggests that the heat treatment had a strong effect on gene expression and that the biological replicates were relatively consistent within each condition.

[PCA_chr3.pdf](https://github.com/user-attachments/files/27953192/PCA_chr3.pdf)

**Figure 8.** PCA plot of RNA-seq samples mapped to chromosome 3. Control and heat-treated samples separate clearly along PC1, indicating strong transcriptional differences between the conditions.

## 4.2 Differentially expressed genes during heat stress

Differential expression analysis identified a large number of significantly regulated genes under heat treatment. In total, 267 genes were significantly upregulated and 293 genes were significantly downregulated (Figure 9).

| Differential expression result | Number of genes |
|---|---:|
| Upregulated genes | 267 |
| Downregulated genes | 293 |
| Total significant genes | 560 |

<img width="1800" height="1500" alt="significant_de_genes" src="https://github.com/user-attachments/assets/4fd8e7f7-411f-40ca-921f-66c0e2a7ae55" />

**Figure 9.** Number of significantly upregulated and downregulated genes identified by DESeq2 analysis under heat treatment.

The volcano plot showed that many genes had both large fold changes and strong statistical significance during heat stress (Figure 10). Several genes associated with stress responses and signaling were among the most strongly upregulated genes, including BAG-domain proteins, CDPK-related genes and SERK-related genes.

<img width="2700" height="1800" alt="06_volcano_heat_response" src="https://github.com/user-attachments/assets/28cee24a-1505-44f1-8e08-7677438d0748" />

**Figure 10.** Volcano plot showing differential gene expression during heat treatment. Significantly regulated genes are highlighted in turquoise, while non-significant genes are shown in red. Dashed lines indicate significance and fold-change thresholds.

Several highly differentially expressed genes showed strong positive log2 fold changes under heat treatment, suggesting activation of stress-response pathways. Many of the strongest upregulated genes were associated with signaling, protein folding, stress protection and cellular regulation, which is consistent with expected plant heat-stress responses.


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

## Functional annotation (eggNOG)

Functional annotation was also performed using eggNOG-mapper on the protein sequences produced by BRAKER (`braker.aa`). This was done because BRAKER gave a better RNA-supported annotation than the earlier AUGUSTUS-only prediction.

eggNOG results:

- annotated protein hits: 2052
- input protein set: ~4000 predicted proteins/transcripts
- annotation file: `chr3_braker_functional.emapper.annotations`

So around half of the predicted proteins could be functionally annotated. This is quite reasonable for a de novo genome project, since some predicted genes may be novel, fragmented, or simply missing good matches in databases.

The most common functional categories included:

- S: unknown function
- O: post-translational modification / protein turnover / chaperones
- L: replication, recombination and repair
- T: signal transduction
- K: transcription
- J: translation

The high number of unknown functions is expected, but the presence of categories like signal transduction, transcription and chaperones is interesting because these are relevant for stress responses.

Some common functional descriptions included transposon-related proteins, protein kinases, transcription factors and retrotransposon proteins. This suggests that the chromosome contains both regulatory genes and repetitive/transposable elements, which is common in plant genomes.

## Differential expression analysis (DESeq2)

Differential expression analysis was performed using DESeq2 on RNA-seq data from control and heat-treated samples. Gene counts were generated using featureCounts based on the BRAKER annotation.

Using BRAKER improved the read assignment compared to the earlier AUGUSTUS-based annotation. With AUGUSTUS, only about 3% of reads were assigned to genes, while the BRAKER annotation increased this to around 6–7%. This suggests that the RNA-supported BRAKER gene models fit the expression data better.

Results:

- significant genes (padj < 0.05): 609

Several genes showed strong changes in expression, indicating a clear transcriptional response to heat treatment. Since the analysis is based only on chromosome 3, this is not the full heat stress response of the organism, but it still shows that many genes on this chromosome respond strongly to heat.

## Integration of DESeq2 and eggNOG

To interpret the biological meaning of the differentially expressed genes, the significant DESeq2 genes were matched with the eggNOG annotations.

At first the files did not match directly because DESeq2 used gene IDs like `g609`, while eggNOG used transcript IDs like `g609.t1`. After removing the transcript suffixes, the significant gene list could be matched with the eggNOG results.

Results:

- significant DE genes: 609
- annotated significant transcript hits: 1103

The number of annotated hits is higher than the number of genes because some genes have more than one transcript/protein hit.

Several stress-related genes were found among the significant annotated genes, including:

- HSP70 genes
- HSP20 genes
- HSP60/chaperonin genes
- DnaJ molecular chaperones
- BAG family chaperone regulator
- peroxidases involved in oxidative stress response
- universal stress protein
- receptor-like kinases and protein kinases

This makes biological sense because heat stress can cause protein misfolding and oxidative stress. The upregulation of heat shock proteins and chaperones suggests that the cells activate protein protection and refolding mechanisms. The presence of peroxidases also suggests a response to oxidative damage, which is often connected to heat stress.

Overall, the combined DESeq2 and eggNOG results support a clear heat stress response on chromosome 3, involving protein folding, oxidative stress defense and regulation of gene expression.

## Important differentially expressed genes (heat stress response)

| Category | Gene IDs | Function | Biological relevance |
|----------|---------|----------|----------------------|
| **HSP70 (heat shock proteins)** | g608, g609, g947, g948, g3008, g3044 | Protein folding and stabilization | Prevents protein misfolding during heat stress |
| **HSP20 (small heat shock proteins)** | g1702, g2707 | Protein protection | Stabilizes proteins under stress conditions |
| **HSP60 / chaperonin** | g76 | Protein folding machinery | Assists folding of newly synthesized and damaged proteins |
| **DnaJ (HSP40 co-chaperones)** | g173, g1324, g1327, g2130, g2733 | Co-chaperone regulation | Regulates HSP70 activity and protein quality control |
| **BAG family protein** | g562 | Chaperone regulator | Controls HSP-mediated stress response |
| **Peroxidases** | g366, g2014 | ROS detoxification | Removes oxidative damage caused by heat stress |
| **Universal stress protein** | g1449 | General stress response | Helps cells adapt to environmental stress |
| **Receptor-like kinase (lectin domain)** | g2465 | Signal transduction | Detects stress signals and activates responses |
| **Protein kinases / transcription factors** | multiple | Gene regulation | Controls expression of stress-response genes |


### Interpretation

The table shows a clear enrichment of genes involved in protein folding, stress protection, and oxidative stress response.  
This strongly supports that the observed differential expression is driven by a biological heat stress response.


## Repeat masking and RNA remapping

After the first BRAKER run, the polished chromosome 3 assembly was soft-masked with RepeatMasker to reduce the influence of repetitive regions during gene prediction. RNA-seq reads were then remapped to the masked genome using HISAT2. The resulting sorted BAM files were used as extrinsic RNA evidence for a final BRAKER3 run with the `--softmasking` option.

The masked BRAKER annotation predicted 3388 genes and 3945 transcripts/protein sequences. This was very similar to the unmasked BRAKER run, which predicted 3989 proteins, suggesting that the annotation was relatively stable. However, the masked run was kept as the final structural annotation because it follows the more appropriate eukaryotic annotation workflow.

# Additional analyses

## III) Plotting Synteny with a Related Genome

### 1. Synteny analysis

A synteny analysis was performed to compare the polished chromosome 3 assembly of *Niphotrichum japonicum* with the genome of the related moss *Ceratodon purpureus*. A publicly available genome assembly of *C. purpureus* was downloaded from NCBI and used as reference.

The polished chromosome 3 assembly was aligned against the *C. purpureus* genome using minimap2 with the `asm10` preset, which is suitable for assembly-to-assembly alignments between related species. The alignments were visualized in R by plotting genomic positions from the *C. purpureus* genome against positions from the *N. japonicum* chromosome 3 assembly.

The synteny plot showed several conserved alignment blocks between the genomes, although the alignments were fragmented and spread across multiple regions rather than forming one continuous diagonal line.

This suggests that some genomic regions are conserved between the moss species, indicating shared evolutionary ancestry, while differences in alignment patterns suggest structural divergence and differences in genome organization.

[chr3_vs_cpurpureus.pdf](https://github.com/user-attachments/files/27474705/chr3_vs_cpurpureus.pdf)

<img width="2400" height="1800" alt="chr3_vs_cpurpureus_dotplot" src="https://github.com/user-attachments/assets/a3511206-4405-4263-a85c-e4dd3f172b75" />


### 2. Interpretation of synteny

If two genomic regions share homologous genes but in different orders, they can still be considered partially syntenic because they likely originated from a common ancestral region. However, conserved gene order usually indicates stronger synteny. Rearrangements such as inversions or translocations may alter gene order over evolutionary time.

Gene order is important because it provides information about chromosome organization and genome evolution in addition to sequence similarity. Conserved gene order between species strengthens evidence for shared ancestry and evolutionary conservation.

If syntenic blocks are conserved between distantly related organisms, it suggests that these regions are evolutionarily important and have remained relatively stable over long evolutionary timescales.

In this analysis, several conserved syntenic blocks were identified between the polished chromosome 3 assembly and the *Ceratodon purpureus* genome. The fragmented alignment pattern suggests partial conservation together with evolutionary divergence between the genomes.

## IV) Chloroplast genome

### 1. Chloroplast genome assembly

The chloroplast genome was assembled from the whole-genome Illumina reads using GetOrganelle. The final assembly consisted of one contig with a total length of 123,717 bp.

QUAST was used to evaluate the assembly quality. The assembly had an N50 of 123,717 bp, no ambiguous bases (N’s) and a GC content of 28.27%.

| Metric | Value |
|---|---|
| Number of contigs | 1 |
| Total length | 123,717 bp |
| N50 | 123,717 bp |
| GC content | 28.27% |
| N's per 100 kbp | 0 |

Overall, the assembly looked highly complete since it consisted of one long contig with no ambiguous bases. Chloroplast genomes are expected to be circular, but circularization was not explicitly confirmed by the assembly output, so the sequence was treated as linear during annotation.


### 2. Chloroplast genome annotation

The chloroplast assembly was annotated using GeSeq (Chlorobox). The chloroplast land plant reference database was used together with Chloë, tRNAscan-SE and ARAGORN.

The annotation identified typical chloroplast genes such as photosystem genes (`psa`, `psb`), ATP synthase genes (`atp`), RNA polymerase genes (`rpo`), ribosomal proteins and several tRNAs and rRNAs.

The chloroplast genome structure was visualized using OGDRAW and showed the expected LSC, SSC and IR regions.

<img width="5000" height="5000" alt="GenAnaCalle_scaffold_1--1321-,1331 ,1337-,1331-,1333 _OGDRAW" src="https://github.com/user-attachments/assets/6514f6fd-3bdf-4852-99fe-bc3af23a94ec" />


### 3. Gene density comparison

Gene density was compared between the chloroplast genome and chromosome 3.

The chloroplast genome contained 355 annotated gene features in 123,717 bp, corresponding to approximately 2869 genes/Mb.

The chromosome 3 assembly contained 3447 predicted genes in approximately 16.93 Mb, corresponding to around 204 genes/Mb.

The chloroplast genome therefore had a much higher gene density than chromosome 3. This is expected because chloroplast genomes are compact and contain much less non-coding and repetitive DNA than nuclear chromosomes.

<img width="2100" height="1500" alt="gene_density_comparison" src="https://github.com/user-attachments/assets/5f8fab8d-6f98-4e4c-9b76-a1f39ff6a60e" />


### 4. Coverage analysis

The original whole-genome Illumina reads were mapped back to the chloroplast assembly using Bowtie2 (`code/20_chloroplast_coverage.sbatch`). SAMtools was then used to calculate coverage depth across the chloroplast genome.

The overall alignment rate was 1.63%, which was expected since the reads came from the entire genome and not only the chloroplast.

Coverage across the chloroplast genome was very high, with an average coverage of approximately 15,096x.

| Metric | Value |
|---|---|
| Overall alignment rate | 1.63% |
| Average coverage | ~15,096x |
| Minimum coverage | 1053x |
| Maximum coverage | 19,095x |

Coverage was generally relatively uniform across the genome, although some regions showed slightly increased coverage, likely corresponding to the inverted repeat (IR) regions.

[cp_coverage_plot.pdf](https://github.com/user-attachments/files/27433510/cp_coverage_plot.pdf)


### 5. Reference-based comparison

The chloroplast assembly was compared against publicly available chloroplast genomes using BLASTn.

The top hit was the published *Niphotrichum japonicum* chloroplast genome (NC_085544.1), with 100% query coverage and 99.98% sequence identity.

| Metric | Value |
|---|---|
| Query cover | 100% |
| Percent identity | 99.98% |

The results suggest that the assembly is highly complete and very similar to the published reference chloroplast genome. No major inversions, rearrangements or large missing regions were observed.

