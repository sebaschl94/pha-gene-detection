# 🧬 PHA Gene Detection in Bacterial Genomes

**Bioinformatics analysis to detect polyhydroxyalkanoate (PHA) biosynthesis genes in two bacterial genomes using Python.**

[![Python](https://img.shields.io/badge/Python-3.8+-blue)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-1.x-green)](https://pandas.pydata.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## What is this project?

Polyhydroxyalkanoates (PHAs) are **biodegradable bioplastics** synthesized naturally by certain bacteria. Identifying which organisms carry the biosynthetic genes is the first step toward selecting efficient PHA-producing strains for industrial use.

This project performs **genomic gene detection** by searching for known PHA biosynthesis gene sequences inside two full bacterial genomes:

| Organism | Strain | Role |
|---|---|---|
| *Paraburkholderia sacchari* | LMG 19450 | Known PHA producer |
| *Burkholderia plantarii* | ATCC 43733 | Reference genome |

**Genes analyzed:**
- `phaA` — Thiolase (acetyl-CoA condensation)
- `phaB` — Acetoacetyl-CoA reductase
- `phaC` — PHA synthase (polymerization)
- `Tiolasa` — Additional thiolase variants

---

## Key Results

| Genome | Genes Detected | Detection Rate |
|---|---|---|
| *P. sacchari* | phaA ✅ · phaB ✅ · phaC ✅ · Tiolasa ✅ | **100%** |
| *B. plantarii* | phaA ❌ · phaB ❌ · phaC ❌ · Tiolasa ❌ | **0%** |

*P. sacchari* carries the complete PHA biosynthetic machinery at 100% sequence identity. *B. plantarii* does not share these exact sequences, suggesting different metabolic capabilities or gene variants.

---

## Visualizations

### GC Content & Nucleotide Composition
![GC Content](fig1_gc_composition.png)

### Gene Detection Results
![Detection Results](fig2_detection_results.png)

### GC Content vs Sequence Length
![Scatter](fig3_gc_length_scatter.png)

---

## Methods

- **No external bioinformatics libraries required** — custom lightweight FASTA parser built from scratch
- **Exact substring matching** — equivalent to 100% identity BLAST search across concatenated genome contigs
- **Statistical summary** exported to CSV for reproducibility

```
Tools: Python 3 · Pandas · NumPy · Matplotlib · Seaborn
Data: NCBI GenBank genome sequences (FASTA format)
```

---

## Repository Structure

```
├── PHA_Gene_Detection_Analysis.ipynb   # Main analysis notebook
├── phaA.fasta                          # Thiolase gene sequences
├── phaB.fasta                          # Reductase gene sequences
├── phaC.fasta                          # Synthase gene sequences
├── tiolasa5.fasta                      # Additional thiolase variants
├── sequence.fasta                      # P. sacchari genome
├── sequence2.fasta                     # B. plantarii genome
├── pha_detection_summary.csv           # Results table (exported)
├── fig1_gc_composition.png
├── fig2_detection_results.png
├── fig3_gc_length_scatter.png
└── README.md
```

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/sebastianchile/pha-gene-detection.git
cd pha-gene-detection

# Install dependencies
pip install pandas numpy matplotlib seaborn

# Open notebook
jupyter notebook PHA_Gene_Detection_Analysis.ipynb
```

---

## About

**Sebastián Chile Miranda**
Data Analyst | Biotechnology Engineer | MSc Computational Biology

- 🔗 [LinkedIn](https://www.linkedin.com/in/sebastianchile)
- 📧 sachile94@outlook.com
- 🌍 Quito, Ecuador | Open to Remote

*This project was developed as part of my MSc in Computational Biology at Pontificia Universidad Católica del Ecuador (PUCE).*
