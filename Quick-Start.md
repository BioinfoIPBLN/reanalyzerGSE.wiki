# Quick Start / Minimal Examples

This page provides quick examples of how to run `reanalyzerGSE` using local data or directly from a GEO accession. The following examples assume you are running on a machine with at least 12 cores and 32GB RAM, and that you already have `reanalyzerGSE.sif` (see [Installation & Setup](Installation)).

## Example 1: Analysis of Local Data
This example analyzes a local mouse transcriptomic dataset (4 samples processed in parallel). It should take about 30 minutes, including ~20 minutes for genome indexing.

### Setup & Data Download
```bash
# Download the test reads (seqs/) and the YAML files of the latest release
wget -q https://github.com/BioinfoIPBLN/reanalyzerGSE/releases/latest/download/test_data.tar -O test_data.tar && tar xf test_data.tar && rm test_data.tar

# Download reference genome
wget -q https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M36/GRCm39.primary_assembly.genome.fa.gz
# Download reference genome annotation
wget -q https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M36/gencode.vM36.primary_assembly.basic.annotation.gtf.gz
gzip -d *.gz # Uncompress the references
```

### Running it
```bash
apptainer exec --bind $PWD:/data reanalyzerGSE.sif reanalyzerGSE.sh -options options_test.yaml 2>&1 | tee -a out_test.log
```

---

## Example 2: Reanalysis of a GEO Dataset (GSE118451)
This example automatically downloads and analyzes the mouse transcriptomic dataset GSE118451. Because the raw reads are fetched from SRA/ENA, no local test data is needed.

### Setup & Data Download
This example uses the same mouse reference genome and annotation as Example 1 — download them as shown there if you have not already. Then take the GEO configuration file from the test data of the latest release:

```bash
wget -q https://github.com/BioinfoIPBLN/reanalyzerGSE/releases/latest/download/test_data.tar -O test_data.tar && tar xf test_data.tar options_test_GEO.yaml && rm test_data.tar
```

### Running it
```bash
apptainer exec --bind $PWD:/data reanalyzerGSE.sif reanalyzerGSE.sh -options options_test_GEO.yaml 2>&1 | tee -a out_test_GEO.log
```

---

## Example 3: Mouse local data + human orthologs + ENCODE regulatory context

Same GRCm39 mouse references as Example 1 (download them as shown there). Add a mouse protein FASTA and a working YAML (adjust `--biosample` and `cores` to taste — run `encode_regulatory.py --list-biosamples` to pick a biosample near your tissue).

```yaml
# options_ortho_encode.yaml
input: "/data/raw"
name: "out"
output_folder: "/data"
reference_genome: "/data/GRCm39.genome.fa"
annotation: "/data/gencode.vM39.basic.annotation.gtf"
proteome_faa: "/data/Mus_musculus.GRCm39.pep.all.fa"   # protein FASTA (must exist)
ortho_detection: "DIAMOND_RBH"                          # human-ortholog step
encode_regulatory: "yes"                                # ENCODE lookup
encode_args: "--genes-per-sense 25 --biosample kidney"  # tissue biosample; --list-biosamples to choose
organism: "Mus musculus"
design_custom_local: "Ctl,Ctl,Ctl,Exp,Exp,Exp"
aligner: "star"
cores: 60
```

Run it exactly as in Example 1:

```bash
apptainer exec reanalyzerGSE.sif reanalyzerGSE.sh -options options_ortho_encode.yaml 2>&1 | tee -a out.log
```

### What you get that the other examples don't
*   `<results>/orthologs_human/` — the mouse genes resolved to a human symbol (a real mouse run yields tens of thousands; the UniProt human proteome is auto-downloaded and cached).
*   `<results>/DGE/encode/` — the DEGs' candidate regulatory elements and the TFs binding them, with `TF_is_DEG` flagged.

### Two things to know upfront
*   **Only DEGs with a human symbol are queried by ENCODE.** With `--genes-per-sense 25` the lookup considers at most 25 top DEGs per direction per comparison, and only those that survived ortholog translation appear — so the ENCODE section covers at most ~50 genes per comparison by default. Raise `--genes-per-sense` (via `-enca`) if you want more.
*   **The ENCODE lookup is cached.** It does one HTTP request per element-region (sequential) against `www.encodeproject.org`; the results are cached under `reads_study_info/encode_cache/`, so a re-run only fetches what is new. Lower `--genes-per-sense` and `--max-regions` (`-enca`) to keep a first run lean.

---

## Where the results land
Both examples write into the output folder named in the yaml. Open `final_report.html` at the top of the project folder first — it links to everything else. See [Understanding the Output Directory Structure](Output-Structure) for the full tree.

*Note: Example 3 covers the same output layout; the extra `orthologs_human/` folder and `DGE/encode/` contents are documented in [Output Structure](Output-Structure).*
