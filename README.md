# Metagenomics Analysis Project

## Overview
This project performs comparative analysis of microbial communities using:

- 16S rRNA sequencing (QIIME2 workflow)
- Shotgun metagenomics (Kraken2 + Bracken workflow)

## Objectives
- Perform quality control on raw sequencing reads
- Conduct taxonomic classification
- Compute alpha and beta diversity metrics
- Generate taxonomic bar plots, Krona charts, and PCoA plots
- Interpret microbial community structure

## Workflows

### 1. 16S rRNA Analysis (QIIME2)
Located in: `16S_qiime2/`

Main steps:
- Import FASTQ files
- DADA2 denoising
- Taxonomic classification
- Diversity analysis
- Visualization

### 2. Shotgun Metagenomics (Kraken2 + Bracken)
Located in: `shotgun_kraken2/`

Main steps:
- Quality control
- Taxonomic classification with Kraken2
- Abundance estimation with Bracken
- Krona visualization

## Data
Raw FASTQ files are NOT tracked in this repository.
See workflow-specific README files for download instructions.

## Author
Suryadita
