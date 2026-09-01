# Quick Start / Minimal Examples

This page provides quick examples of how to run `reanalyzerGSE` using local data or directly from a GEO accession. The following examples assume you are running on a machine with at least 12 cores and 32GB RAM, and that you already have `reanalyzerGSE.sif` (see [Installation & Setup](Installation)).

## Example 1: Analysis of Local Data
This example analyzes a local mouse transcriptomic dataset (4 samples processed in parallel). It should take about 30 minutes, including ~20 minutes for genome indexing.

### Setup & Data Download
```bash
# Download test datasets
wget -q https://bit.ly/reana_test -O test_data.tar && tar xf test_data.tar && rm test_data.tar

# Download reference genome
wget -q https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M36/GRCm39.primary_assembly.genome.fa.gz
# Download reference genome annotation
wget -q https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M36/gencode.vM36.primary_assembly.basic.annotation.gtf.gz
gzip -d *.gz # Uncompress the references

# Get the updated yaml configuration file for the local test
wget -q https://github.com/BioinfoIPBLN/reanalyzerGSE/raw/refs/heads/main/test_data/options_test.yaml
```

### Running it
```bash
apptainer exec reanalyzerGSE.sif reanalyzerGSE.sh -options options_test.yaml 2>&1 | tee -a out_test.log
```

---

## Example 2: Reanalysis of a GEO Dataset (GSE118451)
This example automatically downloads and analyzes the mouse transcriptomic dataset GSE118451. Because the raw reads are fetched from SRA/ENA, no local test data is needed.

### Setup & Data Download
This example uses the same mouse reference genome and annotation as Example 1 — download them as shown there if you have not already. Then fetch the GEO configuration file:

```bash
wget -q https://github.com/BioinfoIPBLN/reanalyzerGSE/raw/refs/heads/main/test_data/options_test_GEO.yaml
```

### Running it
```bash
apptainer exec reanalyzerGSE.sif reanalyzerGSE.sh -options options_test_GEO.yaml 2>&1 | tee -a out_test_GEO.log
```

---

## Where the results land
Both examples write into the output folder named in the yaml. Open `final_report.html` at the top of the project folder first — it links to everything else. See [Understanding the Output Directory Structure](Output-Structure) for the full tree.
