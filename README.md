# Comparative Genomic Analysis of Plant-Associated Pseudomonas

## Project description

Comparative genomic characterization and protein similarity analysis of the plant-associated Pseudomonas strains WCS417 and WCS374.

This project was conducted as part of Project 4 of the Computational Biology and Bioinformatics course.

## Dataset

| Strain | GenBank accession | Assembly accession |
|---|---|---|
| WCS417 | CP007637.1 | GCA_000698265.1 |
| WCS374 | CP007638.1 | GCA_000698295.1 |

## Software requirements

- Conda
- Python 3.11
- NCBI Datasets
- SeqKit
- BLAST+
- Biopython
- Pandas
- Matplotlib
- Seaborn
- Positron

## Installation

Create and activate the computational environment:

```bash
conda env create -f environment.yml
conda activate pseudomonas-project4
```

Register the Python kernel:

```bash
python -m ipykernel install --user --name pseudomonas-project4 --display-name "Python (Project 4)"
```

## Reproducing the analysis

Open the project directory in Positron.

Open Project4.ipynb and select the pseudomonas-project4 Python environment.

Execute all notebook cells sequentially from top to bottom.

An internet connection is required for the initial genome acquisition.

## Project structure

- data/raw: Original NCBI genome packages.
- data/processed: Genome sequences, annotations, proteomes and selected protein sequences.
- metadata: Genome provenance and software environment.
- results: Comparative genomic and protein similarity results.
- figures: Scientific figures in PNG and SVG formats.
- Project4.ipynb: Complete computational workflow and scientific report.
- environment.yml: Conda environment configuration.

## Main findings

- WCS417: 6,169,071 bp and 5,506 annotated CDS.
- WCS374: 6,085,054 bp and 5,351 annotated CDS.
- Five selected proteins investigated using BLASTp.
- Five query proteins with qualifying matches under exploratory criteria.
- Four query proteins with qualifying matches under stricter criteria.

## Author

SALMA BOUCHEHBOUN
Kenza SOUSSI

Mohammed VI Polytechnic University (UM6P), 2026.
