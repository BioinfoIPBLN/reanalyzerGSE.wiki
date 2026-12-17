# Pipeline Steps Explained

`reanalyzerGSE` is composed of several discrete steps. You can run the entire pipeline at once or resume from specific steps using the `-Dm` argument.

## Step 1: Download & Preprocessing
*   **1**: Downloads metadata and SRA identifiers from GEO/NCBI. Determines experimental design automatically.
*   **1a**: Downloads the actual raw reads (`.fastq.gz` files) from SRA/ENA in parallel. A GEO sample sequenced in several runs gets all its runs downloaded and merged into one file per mate (the runs are listed in `reads_study_info/srr_runs.txt`); if NCBI returns no run for a sample, the run stops instead of shifting the sample names.
*   **1a_bis**: Optional step to filter out host/contaminant reads (if `-Ar` is provided) by mapping against a specified genome and retaining unmapped reads.
*   **1b**: If providing local data, this step sets up the local raw reads directory and handles initial configurations. For paired-end reads, it checks that the `_1` and `_2` files list the same reads in the same order and re-pairs them with BBTools `repair.sh` if not (`-Rpair`, `auto` by default).
*   **1c**: ENA/SRA accessions (`PRJNA…`, `SRP…`, `SAMN…`, `SRX…`, `SRR…`) instead of a GEO ID: `scripts/ena_metadata.py` reads the runs, samples, layout, organism and study title from the ENA portal, or from NCBI SRA when ENA does not answer or has no runs for an accession, and writes `reads_study_info/ena_run_metadata.tsv`, `ena_samples.tsv`, `samples_info.txt` and the design files (design from `-D`, `auto` or `llm`, as for local reads); non-RNA runs of a BioProject are left out; the runs are downloaded with fastq-dl, which falls back from ENA to NCBI SRA per run, the runs of one sample are merged into one FASTQ per mate, and missing runs are retried once.
*   **1d**: Interactively configures batch effect vectors if `-b yes` is used.
*   **Fastp (within Step 1)**: Performs quality control filtering and/or adapter trimming on the raw reads (if enabled via `-fp`, `-fpa`, `-fpt`). In small RNA mode (`-sR yes`) fastp always runs: adapter trimming (detected plus the known kit adapters, or `small_rna_adapter`; the run stops if most reads stay above the maximum length) and length selection (`small_rna_length`, 15-35 nt by default).
*   **Dry run**: with `-dry yes` the pipeline stops here before any of the above, after validating the input, design, references, databases, tools and R packages, without creating the output folder.

## Step 2: Decontamination (Optional)
If Kraken2 (`-Dk`) or SortMeRNA (`-Ds`) databases are provided:
*   **Kraken2**: Runs in daemon mode for rapid taxonomic classification. Reads are filtered to retain only those mapping to the target organism's taxonomy ID.
*   **SortMeRNA** (v8.0.2): Aligns reads against an rRNA database to filter out ribosomal RNA. Paired-end mates are kept or removed together (`--paired_in`), so the `_1` and `_2` files stay in sync.

## Step 3: Alignment & Quantification
*   **3a**: Prepares the configuration `.ini` files required for `miARma-seq`. Validates the provided annotation and configures parameters. For paired-end reads, it checks the mate order of the final reads again (`-Rpair`), since fastp, host removal, Kraken2 or SortMeRNA may have changed them.
*   **3a/3b in small RNA mode**: no miARma-seq `.ini`; the pipeline builds (or reuses, `-ri`) a bowtie1 index, runs FastQC, aligns the trimmed reads with bowtie1 (`-n 1 -l 20 -e 70 --best -k 1 --nomaqround`, plus `bowtie1_extra_args`) into `miARma_out0/bowtie1_results/`, counts the `miRNA` features of the miRBase GFF3 with featureCounts (`-t miRNA -g Name -O -M -Q 0` by default) into `bowtie1_readcount_results/`, builds the coverage tracks and MultiQC, and with `mirna_novel: yes` runs miRDeep2 (mapper.pl on the pooled reads, miRDeep2.pl with the miRBase mature/hairpin sequences of the species and of the other species) into `miRDeep2_results/`.
*   **3b**: Executes `miARma-seq`, which internally runs FastQC, the chosen aligner (STAR, HISAT2, Kallisto), and the quantifier (featureCounts, with `-featureCounts_extra_args`, by default `-M -C -B -Q 10`).

## Step 4: R Processing & Differential Expression
*   **4**: Executes the core R script (`R_process_reanalyzer_GSE.R`).
    *   Generates count matrices (Raw, TPM, RPKM, CPM).
    *   Filters genes (`filterByExpr` by default) and performs Differential Gene Expression (DGE) analysis with `edgeR` (quasi-likelihood), `DESeq2`, `limma` (voom) or a Wilcoxon rank-sum test, recording the test of each comparison in `DGE/de_methods.txt`.
    *   Runs the DE once per design. A design that groups the samples exactly like an earlier one (whatever its labels or file name, also after the GSM filter or excluded samples) is skipped, with a message in the log. The custom model below keeps every design, so `D1`, `D2`, … keep their numbers.
    *   With `-los`, repeats the DE without each combination of the given samples (`DGE/leave_out/`).
    *   With `design_formula`/`design_contrasts`, fits the custom model (designs `D1`, `D2`, … and covariables `Cov1`, …) and tests each named contrast with the same engine, filter and thresholds, appending the results as further `DGE_analysis_compN` tables (`DGE/custom_model.txt` records the model and the coefficient names).
    *   Generates the PDF containing QC plots (PCA, dispersion, etc.).
    *   Creates Volcano plots and Venn diagrams.
*   **4b**: (Optional) Performs splicing analyses. Supports `saseR` (using BAMs) or `IsoformSwitchAnalyzeR` (requires `kallisto` quantifications). Both use the first design (`design_possible_full*`, in number order).

## Step 5: Time Course Analysis (Optional)
*   If enabled (`-Tc yes`), performs soft-clustering using tools like `Mfuzz` and generates specific time-course contrasts.

## Step 6: Functional Enrichment & Network Analyses (Optional)
*   Runs `clusterProfiler` (ORA of GO, KEGG and Reactome on the DEGs, and GSEA of GO, KEGG and Reactome on every gene tested, ranked by log2FC, unless `clusterProfiler_gsea: no`; WikiPathways, KEGG modules and the disease databases with `clusterProfiler_full: yes`), `autoGO`, and `Panther` to find enriched GO terms, KEGG pathways, and Reactome pathways. In small RNA mode `scripts/R_mirna_targets_enrichment.R` runs instead: the multiMiR targets (`mirna_target_tables`) of the DE miRNAs are tested for GO, KEGG and Reactome over-representation against the targets of every tested miRNA, and the DE miRNAs behind each term are listed. The autoGO/enrichR route queries exactly the databases listed in `-Df` / `-databases_function` — nothing is added automatically.
*   Saves the clusterProfiler GO over-representation and GSEA objects of each comparison in `DGE/clusterProfiler_objects/`.
*   Before the enrichment starts, the KEGG pathway categories and species list that clusterProfiler keeps in `~/.local/share/clusterProfiler/` are compared with the published copies and replaced when they differ. clusterProfiler's own check never updates them, so pathways added to KEGG later got no `category`/`subcategory`. Without internet the cached copies are kept.
*   PANTHER tests that fail with a server or network error (HTTP 5xx, timeouts) are tried once more about a minute after the last test of each gene list, together with the tests of the same annotation set that were skipped after the failure. Each table still missing keeps a `<name>_err.txt` with the reason, and the main log lists them in a warning before the enrichment tables are formatted.
*   Automatically renders `functional_enrichment_report.html` into the `DGE/` folder, an HTML summary of the functional enrichment across all comparisons, with its plot previews and libraries in `functional_enrichment_report_files/` next to it (`report_images: embedded` writes one self-contained file instead), plus the tables-only `functional_enrichment_report_minimal.html`.
*   When an analysis has 0 significant DEGs (FDR < 0.05) across all comparisons, the over-representation analyses (clusterProfiler ORA, autoGO, PANTHER) are skipped; GSEA on all the tested genes and the network analyses still run. The clusterProfiler GSEA then runs only with `-cPf yes`.
*   If `-llm_endpoint` is provided, generates the opt-in AI insights selected with `-ai_insights` (study design, expression landscape from the log2(TPM+0.1) table, per-comparison DEG summaries and enrichment narratives) as `*.ai_insight.md` files in the `DGE/` folder, later injected as boxes into the final report.
*   With `-Ele yes`, or `-Ele auto` and no DEGs at FDR < 0.05 in any comparison, `R_expression_level_enrichment.R` splits the genes that passed the expression filter into fifths by their mean log2(TPM + 1) in each condition and tests the Very_High, High, Low and Very_Low fifths, and the genes of each fifth that are at least two fifths away in every other condition (`_only` sets), for GO, KEGG and Reactome over-representation (the GO and KEGG terms of the annotation for organisms without an annotation package) against the filtered genes. The results go to `final_results_reanalysis*/expression_level_enrichment/` and to a section of `final_report.html`; its log is `expression_level_enrichment.log` in the same folder.
*   If `-Na yes` is provided, executes the integrated functional network analyses pipeline (`R_functional_network_analyses.R`):
    *   **WGCNA**: Runs canonical Weighted Gene Co-expression Network Analysis on the most variable expressed genes (5000 by default, `-Wg`; or on DEGs only if `-Wm degs` is selected), identifies modules and hub genes, and performs comparative GOBP module enrichment.
    *   **GSEA**: Conducts Gene Set Enrichment Analysis across multiple databases (GO, KEGG, Reactome, and MSigDB C2:CP collections) using two ranking metrics (`log2FC` and studentized `FDR`), producing rich output tables and dotplots.
    *   **STRINGdb**: Maps protein-protein interactions (PPI) from significant DEGs, run separately for all, up-regulated, and down-regulated genes, and identifies protein clusters.
    *   **BONOBO**: (If netzoopy is installed) Performs de-novo network inference.

## Step 7: Annotation
*   Takes the tables of significant DEGs and other outputs and appends full gene names/symbols (e.g., mapping ENSEMBL IDs to Gene Symbols). Skipped in small RNA mode, where the miRNA names are the identifiers.
*   Optionally converts lists of DEGs into `.bed` files (`-B yes`) for direct upload into genome browsers.
*   If `-lit yes` is set, queries NCBI Gene and PubMed (E-utilities) for the strongest DEGs in each direction and saves the RefSeq summaries and most recent linked papers into `DGE/literature/`, which becomes a bibliographic context section of the final report.
*   **Human ortholog detection** (if `-od`/`-ortho_detection` is set to anything other than `no`, with `-faa`/`-proteome_faa`): maps the analysed organism's proteins to their **human orthologs** (DIAMOND `DIAMOND_RBH`/`DIAMOND_BH`, or BLAST+ `RBH`/`BH`). The human reference proteome (UniProt UP000005640, reviewed) is downloaded and cached on first use. Results go into `<results>/orthologs_human/` (`orthologs_human.tsv`, `gene_to_human.tsv`, `gene_to_protein.tsv`, `orthologr_pairs_<METHOD>.tsv`, `status.json`). Skipped, with a note, when the organism is already *Homo sapiens*.
*   **ENCODE regulatory lookup** (if `-enc`/`-encode_regulatory` is `yes`): the strongest DEGs of each comparison — translated to their human HGNC symbols via the ortholog map when the organism is not human — are queried against the ENCODE-rE2G element–gene links for candidate regulatory regions, and against ENCODE TF ChIP-seq for the transcription factors binding them. A TF whose own encoding gene (or its ortholog) is itself a DEG in the same comparison is flagged in the `TF_is_DEG` column. Needs outbound access to `www.encodeproject.org`. Results land in `<results>/DGE/encode/` (`biosamples.tsv`, `unmapped.tsv`, `status.json`, and a folder per comparison with `elements.tsv`, `tfs.tsv`, `tf_summary.tsv`, `assays.tsv`) plus a report section.
*   **Transcription factor activity** (if `-tfa`/`-tf_activity` is `yes`): `R_tf_activity.R` scores each TF of CollecTRI in each comparison with decoupleR's univariate linear model, from the signed z of the p-values of its targets, and writes `DGE/tf_activity/` and a section of the report. Human, mouse and rat use their own regulons; other organisms are scored with the human regulons through the ortholog map of `-od`, which runs just before. The network is downloaded from OmniPath once and kept in `reads_study_info/collectri_cache/`.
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

## After the pipeline: meta-analysis of several runs
*   `R_meta_analysis.R` pools one comparison over several finished runs (random effects with I², prediction intervals and leave-one-out, fixed effect, Stouffer), after checking that the studies agree in direction. It runs separately, on the DE tables of the runs; see [Meta-Analysis of Several Runs](Meta-Analysis).
