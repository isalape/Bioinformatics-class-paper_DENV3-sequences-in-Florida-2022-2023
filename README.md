# Bioinformatics class paper: DENV-3 sequences in Florida, 2022–2023

R Markdown code used to generate the figures and tables of my Bioinformatics class paper on DENV-3 (genotype III) sequences from Florida, Cuba, Jamaica, Colombia and Saint Lucia.

## Data
DENV-3 sequences from NCBI BioProject PRJNA951702 (Yale University, "Yale dengue virus genomic epidemiology").

## What the code does
Downloads the DENV-3 sequences (rentrez), filters genotype III, checks alignment quality, selects the substitution model (phangorn modelTest, TIM2+G(4)), builds maximum likelihood trees rooted on DENV-2 (phangorn, ape), and draws the figures.

## Files
- DENV3_Florida_Github.Rmd: the analysis code.
- Galaxy5_MAFFT_DENV2outgroup_DENV3all123.fasta: MAFFT alignment of the 123 sequences plus the DENV-2 outgroup (made in Galaxy, outside R).
- project_origin_table_edits.xlsx: sequence origin table (accession, country, genotype, collection year, length, % N).

## How to run
Open the .Rmd in RStudio, then Run > Restart R and Run All Chunks.

## How to cite
Lape, I. T. (2026). Bioinformatics class paper: DENV-3 sequences in Florida, 2022–2023 [Computer software]. GitHub. https://github.com/isalape/Bioinformatics-class-paper_DENV3-sequences-in-Florida-2022-2023

Author: Isadora T. Lape. December 2026.
