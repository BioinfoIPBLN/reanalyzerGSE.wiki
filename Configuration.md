# Configuration & Parameters

The `reanalyzerGSE` pipeline can be configured via a YAML file (recommended) or through command-line arguments. Command-line arguments will always override values provided in the YAML configuration.

## Using a YAML Configuration File
You can provide a configuration file using the `-options` flag:
```bash
reanalyzerGSE.sh -options config.yaml | tee -a output.log
```

You can find a template configuration file in `scripts/config_template.yaml`.

## Parameter Categories

The parameters are divided into several main categories:

### Input / Output
*   **`input` (`-i`)**: The GEO ID (e.g., GSEXXXXXX), ENA/SRA accession, or an absolute path to a local folder containing `.fastq.gz` files.
*   **`name` (`-n`)**: The name of the project folder to create. If using a GEO ID, this is automatically set.
*   **`output_folder` (`-o`)**: The destination directory where the project folder will be created.
*   **`genes` (`-g`)**: A comma-separated list (no spaces) of specific genes to highlight in output plots (default: `none`).

### Reference Genomes & Databases
*   **`reference_genome` (`-r`)**: Absolute path to the reference genome `.fasta` or `.gz` file.
*   **`annotation` (`-a`)**: Absolute path to the reference annotation `.gtf` file. You can provide multiple files separated by commas.
*   **`kraken2_databases` (`-Dk`)**: Comma-separated list of Kraken2 database folders for read decontamination.
*   **`sortmerna_databases` (`-Ds`)**: Path to a SortMeRNA database for rRNA removal.

### Metadata & Experimental Design
*   **`organism` (`-O`)**: The scientific name of the organism (e.g., `Homo_sapiens`). If not provided for local data, an interactive prompt will ask for it.
*   **`design_custom_local` (`-D`)**: Manually specify the experimental design for local data (comma-separated list matching the sample order).
*   **`covariables` (`-C`)**: Comma-separated list of covariables to include in the differential expression model (e.g., for batch effect correction).

### Processing & Performance
*   **`aligner` (`-A`)**: The alignment software to use (`star`, `hisat2`, or `kallisto`). Default is `star`.
*   **`differential_expr_soft` (`-Des`)**: Software for differential expression analysis (`edgeR` or `DESeq2`). Default is `edgeR`.
*   **`cores` (`-p`)**: Number of CPU cores to use for multithreading.
*   **`memory_max` (`-M`)**: Max RAM memory to be used in bytes (default is ~240GB).
*   **`number_parallel` (`-P`)**: Number of files/samples to process in parallel.

### Pipeline Control (Alternative Modes)
*   **`debug_step` (`-Dm`)**: Allows you to resume the pipeline from a specific step (e.g., `step1`, `step4`) or run it fully (`all`, default).
*   **`functional_enrichment_analyses` (`-fe`)**: Whether to perform GO/KEGG/Reactome enrichment (`yes` or `no`).
*   **`network_analyses` (`-Na`)**: Whether to perform Weighted Gene Co-expression Network Analysis (WGCNA), pathway GSEA (GO, KEGG, Reactome, MSigDB C2:CP), STRINGdb mapping, and BONOBO network inference (`yes` or `no`).
*   **`wgcna_mode` (`-Wm`)**: WGCNA mode: `all` (canonical, runs on all expressed genes, default) or `degs` (runs on DEGs only, per comparison).
*   **`time_course` (`-Tc`)**: Whether to perform specific time-course clustering analyses (`yes` or `no`).

*For a complete list of all parameters, please run `reanalyzerGSE.sh -h` or consult the `scripts/config_template.yaml` file.*
