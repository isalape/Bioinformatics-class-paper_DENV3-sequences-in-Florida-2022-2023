# Bioinformatics-class-paper_DENV3-sequences-in-Florida-2022-2023
R Markdown code for the DENV-3 phylogenetic analysis in my Bioinformatics class paper: sequence download (BioProject PRJNA951702), alignment checks, model selection, maximum likelihood trees and figures.

# DENV-3 phylogenetics (Florida, Cuba, Colombia, and St. Lucia)

This repository contains the R Markdown code used to generate the figures and tables of my Bioinformatics class paper.

Data: DENV-3 sequences from NCBI BioProject PRJNA951702 (Yale University, "Yale dengue virus genomic epidemiology").

What the code does: downloads the DENV-3 sequences (rentrez), filters genotype III, checks alignment quality, selects the substitution model (phangorn modelTest, TIM2+G(4)), builds maximum likelihood trees rooted on DENV-2 (phangorn, ape), and draws the figures.

Alignments were made in Galaxy with MAFFT, outside R. Input files needed: DENV3_reference_NC_001475.fasta and the MAFFT alignments (listed at the top of the .Rmd).

Run: open the .Rmd in RStudio, then Run > Restart R and Run All Chunks.

Author: Isadora T, Lape. Date: December 2026.
