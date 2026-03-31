# Workflow

## Overview
This page describes the bioinformatics workflow used in this project.

---

## 1. Quality control
Raw sequencing reads are checked for quality issues such as low-quality bases and adapter contamination.

Tool: FastQC  

---

## 2. Read trimming
Low-quality regions and adapters are removed from reads to improve downstream analysis.

Tool: Trimmomatic  

---

## 3. Genome assembly
Long Nanopore reads are used to assemble the genome into contigs.

Tool: Flye / Canu  

---

## 4. Assembly polishing
Short Illumina reads are used to correct errors in the assembled genome.

Tool: Pilon  

---

## 5. Assembly evaluation
The quality and completeness of the genome are evaluated.

Tools: BUSCO, QUAST  

---

## 6. Genome annotation
Genes are predicted and annotated in the assembled genome.

Tools: BRAKER, AUGUSTUS  

---

## 7. RNA-seq mapping
RNA-seq reads are aligned to the genome to measure gene expression.

Tools: HISAT2 / STAR  

---

## 8. Differential expression analysis
Gene expression is compared between control and heat stress conditions.

Tool: DESeq2  

---

## 9. Interpretation
Results are interpreted to identify genes involved in heat stress response.