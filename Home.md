# Welcome to the reanalyzerGSE Wiki!

This wiki provides comprehensive documentation for `reanalyzerGSE`, an automated transcriptomic analysis pipeline.

## Overview
`reanalyzerGSE` is designed to streamline the reanalysis of RNA-seq and microarray data from public databases (like GEO, SRA, ENA) or local sources.

## Table of Contents
1. [Installation & Setup](Installation)
2. [Quick Start & Minimal Examples](Quick-Start)
3. [Configuration & Parameters](Configuration)
4. [Understanding the Output Directory Structure](Output-Structure)
5. [Pipeline Steps Explained](Pipeline-Steps)
6. [Meta-Analysis of Several Runs](Meta-Analysis)

---

## Where to look once a run finishes

The pipeline writes everything into `OUTPUT_FOLDER/MY_PROJECT/`. Two places cover most needs:

*   **`final_report.html`** — at the top level of the project folder. This is the entry point to the run: a Sphinx-built HTML report linking to the sample and design summary, the count matrices, the DEG tables and volcano plots, the functional enrichment report, the QC PDFs and MultiQC/Qualimap reports, the pipeline timing and Gantt chart, and the objects for interactive exploration. Open it first. It uses relative links, so keep it inside the project folder.
*   **`final_results_reanalysis0_<OUTPUT_FOLDER_NAME>/`** — the results folder itself, with the count matrices, `QC_and_others/` and `DGE/`.

The full tree, file by file, is documented in [Understanding the Output Directory Structure](Output-Structure).

---
*For further assistance, please refer to the [main repository README](https://github.com/BioinfoIPBLN/reanalyzerGSE) or open an [issue](https://github.com/BioinfoIPBLN/reanalyzerGSE/issues).*
