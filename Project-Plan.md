# Project plan: Genome Analysis (Paper 2)

## Overview
Hello :) My name is Carl Humborg!

## Project overview
This project wants to reproduce and understand the bioinformatics analyses presented in the paper:

Zhou et al. (2023): Chromosome-level genome assembly of *Niphotrichum japonicum* provides new insights into heat stress responses in mosses.
I will try to reconstruct the genome assembly workflow, evaluate genome quality, perform genome annotation, and analyse gene expression under heat stress conditions.


## Goals
My main goals of the project are:

- Learning how genome assembly workflows are performed in practice
- Evaluate the quality and completeness of a genome assembly
- Perform structural and functional genome annotation
- Analyse RNA-seq data to identify genes responding to heat stress
- Interpret biological results in an evolutionary and ecological context


## Type of samples
The study organism is the moss *Niphotrichum japonicum*, and the samples used:

- DNA sequencing reads used for genome assembly
- RNA-seq reads collected from moss exposed to heat stress and control conditions


## Type of data
The project will use:

- Nanopore long-read sequencing data for primary genome assembly
- Illumina short-read sequencing data for assembly polishing
- RNA-seq data for differential gene expression analysis


## Planned analyses and software

The planned workflow was:

- Quality control of sequencing reads  
  **Software:** FastQC

- Read trimming and filtering  
  **Software:** Trimmomatic

- Genome assembly of long reads  
  **Software:** Flye

- Assembly polishing with short reads  
  **Software:** Pilon

- Assembly quality evaluation  
  **Software:** BUSCO and QUAST

- Structural genome annotation  
  **Software:** BRAKER / AUGUSTUS

- Functional annotation  
  **Software:** eggNOG-mapper *(originally InterProScan was planned)*

- Repeat identification and masking  
  **Software:** RepeatMasker

- RNA-seq mapping  
  **Software:** HISAT2

- Differential expression analysis  
  **Software:** DESeq2

- Synteny analysis against a related moss genome  
  **Software:** minimap2 and R

- Chloroplast genome assembly and annotation  
  **Software:** GetOrganelle, QUAST and GeSeq


## Time frame and checkpoints
The project will try to follow this timeline:

- Early April: repository setup and project planning
- Mid April: genome assembly and polishing
- Late April: assembly evaluation and annotation
- Early May: RNA-seq analysis and biological interpretation
- Mid May: preparation of presentation and final documentation

Important checkpoints are:

- Successful genome assembly (chr3)
- Assembly quality metrics obtained
- Annotation files generated
- Differential expression results produced


## Plan for long running analyses
Genome assembly and RNA-seq mapping may require significant computational time.

To manage this:

- Jobs will be submitted to the UPPMAX cluster using SLURM
- Scripts will be tested interactively before batch submission
- Log files will be stored for troubleshooting
- Intermediate outputs will be organised in analysis-specific folders


## Data management plan
Raw sequencing data will remain stored in the shared project directory on UPPMAX.

Only symbolic links will be created in the working directory to avoid unnecessary data duplication.

Large intermediate files will be stored in the project work directory rather than the GitHub repository.

The GitHub repository will contain:

- scripts
- documentation
- metadata
- summary outputs
- figures


## Expected results
It is expected that:

- a draft genome assembly of reasonable completeness will be produced (chr3)
- a set of predicted genes will be identified
- a subset of genes will show differential expression under heat stress
- results will be broadly consistent with the conclusions of the original paper, although minor differences may occur due to methodological choices


## Potential challenges
Possible challenges include:

- large computational resource requirements
- software installation and compatibility issues
- long runtimes of genome assembly
- interpretation of complex biological results

These challenges will be addressed through documentation, collaboration with peers, and consultation with teaching assistants during lab sessions.