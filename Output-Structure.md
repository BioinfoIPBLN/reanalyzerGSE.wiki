# Understanding the Output Directory Structure

When `reanalyzerGSE` finishes (or while it is still running) it creates a directory tree that organizes downloads, intermediate files and final results.

Assuming you ran the pipeline with `-n MY_PROJECT -o OUTPUT_FOLDER`, everything is generated inside `OUTPUT_FOLDER/MY_PROJECT/`.

## Start here: `final_report.html`

```
OUTPUT_FOLDER/MY_PROJECT/final_results_reanalysis0_<OUTPUT_FOLDER_NAME>/final_report.html
```

**This single file is the entry point to the whole run.** It is a Sphinx-built HTML report with foldable sections, and it links out to everything a user normally needs. Its sections follow the analysis: the sample and condition summary, the comparisons and covariables, the detected layout and strandedness, the preliminary rRNA QC, the alignment summary, the QC PDFs and Qualimap/MultiQC reports, the sample outlier check, the count matrices, the housekeeping genes, the list of comparisons with the test, gene filter and samples used for each, the DEG tables, the volcano plots and Venn diagrams, the leave-out runs, the functional enrichment report, the enrichment by expression level (with `-Ele`), the bibliographic and ENCODE context, the transcription factor activity (with `-tfa`), the `exploreLocalDE` object, the IGV instructions, the pipeline timing and Gantt chart, and the provenance of the run.

The report sits in the results folder, next to the `sphinx_report/` folder it links to (Step 9 moves both there from the project folder; during the run they are at the top level). The links are relative, so keep `final_report.html` and `sphinx_report/` together: to move or share the report, move or archive the whole results folder.

Some of the report sections:
| Section | Output |
| --- | --- |
| Sample outlier check | Per-sample robust z-score of the within-condition correlation, and the genes 2x/4x above or below the other replicates (see `sample_outliers/` below) |
| Differentially Expressed Genes | Comparisons, the test/filter/samples of each (`DGE/de_methods.txt`), and per comparison the number of DEGs at FDR < 0.05, a preview of the annotated DEG table with TPM values, and the up/down counts at nominal p < 0.05 |
| Pipeline timing | Wall-clock duration per step plus the total, and the Gantt chart of the same timeline |
| Provenance | Version, commit and container, the input YAML config, the options of every invocation (downloadable YAML), tool and package versions, reference checksums |
| Genome browser visualization (IGV) | Links to IGV plus a pre-configured `igvShinyApp.R` in the results folder |
| Interactive exploration (exploreDE) | (with `-eDe yes`) Download link for the exploreDE file, a link to FGCZ's exploreDE instance to upload it to, and how to run the app from the reanalyzerGSE image or in R |
| Preliminary rRNA QC | Bowtie2-based rRNA contamination estimate per sample |
| Transcription factor activity | (with `-tfa yes`) The TFs tested and those more and less active per comparison, the heatmap of the scores, and per comparison the bar plot and the 10 TFs with the lowest FDR in each direction with their top targets |
| Functional enrichment by expression level | (with `-Ele`) Per condition, the genes in each expression fifth and in each `_only` set, the significant terms per database and the top 3 terms; the GO BP dot plots of each set with the conditions side by side; links to the tables and the dot plots of every database |

Optional AI insight boxes and a bibliographic context section are injected into this report when `-llm_endpoint` / `-ai_insights` / `-lit` were enabled.

---

## Top level of the project folder

### Metadata and study information

*   **`reads_study_info/`**: all metadata about the study, its samples and the inferred design. This is the folder to read when you want to know what the pipeline *thought* your experiment was.
    *   `samples_info.txt`: the key file mapping sample names, SRR IDs and experimental conditions.
    *   `organism.txt`, `study_title.txt`: detected or provided organism, and the study title.
    *   `design_possible_*.txt`, `design_possible_full_*.txt`: automatically inferred experimental designs.
    *   `phenodata_extracted.txt`, `*_series_matrix.txt.gz`: raw phenotypic data extracted from GEO.
    *   `srr_ids.txt`, `sample_names.txt`: accessions and sample names used for downloading and naming.
    *   `library_layout_info.txt`, `strand_info.txt`: single/paired layout and strandedness per sample.
    *   `covariables.txt`, `batch_vector.txt`, `batch_biological_variables.txt`: covariables and batch vectors entering the DE model.
    *   `alignment_summary.tsv`: per-sample alignment rates, and the reads in each sample's BAM file as a percentage of the reads in its FASTQ file, checked against the expected value (100% when the BAM keeps the unaligned reads, the alignment rate when it holds aligned reads only). Samples more than 1% off are flagged in the terminal and in the HTML report.
    *   `genome_group_assignment.tsv`, `genome_annotation_assignment.tsv`: which sample went to which genome/annotation (see `-rG` below).
    *   `gsm_manual_filter.txt`: samples excluded manually, if any.
    *   `literature_cache/`: cached NCBI Gene/PubMed responses when `-lit` is used.

*   **`strand_info.txt`**: top-level copy of how strandedness was resolved (Salmon library type, the compatible-fragment ratio and the sample used, or the manually provided value).
*   **`phenotypic_data_samples.txt`**, **`possible_designs_all.txt`**: convenience copies of the phenodata and the full list of candidate designs.
*   **`step_times.tsv`**: raw start/end epoch timestamps per step; the source of the timing table and the Gantt chart.

### Provenance

*   **`provenance/`**: how the results were produced (since v4.2.0).
    *   `run_parameters_<YYYYmmdd_HHMMSS>.yaml`: the options in effect at each invocation of the pipeline, with command line, YAML and defaults merged. Give it back to `-options` to repeat the analysis (set `debug_step` to `all` for a full run). `llm_endpoint` and `llm_api_key` are never recorded.
    *   `run_parameters_latest.yaml`: a copy of the most recent one.
    *   `run_history.tsv`: one line per invocation (date, version, commit, step it started from, end step, host, container image, parameters file). A resumed run shows the step it resumed at.
    *   `tool_versions.txt`: pipeline version, commit, the tag or commit the image was built from, container, host, and the versions of the aligners, samtools, featureCounts, fastp, FastQC, MultiQC, R, Python and other tools. Rewritten each time the report is built.
    *   `R_packages.txt`, `python_packages.txt`: versions of the main R/Bioconductor packages and of every Python package.
    *   `reference_checksums.tsv`: MD5 and size of the genome(s), annotation(s), transcripts and other reference files used; Kraken2 databases are listed with size and date only.

### Reads and preprocessing

*   **`raw_reads/`**: the raw `.fastq.gz` files. For local input this holds symlinks or the renamed/subsampled fastqs. With `-Ti yes` these are deleted at the end to save space.
*   **`clean_reads_no_host/`**: (with `-Ar`) reads left after removing those aligning to a host/contaminant genome.
*   **`fastp_out/`**: (with `-fp`, `-fpa`, `-fpt`) fastp `.html` / `.json` QC reports and logs for trimming and filtering.
*   **`raw_reads_k2/`**: (with `-Dk`) Kraken2 classification logs and reports, together with the decontaminated fastqs in `decontaminated/`: the reads assigned to the organism's lineage plus the unclassified ones.
*   **`raw_reads_sortmerna/`**: (with `-Ds`) SortMeRNA output, with the rRNA-depleted reads under `out_noRNA/`. The folder is named after the reads SortMeRNA starts from: `clean_reads_no_host_sortmerna/` after host removal (`-Ar`), and `raw_reads_k2/decontaminated_sortmerna/` after Kraken2 decontamination.
*   **`repair_pairs/`**: (paired-end, with `-Rpair auto` or `yes`) `repair_summary.txt` with the singletons removed per stage and sample, a `repair.sh` log per re-paired sample, and `checked_reads.txt`, the fingerprint of the reads last checked, so unchanged reads are not checked twice.
*   **`preliminar_rrna_qc/`**: rRNA contamination screen — R1 reads mapped against rRNA references with Bowtie2.
    *   `rRNA_mapping_summary_R1.tsv`: per-sample rRNA mapping rates.
    *   `rRNA_mapping_barplot.html`: interactive barplot of the same, linked from the report.
*   **`strand_prediction/salmon_out/`**: the Salmon run used to predict strandedness when it was not provided.
*   **`reads_group0/`, `reads_group1/`, …**: (with `-rG`) the per-genome-group read subsets.
*   **`indexes/`**: generated aligner indices (STAR, HISAT2, Kallisto, Bowtie2), rRNA/SortMeRNA indices and any decompressed references. Removed in Step 9 when tidying.

### Alignment, quantification and aggregated QC

*   **`miARma_out0/`** (and `out1`, `out2`… one per annotation given to `-a`; `miARma_out_genome*/` for `-rG` groups): the working directory for alignment and quantification driven by miARma-seq.
    *   `Pre_fastqc_results/`: FastQC on the reads before alignment, plus `list_of_files.txt`.
    *   `star_results/` (or `hisat2_results`, `kallisto_results`, `salmon_results`): BAM/CRAM alignments, aligner logs, BigWig coverage tracks (unless `bigwig: no`), and the Qualimap output in `bamqc_results/`, `rnaseqqc_results/` and `multibamqc_results/multisampleBamQcReport.html`. With `-Ti yes` the `.bam` files are converted to `.cram` (see `conversion_bam_to_cram.txt`). With `-Su yes` the unaligned reads are saved here too: `<sample>_no_aligned*.fastq.gz` from hisat2, `<sample>_STAR_Unmapped.out.mate*.gz` from STAR.
    *   `featurecounts_results/`: the raw per-sample count tables (`.tab`) from featureCounts.
    *   `Post_fastqc_results/`: FastQC after processing.
    *   `miARma_stat0.log`, `miARma_logfile0.log`: miARma-seq execution logs.
*   **`multiqc_out/`**: the aggregated QC report across fastp, FastQC, the aligner, featureCounts and Qualimap.
    *   `multiqc_report.html`: the MultiQC report. With `-llm_endpoint` and `multiqc` among `-ai_insights`, each section carries an AI annotation injected by `multiqc_ai.py`; on any failure the pipeline falls back to standard MultiQC.
    *   `multiqc.log`: the MultiQC / wrapper log.
*   **`miarma0.ini`**, **`miarma_genome0.ini`**: the generated miARma configuration files, useful for reproducing a run.

### The report build

*   **`sphinx_report/`** and **`final_report.html`**: built here in Step 8, then moved into the results folder in Step 9 (see *Start here*). With `-Tr yes` (default), the pipeline shrinks `sphinx_report/html/` at the end by dropping the copies no page links to.

### Logs

*   **`R_process_reanalyzer.log`**, **`R_qc_figs.log`**, **`R_qc_figs_adjusted.log`**, **`R_convert_tables.log`**: execution of the R scripts for downstream analysis, QC plotting and table conversion. Each begins with the exact command line used.
*   **`fastq_dl_log_parallel.txt`**: GNU parallel job log for the download step.

---

## `final_results_reanalysis0_<OUTPUT_FOLDER_NAME>/`

During the run it is named `final_results_reanalysis0`; in Step 9 it is renamed with the basename of the output folder appended. One folder per annotation, so multiple `-a` files give `final_results_reanalysis1_…`.

### Count matrices (folder root)

*   `Raw_counts_genes.txt`: aggregated raw read counts, all genes × all samples.
*   `TPM_counts_genes.txt`, `RPKM_counts_genes.txt`, `CPM_counts_genes.txt`: normalized matrices.
*   `*_counts_genes_categ.txt`: the same matrices with gene annotation/category columns appended.
*   `TPM_counts_genes_log2_1_categ.txt`: the log2(TPM+1) table (also the input to the `counts` AI insight).
*   `counts_adjusted.txt` and `{TPM,RPKM,CPM}_counts_adjusted_genes.txt`: batch/covariable-adjusted counts, when `-C` or batch correction was used.
*   `expression_merged_{TPM,RPKM,CPM}.txt`: merged expression tables across comparisons.
*   `*_annotation.txt`: gene annotation tables accompanying the matrices.
*   `igvShinyApp.R`: a ready-to-run R Shiny IGV app, with the reference genome, annotation and BigWig folder pre-filled from this run. The paths are relative to the app's folder, so the app also works outside the container as long as the results and the input files keep their relative locations. With `-rG` an `igvShinyApp_README.txt` documents the single-reference limitation.

### `QC_and_others/`

Review this folder first.

*   `<MY_PROJECT>_norm_QC.pdf`: the main QC PDF — sample table, density plots, boxplots, library sizes, alignment categories, correlation, MDS/PCoA, PCA, heatmaps, dendrograms (leaves numbered as in the sample table when any sample name is longer than 25 characters), top overrepresented genes, condition scatter, gene-body coverage and edgeR's biological coefficient of variation (BCV) plot. Two sentences at the bottom of each page say what it shows and what to look for. A second `<MY_PROJECT>_adjusted_QC.pdf` is produced when adjusted counts exist.
*   `README_QC_<MY_PROJECT>_<norm|adjusted>.txt`: the blocks of each QC PDF in order, one sentence each; only the blocks actually produced are listed.
*   `sample_outliers/`: the sample outlier check. `sample_outlier_summary_<norm|adjusted>.tsv` has one row per sample: the median Pearson correlation of its log2-CPM with the other samples of its condition, as a robust z-score (flagged `outlier` at z <= -3, `check` at z <= -2), and the number of genes at least 2x or 4x above the highest, or below the lowest, of the other replicates. The gene lists behind those counts are in `genes_<norm|adjusted>/`, and `README_sample_outliers_<norm|adjusted>.txt` defines every column. No sample is removed automatically; `-pR` does that, and `-los auto` reruns the DE without the flagged samples.
*   `tables/` (and `tables_adjusted/` for the adjusted QC PDF): the numbers behind every figure in that PDF, as flat TSVs (`00_sample_targets.tsv`, `01_density_metrics.tsv`, `02_boxplots_*.tsv`, `03_library_sizes.tsv`, `04_alignment_categories.tsv`, `05_*_correlation.tsv`, `06_mds_coordinates.tsv`, `07_pca_coordinates.tsv`, `07_pca_variance.tsv`, `08_top250_variable_genes.tsv`, `09_dendrogram_distances.tsv`, `10_top_overrepresented_genes.tsv`, `11_top100_spearman_corr.tsv`, `12_condition_pairwise_means.tsv`, `13_gene_body_coverage.tsv`, `14_dispersion.tsv` with the common, trended and gene-wise BCV). Use these instead of reading values off the plots.
*   `sections_norm/` (and `sections_adjusted/`): the same QC PDF split into one PDF per section, generated when AI commentary on the QC PDF is requested.
*   `<MY_PROJECT>_norm_QC_commented.pdf` and `QC_AI_commentary_slides.pdf`: the AI-annotated QC PDF and its commentary slides, when `qc_pdf` is among `-ai_insights`.
*   `pipeline_gantt_chart.pdf`: visual timeline of the pipeline steps. It is refreshed at the very end of Step 9 so that it also covers Steps 8 and 9, and the copy inside the built report is updated too.
*   `reads_numbers.txt`: read counts surviving each stage.
*   `targets_info_file.txt`: the targets/design table actually used by edgeR/DESeq2.
*   `qualimap_rnaseqqc_results/`: Qualimap RNA-seq QC collected for the report.
*   `globalenvir.qs2`, `final_eset_object.qs2`: saved R environment and expression-set objects, reused by the QC and downstream scripts.

### `DGE/` — differential expression, enrichment and networks

*   `list_comp.txt`: the list of comparisons that were run.
*   `de_methods.txt`: one row per comparison with the contrast, the test actually used (engine, model formula with any covariables, fold-change threshold), the gene filter, the number of samples per condition (since v4.2.0) and the BCV: edgeR's common biological coefficient of variation estimated from the replicates in the model (edgeR's estimate also for the other engines), or the `fixed_bcv` value for a comparison with a single sample; comparisons with a single sample and no `fixed_bcv` value are listed as log2 fold change only.
*   `DGE_analysis_comp1.txt`, `comp2.txt`, …: the main results table per comparison. Columns: `Gene_ID`, `Length`, `logFC<A>__VS__<B>` (positive = higher in A), `logCPM`, the test statistic of the engine (`F` for edgeR quasi-likelihood, `stat` for DESeq2, `t` for limma, `W` for Wilcoxon; none for edgeR exactTest), `PValue` and `FDR`, `logFC_SE`, plus `shrunkLFC` with `-Des DESeq2 -lfS yes` and `DESeq2_excluded` with `-Des DESeq2`, and `Replicate_outlier`. `logFC_SE` is the standard error of the log2 fold change: DESeq2's `lfcSE`, limma's standard error from the moderated variance, the standard error of the difference of the mean log2-CPM for `wilcoxon`, and for edgeR, which gives none, the |log2FC| divided by the normal quantile of the p-value of the test against no change (also with `-lfc`). It makes the tables of different runs poolable (see [Meta-Analysis](Meta-Analysis)). Where DESeq2 gives no FDR (genes removed by its independent filtering, which keep their p-value) or no p-value either (genes with a sample whose Cook's distance marks it as an outlier), the table has 1 instead, so these genes count as not significant; `DESeq2_excluded` tells them apart: `independent_filtering`, `cooks_outlier`, `zero_counts` or `no`. A `cooks_outlier` gene was not tested, so it may have a large log2FC with PValue 1. `Replicate_outlier` names each sample of the two groups whose log2-CPM for the gene is at least 2x above the highest (`up`) or below the lowest (`down`) of the other samples of its group, with the high side above about 10 reads at the median library size, and reads `no` otherwise. It is the same rule as the sample outlier check of the QC report, applied to groups of 3 or more samples. A DEG listed there may rest on one sample. Custom-contrast tables (`design_formula`) do not have it.
*   `DGE_analysis_comp1_merged_{RPKM,TPM,CPM}.txt`, …: the same table merged with the expression of the samples of that comparison and with the annotation (GTF attributes, coordinates, and GO/KEGG terms when available).
*   `DGE_analysis_comp1.qs2`, …: the R environment of each comparison, reused by the leave-out runs and the time-course step.
*   Filtered DEG lists per comparison, in both `_pval_05` and `_fdr_05` flavours, and split by direction:
    `*_fdr_05.txt`, `*_fdr_05_logpos.txt`, `*_fdr_05_logneg.txt`, and a `*_Gene_IDs.txt` variant of each carrying identifiers only (handy as input to external tools).
*   `Volcano_plot_*.pdf`: volcano plot per comparison.
*   `venn_diagrams.tar`: overlap between comparisons — `Venn_diagram_complete.svg` / `.txt` (all comparisons, up to 7, with the genes of every region) and `Venn_diagram_combn_*.png` (every set of 4). `list_combn.txt`, next to the archive, gives the comparisons in each set. The report shows them and links the archive.
*   `leave_out/`: (with `-los`/`leave_out_samples`) the DE repeated without each non-empty combination of the given samples (at most 63 runs), for comparison only. `leave_out_summary.tsv` has one row per run and comparison (DEGs up/down, DEGs kept, lost and gained against the main run, sign flips, logFC correlation); `without_<samples>/` holds each run's full DE tables (`comp<N>_DE_table.tsv`, the same columns as the main `DGE_analysis_comp<N>.txt`), the lost and gained genes (`comp<N>_changes.tsv`), and the MDS/PCoA, PCA and dendrograms of the remaining samples (`QC_norm.pdf`, and `QC_adjusted.pdf` from counts adjusted again without the left-out samples when the main run adjusted them), all linked from the report; a condition left with one sample is tested at the `fixed_bcv` value when one applies; `stable_DEGs_comp<N>.tsv` and `stable_DEGs_summary.tsv` give the main-run DEGs that stay significant in every run; `README_leave_out.txt` explains every column.
*   `HK_genes_normfinder_*`, `HK_genes_rho_*`, `HK_genes_combined_*`: candidate housekeeping genes ranked by NormFinder, by rho and combined (the report shows the top 10).
*   `clusterProfiler_objects/`: the clusterProfiler GO results as R objects, one `DGE_analysis_comp1.qs2`, … per comparison (read with `qs2::qs_read()`). Each is a list with `ora$BP`, `ora$MF` and `ora$CC`, each holding `upGenes`, `downGenes` and `bothGenes` (`enrichResult`, DEGs at FDR < 0.05), and `gsea$BP`, `gsea$MF` and `gsea$CC` (`gseaResult`). For human and mouse they come from `enrichGO`/`gseGO`, and the GSEA ones only with `-cPf yes`. For other organisms they come from `enricher`/`GSEA` on the GO terms of the annotation, using the `_expr_2` results: parent terms included, and the annotated expressed genes as background. They feed the exploreDE file and stay in place after Step 9.
*   `functional_enrichment_report.html`: a self-contained HTML report summarizing all GO, KEGG, Reactome and WikiPathways enrichment for every comparison. `functional_enrichment_report_minimal.html` is a lighter tables-only version for runs with many comparisons.
*   Per-comparison enrichment folders:
    *   `DGE_analysis_comp1_funct_enrich_clusterProfiler/`: clusterProfiler results, with `go_figs/`, `kegg_paths_snapshots/` (KEGG pathway maps coloured by the fold change of the genes) and `reactome_paths_snapshots/`. `universe.txt` records the background used (`detected` or `all` genes, and how many). Over-representation runs on each DEG list; GSEA runs only on the full ranked gene list, never on a DEG list, with `-cPf yes`.
    *   `DGE_analysis_comp1_funct_enrichment/`: autoGO/enrichR results, with `enrichment_tables/`.
    *   `DGE_analysis_comp1_funct_enrichment_panther/`: PANTHER results.
    *   Which databases are queried by the autoGO/enrichR route is **exactly** the list in `-Df` / `-databases_function`; nothing is auto-added.
    *   `<GO table>_revigo.pdf`: next to each GO table of clusterProfiler (over-representation and GSEA, per ontology) and autoGO, a REVIGO summary of its significant terms (adjusted p < 0.05, at most the 500 with the lowest p-value): treemap, scatter plot, similarity heatmap and word cloud, grouping the terms at the `-rev` similarity threshold. Tables with fewer than 3 significant terms get none. The enrichment report shows them under REVIGO Semantic Similarity.
    *   `GO_description_*` (only with `-cPd yes`): descriptive GO tables of each gene list, with no test. `GO_description_level_<2-6>_<list>_groupGO_<BP|MF|CC>.txt` count its genes in each term of that GO level (groupGO), and `GO_description_all_<list>_<BP|MF|CC>.txt` give every GO term of its genes with the term's level and genes.
    *   In Step 9 these folders are archived into **`funct_enrichment_analyses.tar.gz`** and removed, so unpack that archive if you need the detailed per-comparison output.
*   `*.automatically_extracted_GO_terms.txt` / `*.automatically_extracted_KEGG_terms.txt`: term mappings pulled from a custom annotation, for non-model organisms.
*   `network_analyses/`: (with `-Na yes`) note that this sits **inside `DGE/`**.
    *   `WGCNA_*`: modules, module/trait correlations, hub genes and connectivity, and comparative GOBP module enrichment (`WGCNA_module_enrichment_GOBP_*`). Runs on all expressed genes, or on DEGs only with `-Wm degs`, keeping in either case only the most variable genes (`-Wg`/`wgcna_max_genes`, 5000 by default, 0 for all), which are also the background of the module enrichment. `WGCNA_hub_genes_connectivity_*.txt` has `kTotal`, `kWithin`, `kOut`, `kDiff` and `kME` (correlation with the module eigengene) for every gene; `WGCNA_top10_hub_genes_*.txt` has the 10 genes with the highest `kWithin` per module. The grey module (genes not assigned to any module) has no hubs and is left out of that table.
    *   `GSEA/<metric>/`: GSEA tables and dotplots per database (`GSEA_GO_BP`, `GSEA_GO_MF`, `GSEA_GO_CC`, `GSEA_KEGG`, `GSEA_Reactome`, `GSEA_MSigDB_CP`, `GSEA_MSigDB_Reactome`), under one subfolder per ranking metric (`log2FC` and studentized `FDR`).
    *   `STRINGdb_*`: PPI mapping, interaction tables, PPI enrichment tests and protein clusters, run separately for all, up- and down-regulated genes.
    *   `BONOBO/results_*/`: de-novo network inference, when netzoopy/BONOBO is available.
    *   `network_analyses_funct_enrichment.log`: the log for all of the above.
*   `*.ai_insight.md`: the raw AI insight texts (design, counts, per-comparison DGE, enrichment, literature) that get injected as boxes into `final_report.html`.
*   `literature/`: (with `-lit yes`) bibliographic context per comparison — `status.json` plus a folder per comparison with `for_llm.txt` and `pmids.txt`, built from NCBI Gene RefSeq summaries and recent linked PubMed papers.
*   `encode/`: (with `-enc`/`-encode_regulatory`) the ENCODE regulatory lookup for each comparison:
    *   `biosamples.tsv` — the ENCODE rE2G annotation(s) used (`accession`, `biosample`, `file`, `genes`, `elements`).
    *   `unmapped.tsv` — DEGs with no usable human symbol (not queried).
    *   `status.json` — parameters (`organism`, `genes_per_sense`, `fdr`, `max_elements_per_gene`, `extra_assays`) and a per-comparison summary (`elements`, `tfs`, `tf_is_deg`, `usable`).
    *   `<comparison>/elements.tsv` — regulatory elements per DEG.
    *   `<comparison>/tfs.tsv` — ENCODE TF ChIP-seq peaks per element.
    *   `<comparison>/tf_summary.tsv` — one row per TF, with its DEG status (`TF_is_DEG`).
    *   `<comparison>/assays.tsv` — other ENCODE assays over the same regions (when enabled).
*   `tf_activity/`: (with `-tfa`/`-tf_activity yes`) the transcription factor activity of each comparison:
    *   `tf_activity_summary.tsv` — per comparison, the statistic used, the genes scored and those that are CollecTRI targets, the TFs tested, and those higher and lower at FDR < 0.05.
    *   `tf_activity_<comparison>.tsv` — every TF tested: `score` (t-value of decoupleR's univariate linear model; positive = more active in the first condition), `p_value`, `FDR` (within the comparison), `direction`, `targets_measured`, and `top_targets`, the five targets that weigh most in the score with their log2FC.
    *   `tf_activity_all.tsv` and `tf_activity_score_matrix.tsv` — every comparison in one table, and the scores as TF × comparison.
    *   `tf_activity_barplots.pdf`, `tf_activity_<comparison>.png` — the 15 highest and lowest scores of each comparison; `tf_activity_heatmap.pdf/.png` — with two or more comparisons, the TFs with FDR < 0.05 in any of them.
    *   `tf_activity_info.txt` (the network, its date and the status, read by the report), `README_tf_activity.txt`, `tf_activity.log` and OmniPath's `omnipathr-log/`.

### `orthologs_human/` (with `-od`/`-ortho_detection`)

Top-level folder of `<results>/` holding the human-ortholog mapping (all tab-separated):
*   `orthologs_human.tsv` — the detected pairs: query organism's proteins → human proteins/symbols (main lookup table).
*   `gene_to_human.tsv` — `query_gene → human_symbol` (+ human gene id) map; read by the ENCODE step to translate DEGs.
*   `gene_to_protein.tsv` — `query_gene → query_protein` mapping.
*   `orthologr_pairs_<METHOD>.tsv` — the raw reciprocal-best-hit / best-hit pair file from orthologr (e.g. `orthologr_pairs_DIAMOND_RBH.tsv`).
*   `status.json` — parameters used (`organism`, `method`, `eval`, `sensitivity_mode`, `min_identity`, query/human proteome paths) and counts (`pairs`, `genes_with_ortholog`, `usable`).

### Caches under `reads_study_info/`
*   `reads_study_info/orthologs_cache/` — cached human reference proteome (`human_reference_proteome_uniprot.faa.gz`), the DIAMOND/BLAST working databases, and the cached ortholog pairs (reused on re-run; pass `--force` to re-search).
*   `reads_study_info/encode_cache/` — cached ENCODE element-region / TF responses (per-region JSON); on a re-run only newly-requested regions are fetched.
*   `reads_study_info/collectri_cache/` — the CollecTRI network (`collectri_<human|mouse|rat>.tsv`) used by `-tfa`; delete it to download a newer one.
*   These live in the **project folder** (per run), so re-runs of the same project reuse them.

### Other optional result folders

*   **`violin/`**: (when `-g` lists genes of interest) barplots and violin plots of those genes' expression, as both `.pdf` and interactive self-contained `.html`. Filenames encode the statistical test attempted (`_violin_ttest_`, `_violin_wilcoxtest_`, `_violin_kruskaltest_`); read `readme.txt` first — a plot that does not show the statistics named in its title means the test was not applicable to that distribution. `label_samples.txt` maps the sample labels used.
*   **`deconvolution/`**: (when deconvolution is enabled) `BisqueRNA_results.txt`, `BisqueRNA_results.qs2` and `BisqueRNA_barplot.pdf` with estimated cell-type proportions.
*   **`saseR_splicing/`** or **`IsoformSwitchAnalyzeR/`**: (with `-sO`) alternative splicing from BAMs (saseR), or isoform switching from kallisto quantifications.
*   **`exploreDE/`**: (with `-eDe yes`) `<name>.h5ad`, the file to open in the [exploreDE](https://github.com/fgcz/exploreDE) Shiny app, and `exploreDE_h5ad.log`. When the comparisons come from more than one design (several `design_possible_full*` files), there is one file per design instead, `<name>_condition.h5ad`, `<name>_condition_2.h5ad`, …, each with the comparisons of that design and the samples grouped by it. A file holds the raw counts, the TMM-normalised CPM, its log2(CPM + 1) and the TPM of the genes kept by the expression filter, the groups of every design (and the batch) of each sample, the gene names, descriptions (for non-model organisms, from the `product`, `description` or `Note` attribute of the annotation) and GO terms, the DE table of every comparison (named `<A>_vs_<B>`), and the ORA and GSEA results with adjusted p ≤ 0.05 from `DGE/clusterProfiler_objects/`. The report says how to open it.
*   **`expression_level_enrichment/`**: (with `-Ele yes`, or `-Ele auto` and no DEGs) the functional enrichment of the genes grouped by expression level in each condition. `expression_level_sets.tsv` has every filtered gene with its mean log2(TPM + 1), fifth (`level_<condition>`) and `_only` flag in each condition. `expression_level_summary.tsv` has one row per condition, set and database: the genes in the set and in the annotation, the terms tested and significant, the top 3 terms and the status (`ok`, `not tested` for sets of fewer than 10 genes, or the error). `expression_level_enrichment_significant.tsv` lists every significant term (adjusted p < 0.05 and 3 or more genes), and `tables/<condition>__<set>__<database>.tsv` every term tested. `dotplots_<set>.pdf` has one page per database with the top 10 terms of each condition (only for sets with significant terms), and `dotplot_<set>_GO_BP.png` is the GO BP page shown in the report. `expression_level_info.txt` records the trigger, background and status read by the report, `README_expression_level.txt` explains every file, and `expression_level_enrichment.log` is the log.
*   **`time_course_analyses/`**: (with `-Tc yes`) `DGE_limma_timecourse_T*_vs_T*.txt` contrasts and Mfuzz soft-clustering output (`mfuzz_plots.pdf`, `mfuzz_std_plot.pdf`, `mfuzz_cselection_plot.pdf`, `mfuzz_clusters_PCA.pdf`, `mfuzz_clusters_corrplot*.pdf`, `mfuzz_elements_clusters.txt`), plus its own enrichment folders (also archived into `funct_enrichment_analyses.tar.gz` in Step 9).

---

## Microarray and single-cell studies

Everything above describes the **bulk RNA-seq route**. When the input GEO entry is detected as a microarray or a single-cell study, `reanalyzerGSE` hands the run to a dedicated template script and then stops, so the output is much smaller. Results go into `final_results_reanalysis/`.

Both scripts are explicitly templates. They cover the most frequent platforms and a well-formed GEO layout but error due to different platforms may still be expected.

### Microarrays (`R_process_reanalyzer_GSE_microarrays.R`)

`OUTPUT_FOLDER/MY_PROJECT/final_results_reanalysis/`

*   `Expr_matrix_marray.txt`: the normalized expression matrix, probes x samples.
*   `QC_and_others/final_eset_object.qs2`: the `ExpressionSet` after normalization, for further work in R.
*   `QC_and_others/QC_box_whisker_plot.pdf`, `QC_expr_distribution.pdf`, `QC_mean_variance_trend.pdf`, `QC_umap_plot_multidimensional_scaling.pdf`: the four QC figures for this route.
*   Metadata (`samples_info.txt`, `phenodata_extracted.txt`, `design_possible_full_1.txt`) is written as in the bulk route.

### Single-cell (`R_process_reanalyzer_GSE_single_cell.R`)

`OUTPUT_FOLDER/MY_PROJECT/final_results_reanalysis/`

*   `Norm_counts_genes.txt`: normalized counts, for an estimated bulk profile obtained by averaging across cells.
*   `readme.txt`: read this first — it states what the script actually did and its limitations.
*   `<gene>_barplot_custom_design_*.pdf`, `<gene>_violin_custom_design_*.pdf` and `*_label_samples.pdf` for the genes given in `-g`, plus `label_samples.txt`.
*   `violin_stats/`: the same violin plots with statistical tests attempted (`_violin_ttest_`, `_violin_wilcoxtest_`, `_violin_kruskaltest_`), with their own `readme.txt`.

---

## Notes on options that may affect the layout

*   **`-Ti yes`** (tidy for storage): raw fastqs are deleted, `.bam` files are converted to `.cram` (`conversion_bam_to_cram.txt` records the reference used and the command to reverse it), `indexes/` is removed and logs are compressed.
*   **`-Txls yes`**: every result table is additionally written as `.xlsx`. This runs in Step 8 *before* the report is built, so the download links in `final_report.html` point at the spreadsheets.
*   **`-Tr no`**: keeps the un-pruned `sphinx_report/html/` tree, which duplicates most of the analysis and is considerably larger.
*   **`-rG`** (genome groups): adds `reads_group*/` and `miARma_out_genome*/`, and records the mapping in `reads_study_info/genome_group_assignment.tsv`. The per-group count tables are merged into one matrix, so `final_results_reanalysis0_*/`, the DE analysis and the report are produced once for the whole cohort as usual. Qualimap's multi-sample BAM QC stays one per group: `miARma_out0/<aligner>_results/multibamqc_by_group/multibamqc_<group>/` links to each group's report, and the final report links each of them.
*   **`-a` with several annotations**: one `miARma_out<N>/` and one `final_results_reanalysis<N>_*/` per annotation.
*   **`-llm_endpoint` + `-ai_insights`**: adds AI annotations to the MultiQC report, the Qualimap reports and the QC PDF, and injects insight boxes into `final_report.html` from the `*.ai_insight.md` files. All are opt-in and skipped entirely without `-llm_endpoint`.

---
*For further assistance, please refer to the [main repository README](https://github.com/BioinfoIPBLN/reanalyzerGSE) or open an [issue](https://github.com/BioinfoIPBLN/reanalyzerGSE/issues).*
