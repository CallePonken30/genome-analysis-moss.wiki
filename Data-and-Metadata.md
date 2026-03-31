# Data and Metadata

## Data description
The project uses sequencing data from *Niphotrichum japonicum*.

Types of data include:

- Nanopore long-read sequencing data (genome assembly)
- Illumina short-read sequencing data (polishing)
- RNA-seq data (gene expression analysis)
- Hi-C data for chromosome-level scaffolding

---

## Experimental conditions
RNA-seq data includes samples from:

- Control conditions
- Heat stress conditions (different time points)

---

## Data location
Raw data is stored on UPPMAX in the project directory.

Symbolic links are used in the working directory to avoid copying large files.

---

## Metadata
Metadata describes each sample and includes:

- sample ID  
- condition (control or heat stress)  
- time point  
- sequencing type  
- file name  

Metadata is stored in:

data/metadata/sample_metadata.tsv