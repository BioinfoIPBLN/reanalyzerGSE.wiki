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
*   **`reference_genome_index` (`-ri`)**: Reuse an already-built aligner index instead of building one.
*   **`reference_genome_groups` (`-rG`)**: Align different subsets of samples to *different* genomes, as semicolon-separated `label:regex:fasta` triplets. Requires a single annotation, so all samples end up in one shared feature space and the differential expression, enrichment and report still run once over the whole cohort. Incompatible with `-ri` and with the kallisto aligner. See the [README](https://github.com/BioinfoIPBLN/reanalyzerGSE#aligning-different-samples-to-different-reference-genomes) for the caveats.
*   **`databases_function` (`-Df`)**: Comma-separated list of the **exact** databases used for the autoGO/enrichR functional enrichment of DEGs. This is the complete set — nothing is auto-added, so include pathway sets (`Reactome_2022`, `KEGG_2021_Mouse`, `WikiPathways_2019_Mouse`, …) yourself if you want them. Default: the three GO 2025 collections.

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
*   **`splicing_option` (`-sO`)**: Alternative splicing / isoform switching analysis — `saseR` (from BAMs) or `IsoformSwitchAnalyzeR` (requires kallisto quantifications).
*   **`alignment_removal` (`-Ar`)**: Genome to map against in order to discard host/contaminant reads before the main alignment.
*   **`bed_mode` (`-B`)**: Also write the DEG lists as `.bed` files for genome browsers.

### Reporting & Output Control
*   **`tidy_tmp_files` (`-Ti`)**: Prepare the run for storage: delete raw fastqs, convert `.bam` to `.cram`, drop `indexes/` and compress logs.
*   **`tidy_report_files` (`-Tr`)**: Shrink the built report tree once Sphinx is done (`yes`, default, or `no`). Sphinx copies whole result folders into `sphinx_report/html`, duplicating most of the analysis; this drops the copies no page links to and hard-links the rest back to their originals, so nothing is lost and every link keeps working.
*   **`convert_tables_excel` (`-Txls`)**: Also write every result table as `.xlsx` (`yes` or `no`, default). Runs before the report is built so its download links point at the spreadsheets.

Both the report entry point (`final_report.html`) and the folders these options affect are described in [Understanding the Output Directory Structure](Output-Structure).

### Optional AI Annotations & Bibliographic Context
All of these are opt-in and have no effect unless `-Lep` / `-llm_endpoint` is provided.

*   **`llm_endpoint` (`-Lep`)**: OpenAI-compatible chat/completions URL. Providing it activates AI annotation of the MultiQC report via `multiqc_ai.py`, with automatic fallback to standard MultiQC on failure. Empty by default.
*   **`llm_model` (`-Lm`)**, **`llm_api_key` (`-Lk`)**, **`llm_context_window` (`-Lcw`)**: model, credentials and context size for that endpoint.
*   **`ai_insights` (`-aii`)**: which AI annotations to generate, as a comma-separated list of `metadata`, `multiqc`, `qualimap`, `design`, `counts`, `qc_pdf`, `dge`, `enrichment`, `literature`; or `all` (default, all nine); or `no` to disable every AI annotation. Each has a 5-minute per-response cap, after which its box reads `ai_insights timeout. Please try again`.
*   **`literature` (`-lit`)** and **`literature_args`  (`-lita`)**: gather bibliographic context for the top DEGs of each comparison from NCBI Gene and PubMed (`yes` or `no`, default). Requires outbound access to `eutils.ncbi.nlm.nih.gov` and gene identifiers NCBI recognises for the organism; set `NCBI_API_KEY` to raise the rate limit from 3 to 10 requests/s.

*For a complete list of all parameters, please run `reanalyzerGSE.sh -h` or consult the `scripts/config_template.yaml` file.*
