# Quick Start / Minimal Examples

This page provides quick examples of how to run `reanalyzerGSE` using local data or directly from a GEO accession. The following examples assume you are running on a machine with at least 12 cores and 32GB RAM.

## Example 1: Analysis of Local Data
This example demonstrates analyzing a local mouse transcriptomic dataset (4 samples processed in parallel). The analysis should take about 30 minutes (including ~20 minutes for genome indexing).

### Setup & Data Download
First, prepare the data and the configuration file:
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

### Running via Apptainer (Option A)
If using the Apptainer image:
```bash
apptainer exec reanalyzerGSE.sif reanalyzerGSE.sh -options options_test.yaml 2>&1 | tee -a out_test.log
```

### Running via Conda Installation (Option B)
If using the native Conda setup inside the cloned repository:
```bash
source external_software/source_path.sh # Set up the PATH
reanalyzerGSE.sh -options options_test.yaml 2>&1 | tee -a out_test.log
```

---

## Example 2: Reanalysis of a GEO Dataset (GSE118451)
This example demonstrates automatically downloading and analyzing the mouse transcriptomic dataset GSE118451.

### Setup & Data Download
First, prepare the reference genome and the configuration file:
```bash
# Download reference genome
wget -q https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M36/GRCm39.primary_assembly.genome.fa.gz
# Download reference genome annotation
wget -q https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M36/gencode.vM36.primary_assembly.basic.annotation.gtf.gz
gzip -d *.gz # Uncompress the references

# Get the updated yaml configuration file for the GEO test
wget -q https://github.com/BioinfoIPBLN/reanalyzerGSE/raw/refs/heads/main/test_data/options_test_GEO.yaml
```

### Running via Apptainer (Option A)
```bash
apptainer exec reanalyzerGSE.sif reanalyzerGSE.sh -options options_test_GEO.yaml 2>&1 | tee -a out_test_GEO.log
```

### Running via Conda Installation (Option B)
```bash
source external_software/source_path.sh # Set up the PATH
reanalyzerGSE.sh -options options_test_GEO.yaml 2>&1 | tee -a out_test_GEO.log
```
