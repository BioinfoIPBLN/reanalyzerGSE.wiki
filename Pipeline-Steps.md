# Pipeline Steps Explained

`reanalyzerGSE` is composed of several discrete steps. You can run the entire pipeline at once or resume from specific steps using the `-Dm` argument.

## Step 1: Download & Preprocessing
*   **1**: Downloads metadata and SRA identifiers from GEO/NCBI. Determines experimental design automatically.
*   **1a**: Downloads the actual raw reads (`.fastq.gz` files) from SRA/ENA in parallel.
*   **1a_bis**: Optional step to filter out host/contaminant reads (if `-Ar` is provided) by mapping against a specified genome and retaining unmapped reads.
*   **1b**: If providing local data, this step sets up the local raw reads directory and handles initial configurations. For paired-end reads, it checks that the `_1` and `_2` files list the same reads in the same order and re-pairs them with BBTools `repair.sh` if not (`-Rpair`, `auto` by default).
*   **1c**: Handles direct downloads if manual database accessions (like `PRJNA...`) are provided instead of a GEO ID.
*   **1d**: Interactively configures batch effect vectors if `-b yes` is used.
*   **Fastp (within Step 1)**: Performs quality control filtering and/or adapter trimming on the raw reads (if enabled via `-fp`, `-fpa`, `-fpt`).

## Step 2: Decontamination (Optional)
If Kraken2 (`-Dk`) or SortMeRNA (`-Ds`) databases are provided:
*   **Kraken2**: Runs in daemon mode for rapid taxonomic classification. Reads are filtered to retain only those mapping to the target organism's taxonomy ID.
*   **SortMeRNA** (v8.0.1): Aligns reads against an rRNA database to filter out ribosomal RNA. Paired-end mates are kept or removed together (`--paired_in`), so the `_1` and `_2` files stay in sync.

## Step 3: Alignment & Quantification
*   **3a**: Prepares the configuration `.ini` files required for `miARma-seq`. Validates the provided annotation and configures parameters. For paired-end reads, it checks the mate order of the final reads again (`-Rpair`), since fastp, host removal, Kraken2 or SortMeRNA may have changed them.
*   **3b**: Executes `miARma-seq`, which internally runs FastQC, the chosen aligner (STAR, HISAT2, Kallisto), and the quantifier (featureCounts, with `-featureCounts_extra_args`, by default `-M -C -B -Q 10`).

## Step 4: R Processing & Differential Expression
*   **4**: Executes the core R script (`R_process_reanalyzer_GSE.R`).
    *   Generates count matrices (Raw, TPM, RPKM, CPM).
    *   Filters genes (`filterByExpr` by default) and performs Differential Gene Expression (DGE) analysis with `edgeR` (quasi-likelihood), `DESeq2`, `limma` (voom) or a Wilcoxon rank-sum test, recording the test of each comparison in `DGE/de_methods.txt`.
    *   With `-los`, repeats the DE without each combination of the given samples (`DGE/leave_out/`).
    *   Generates the PDF containing QC plots (PCA, dispersion, etc.).
    *   Creates Volcano plots and Venn diagrams.
*   **4b**: (Optional) Performs splicing analyses. Supports `saseR` (using BAMs) or `IsoformSwitchAnalyzeR` (requires `kallisto` quantifications).

## Step 5: Time Course Analysis (Optional)
*   If enabled (`-Tc yes`), performs soft-clustering using tools like `Mfuzz` and generates specific time-course contrasts.

## Step 6: Functional Enrichment & Network Analyses (Optional)
*   Runs `clusterProfiler` (including WikiPathways over-representation and GSEA), `autoGO`, and `Panther` to find enriched GO terms, KEGG pathways, and Reactome pathways. The autoGO/enrichR route queries exactly the databases listed in `-Df` / `-databases_function` — nothing is added automatically.
*   Saves the clusterProfiler GO over-representation and GSEA objects of each comparison in `DGE/clusterProfiler_objects/`.
*   Automatically renders `functional_enrichment_report.html` into the `DGE/` folder, a self-contained HTML summary of the functional enrichment across all comparisons.
*   When an analysis has 0 significant DEGs (FDR < 0.05) across all comparisons, the over-representation analyses (clusterProfiler ORA, autoGO, PANTHER) are skipped; GSEA on all the tested genes and the network analyses still run. The clusterProfiler GSEA then runs only with `-cPf yes`.
*   If `-llm_endpoint` is provided, generates the opt-in AI insights selected with `-ai_insights` (study design, expression landscape from the log2(TPM+0.1) table, per-comparison DEG summaries and enrichment narratives) as `*.ai_insight.md` files in the `DGE/` folder, later injected as boxes into the final report.
*   If `-Na yes` is provided, executes the integrated functional network analyses pipeline (`R_functional_network_analyses.R`):
    *   **WGCNA**: Runs canonical Weighted Gene Co-expression Network Analysis on the most variable expressed genes (5000 by default, `-Wg`; or on DEGs only if `-Wm degs` is selected), identifies modules and hub genes, and performs comparative GOBP module enrichment.
    *   **GSEA**: Conducts Gene Set Enrichment Analysis across multiple databases (GO, KEGG, Reactome, and MSigDB C2:CP collections) using two ranking metrics (`log2FC` and studentized `FDR`), producing rich output tables and dotplots.
    *   **STRINGdb**: Maps protein-protein interactions (PPI) from significant DEGs, run separately for all, up-regulated, and down-regulated genes, and identifies protein clusters.
    *   **BONOBO**: (If netzoopy is installed) Performs de-novo network inference.

## Step 7: Annotation
*   Takes the tables of significant DEGs and other outputs and appends full gene names/symbols (e.g., mapping ENSEMBL IDs to Gene Symbols).
*   Optionally converts lists of DEGs into `.bed` files (`-B yes`) for direct upload into genome browsers.
*   If `-lit yes` is set, queries NCBI Gene and PubMed (E-utilities) for the strongest DEGs in each direction and saves the RefSeq summaries and most recent linked papers into `DGE/literature/`, which becomes a bibliographic context section of the final report.
*   **Human ortholog detection** (if `-od`/`-ortho_detection` is set to anything other than `no`, with `-faa`/`-proteome_faa`): maps the analysed organism's proteins to their **human orthologs** (DIAMOND `DIAMOND_RBH`/`DIAMOND_BH`, or BLAST+ `RBH`/`BH`). The human reference proteome (UniProt UP000005640, reviewed) is downloaded and cached on first use. Results go into `<results>/orthologs_human/` (`orthologs_human.tsv`, `gene_to_human.tsv`, `gene_to_protein.tsv`, `orthologr_pairs_<METHOD>.tsv`, `status.json`). Skipped, with a note, when the organism is already *Homo sapiens*.
*   **ENCODE regulatory lookup** (if `-enc`/`-encode_regulatory` is `yes`): the strongest DEGs of each comparison — translated to their human HGNC symbols via the ortholog map when the organism is not human — are queried against the ENCODE-rE2G element–gene links for candidate regulatory regions, and against ENCODE TF ChIP-seq for the transcription factors binding them. A TF whose own encoding gene (or its ortholog) is itself a DEG in the same comparison is flagged in the `TF_is_DEG` column. Needs outbound access to `www.encodeproject.org`. Results land in `<results>/DGE/encode/` (`biosamples.tsv`, `unmapped.tsv`, `status.json`, and a folder per comparison with `elements.tsv`, `tfs.tsv`, `tf_summary.tsv`, `assays.tsv`) plus a report section.
*   **Dependency**: for a non-human organism, ENCODE **requires** `-od`/`-ortho_detection` (with `-faa`) — ENCODE keys on HGNC symbols, so without the ortholog map the DEGs can't be translated and the step is skipped with a warning.

## Step 8: Final Reporting
*   Renders a preliminary Gantt chart of Steps 1-7 so it is available to the report build.
*   If `-llm_endpoint` is provided, adds the AI annotations that depend on finished QC output: `qualimap_ai.py` annotates the Qualimap reports, and `qc_pdf_ai.py` annotates the QC PDF (using the per-section PDFs in `QC_and_others/sections_norm*/` and the numbers in `QC_and_others/tables/`), producing `*_QC_commented.pdf` and `QC_AI_commentary_slides.pdf`.
*   With `-eDe yes`, writes the exploreDE file `exploreDE/<name>.h5ad`, or one per design when the comparisons come from more than one (`scripts/R_exploreDE_h5ad.R`), from the count tables, the DE tables, the annotation and the clusterProfiler objects of Step 6. If it fails, the error is printed and the run goes on.
*   (Optional) Converts output `.txt`/`.tsv` tables to `.xlsx` if `-Txls yes` is used. This happens *before* the report is built, so the download links in the report point at the spreadsheets.
*   Records the tool and package versions and the reference checksums in `provenance/` (the options of each invocation are recorded there when the run starts).
*   Runs `scripts/sphinx_report.sh`, which compiles all the results into a navigable HTML report under `sphinx_report/` and writes **`final_report.html`** next to it, a copy of `sphinx_report/html/index.html` with its links repointed. Step 9 moves both into the results folder, `final_results_reanalysis0_<OUTPUT_FOLDER_NAME>/`; keep them together, since the links are relative.
*   With `-Tr yes` (default) `scripts/prune_sphinx_html.py` then shrinks the built `sphinx_report/html/` tree: Sphinx copies whole result folders into it, so the copies no page links to are dropped and the linked ones are hard-linked back to their originals. Nothing is lost and every link keeps working.

## Step 9: Cleanup
*   Removes temporary files, decompressed reference indices, and compresses log files.
*   If `-Ti yes` (tidy mode) is enabled, it deletes raw fastq files and converts `.bam` files to compressed `.cram` format to save disk space.
*   The pipeline Gantt chart (`pipeline_gantt_chart.pdf`) is updated to include the elapsed times of all pipeline steps (including Steps 8 and 9) and copied to update the built Sphinx HTML report directory.
