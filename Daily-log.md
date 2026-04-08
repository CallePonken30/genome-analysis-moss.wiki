## Overview
Here I will document every time I work on the project :)  

### 2026-03-31
Today I started my Wiki, and wrote the first daily log ;). I also created the basic structure of my project directory with analysis data docs figures and my README and gitignore. Some of these steps were prepared on an earlier day before I created my daily log. I also worked on and completed my project plan. 
I linked the whole genome sequence files from the project to my data/raw_data directory (files: CRR809859_f1.fq.gz  CRR809859_r2.fq.gz). Then I started to preprocess the raw data with FastQC allocating 2 cores and 1 hour. I did the same with the chr 3 data, but for 2 hours which was too long.

I encountered no problems.

The next steps are that I have to clean up my project plan more and dive deeper into this project. I also have to do further steps in the genome project. I will also do the trimming and next steps in the preprocessing.

### 2026-04-07
Today I continued working on the preprocessing and moved on to the next major step of the project. I first completed the trimming of the chr3 Illumina reads using Trimmomatic and verified the results with FastQC. The trimmed reads looked good and no issues were detected, so I decided to proceed with the assembly step.

I then started working on the genome assembly using Flye with the Nanopore reads for chromosome 3. Initially, I encountered several issues where the job either failed early or was killed during execution. After investigating the error messages, I realized that the problem was related to insufficient memory. To address this, I increased the allocated resources significantly and reran the job using 64 GB of memory and a longer time limit (12 hours).

With these updated settings, the assembly job was successfully submitted and is currently running. Since the process is computationally heavy, I expect it to run overnight.

No major issues remain at this stage, but this step required some troubleshooting to find appropriate resource settings. The next step will be to evaluate the assembly and begin polishing once the job has completed.

### 2026-04-08
I checked the Assembly and it ran and looks good :) I began doing the code for polishing using and submitted it on 4 cores for four hours, but Pelle is having maintenance done so it will begin at 20:00. I updated my GitHub as well.
