# Repository Overview

This repository contains the analyses for the paper titled:

**“Unpacking the relationship between algorithmic literacy and misinformation: A multidimensional approach using two sequential studies”**

Accepted in *Social Media + Society*.

## Purpose

The code and materials in this repository support the analytical workflow used in the manuscript, including data preparation, modeling, and robustness checks for two sequential studies.

## Repository Structure

- `data/` — data files and processed datasets used in analyses  
- `scripts/` — analysis scripts for data cleaning.  
- `analyses.qmd and analyses.html` — generated outputs (tables, model objects, and intermediate artifacts) and their respective codes in the same document.

## Reproducibility

To reproduce the analyses:

1. Clone this repository.
2. Open the project in your preferred R environment.
3. Run `analyses.qmd`. The code calls the necessary script (`proc_data.R/`) and generates the outputs in `analyses.html`.

## Notes

- File paths may need minor local adjustment depending on your system setup.
- You can see the report of results and their respective code here: [https://milenio-nudos.github.io/unpacking-literacy-missinfo/analyses.html](https://milenio-nudos.github.io/unpacking-literacy-missinfo/analyses.html)
