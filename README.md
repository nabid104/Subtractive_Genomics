# Subtractive Genomics Pipeline

This repository contains a step-by-step subtractive genomics workflow for identifying potential drug/vaccine targets from bacterial proteomes.

## Project Aim

To identify pathogen-specific, essential, metabolic, virulent, and antibiotic-resistance-associated proteins that may serve as potential therapeutic targets.

## Workflow Overview

1. Download pathogen proteome
2. Remove paralogous/redundant proteins using CD-HIT
3. Build human BLAST database
4. Remove human homologous proteins
5. Identify essential proteins using DEG
6. Extract essential protein sequences
7. Annotate metabolic proteins using KEGG/KAAS
8. Identify virulence-associated proteins using VFDB
9. Screen antibiotic resistance proteins using CARD
10. Select final candidate targets

## Directory Structure

```text
scrub/
├── 00_data/          # Raw proteome data
├── 01_cdhit/         # CD-HIT non-paralogous proteins
├── 02_human/         # Human BLAST database and non-human proteins
├── 03_deg/           # Essential gene analysis
├── 05_vfdb/          # Virulence factor analysis
├── 06_argannot/      # CARD antibiotic resistance analysis
├── 07_kegg/          # KEGG/KAAS metabolic pathway analysis
└── README.md

