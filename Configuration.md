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
*   **`repair_pairs` (`-Rpair`)**: paired-end reads only. `auto` (default) compares the read names of the `_1` and `_2` files of every sample, record by record, and re-pairs with BBTools `repair.sh` the samples whose mates are out of order or missing, as happens when a filter runs on each mate separately. The check runs on the local input before any processing, and again on the final reads right before the alignment, after fastp, host removal, Kraken2 and SortMeRNA, unless the reads are unchanged since the last check. `yes` re-pairs every sample at both points without checking; `no` skips both. The re-paired reads replace the ones used and stored in the output folder (the input files are not modified), singletons are removed, and the counts go to `repair_pairs/`. `compression_level` (`-cG`) sets the gzip level of the re-paired local input.

### Reference Genomes & Databases
*   **`reference_genome` (`-r`)**: Absolute path to the reference genome `.fasta` or `.gz` file.
*   **`annotation` (`-a`)**: Absolute path to the reference annotation `.gtf` file. You can provide multiple files separated by commas.
*   **`kraken2_databases` (`-Dk`)**: Comma-separated list of Kraken2 database folders for read decontamination.
*   **`sortmerna_databases` (`-Ds`)**: Path to a SortMeRNA database for rRNA removal, e.g. `smr_v6.0.2_sensitive_db.fasta` from the [SortMeRNA v8.0.0 release](https://github.com/sortmerna/sortmerna/releases/tag/v8.0.0) (the pipeline prints the download command when the file is missing). Older `smr_v4.3_*` databases still work.
*   **`reference_genome_index` (`-ri`)**: Reuse an already-built aligner index instead of building one.
*   **`reference_genome_groups` (`-rG`)**: Align different subsets of samples to *different* genomes, as semicolon-separated `label:regex:fasta` triplets. Requires a single annotation, so all samples end up in one shared feature space and the differential expression, enrichment and report still run once over the whole cohort. Incompatible with `-ri` and with the kallisto aligner. See the [README](https://github.com/BioinfoIPBLN/reanalyzerGSE#aligning-different-samples-to-different-reference-genomes) for the caveats.
*   **`databases_function` (`-Df`)**: Comma-separated list of the **exact** databases used for the autoGO/enrichR functional enrichment of DEGs. This is the complete set — nothing is auto-added, so include pathway sets (`Reactome_2022`, `KEGG_2021_Mouse`, `WikiPathways_2019_Mouse`, …) yourself if you want them. Default: the three GO 2025 collections.

### Human Orthologs & ENCODE Regulatory Context (non-human support)

These options translate your organism's proteins to **HUMAN HGNC symbols** and then look the DEGs up in ENCODE for their regulatory regions and binding transcription factors. They are all opt-in and off by default; they need outbound internet access to `rest.uniprot.org` and `www.encodeproject.org`.

*   **`proteome_faa` (`-faa`)**: absolute path to the analysed organism's protein FASTA (`.faa` or `.faa.gz`). Required by `ortho_detection`. Its identifiers must match the `protein_id` attributes in the annotation, or the headers must carry a gene identifier (`GN=`, `gene_symbol:`, `gene=`, `[gene=...]`). For a mouse run, the Ensembl `*.pep.all.fa` works directly.
*   **`ortho_detection` (`-od`)**: detect the **human** orthologs of the organism's proteins. One of `no` (default), `DIAMOND_RBH`, `DIAMOND_BH`, `RBH`, `BH`. Any value other than `no` activates the step (requires `proteome_faa`) and writes results into `<results>/orthologs_human/`. `DIAMOND_*` is the recommended, practical choice; `RBH`/`BH` use BLAST+ and are far slower. Skipped, with a note, when the organism already is *Homo sapiens*.
*   **`ortho_human_proteome` (`-odH`)**: human reference proteome to detect orthologs against. Empty (default) = the UniProt human reference proteome (**UP000005640, reviewed**) is downloaded once and cached. Whatever is used must carry gene symbols, because ENCODE keys on HGNC symbols.
*   **`ortho_detection_args` (`-oda`)**: args passed to `ortho_human.py` (default `--sensitivity-mode fast`): `--eval 1E-5`, `--sensitivity-mode MODE` (`fast`, `mid-sensitive`, `sensitive`, `very-sensitive`, `ultra-sensitive`), `--min-identity N`, `--force` (re-search instead of reusing cached pairs), `--keep-work`.
*   **`encode_regulatory` (`-enc`)**: look the DEGs up in ENCODE (`yes` or `no`, default) via the ENCODE-rE2G element-gene links and ENCODE TF ChIP-seq. For non-human organisms this requires `ortho_detection` (ENCODE needs HGNC symbols). Results land in `<results>/DGE/encode/` plus a report section. Needs outbound access to `www.encodeproject.org`.
*   **`encode_args` (`-enca`)**: args passed to `encode_regulatory.py` (default `--genes-per-sense 25 --biosample K562`): `--biosample TERM[,TERM]` (choose one close to your tissue; run with `--list-biosamples` to see them), `--re2g-accession ENCSR...`, `--re2g-file ENCFF...`, `--genes-per-sense N` (top N DEGs per direction, ranked by FDR), `--fdr F`, `--max-elements-per-gene N`, `--max-regions N` (hard cap on the per-region HTTP requests, default 1500), `--extra-assays "…"` (default `DNase-seq,ATAC-seq,Histone ChIP-seq`; empty string for TF ChIP-seq only), `--pause S`, `--list-biosamples`.

### Metadata & Experimental Design
*   **`organism` (`-O`)**: The scientific name of the organism (e.g., `Homo_sapiens`). If not provided for local data, an interactive prompt will ask for it.
*   **`design_custom_local` (`-D`)**: Manually specify the experimental design for local data (comma-separated list matching the sample order).
*   **`covariables` (`-C`)** / **`covariables_format` (`-Cf`)**: covariables of the differential expression model, one comma-separated list per covariable (one value per sample, in the order of `samples_info.txt`), several separated by `;`, e.g. `"1,1,2,2;F,M,F,M"` with `-Cf "num;fact"`. A covariable that is constant or confounded with the condition in a design is left out of that design, with a note in the log. Without `-C`, a batch vector given with `-b yes` is used as a factor covariable unless it is confounded with the condition.

### Processing & Performance
*   **`aligner` (`-A`)**: The alignment software to use (`star`, `hisat2`, or `kallisto`). Default is `star`.

#### BAM Filtering, featureCounts & Aligner Arguments
*   **`bam_mapq_threshold` (`-mQ`)**: min MAPQ for `samtools view -q` when building the BAM (0 = no filter, default). **Note:** the featureCounts MAPQ cutoff is separate — it is the `-Q` inside `featureCounts_extra_args`.
*   **`bam_exclude_flags` (`-Fex`) / `bam_require_flags` (`-Freq`)**: `samtools -F` / `-f` flag filtering (e.g. `4` unmapped, `2308` unmapped+secondary+supplementary; require `2` for properly-paired). **`bam_dedup` (`-Fdup`)**: `no`/`samtools`/`picard`/`picard_optical` duplicate removal. **`bam_custom_filter` (`-Fcust`)**: custom shell command piped over the SAM text.
*   **`bam_filter_pairs` (`-Fpair`)**: in paired-end runs, keep a fragment only when both mates pass the BAM filters above (`yes`, default since v4.2.0) or filter every alignment on its own (`no`, the earlier behaviour, which leaves orphan mates still flagged as properly paired).
*   **`spliced_alignment` (`-Sa`)**: `auto` (default) switches intron search off (`--no-spliced-alignment` for hisat2, `--alignIntronMax 1` for STAR) when fewer than 1% of the annotated transcripts have more than one exon, as in bacteria or trypanosomatids; `yes` always allows spliced alignment, `no` always switches it off.
*   **`featureCounts_extra_args` (`-Ofc`)**: appended to the featureCounts command (default `-M -C -B -Q 10`). `-Q 10` drops multi-mapping reads (STAR scores them ≤3), so drop/lower it to let `-M` count them. Up to v4.2.4 the default also had `-O`, which counts a fragment overlapping several genes in full for each of them; in compact genomes (bacterial operons, trypanosomatid gene clusters, overlapping UTRs) that counts reads twice and ties the counts of neighbouring genes together. Add `-O --fraction` if overlapping genes must keep their reads. **`counts_custom_gene_filter` (`-Fgene`)**: shell command to drop gene rows from the count tables. **`bam_normalization` (`-bN`)**: coverage-track normalization for the bigWig tracks (`RPKM`/`CPM`/`BPM`/`RPGC`).
*   **`hisat2_extra_args` (`-Ah`) / `star_extra_args` (`-As`) / `kallisto_extra_args` (`-Ak`)**: per-aligner verbatim extra arguments. Only the one matching `aligner` is used. The template sets `hisat2_extra_args: "--very-sensitive --no-softclip"`: with `--very-sensitive` alone, hisat2 accepts alignments that keep only a 10-25 bp anchor and soft-clip the rest, so reads of other organisms align by chance (the log warns when `--no-softclip` is missing). Configs written before August 2026 have no `hisat2_extra_args` and run hisat2 at its default sensitivity.

*   **`differential_expr_soft` (`-Des`)**: engine for differential expression: `edgeR` (default, quasi-likelihood F-test), `DESeq2` (Wald test), `limma` (voom with robust empirical Bayes) or `wilcoxon` (rank-sum test on TMM-normalised CPM, for cohorts of roughly 8 or more samples per condition; ignores covariables and `lfc_threshold`). All engines see the same filtered counts, design and comparisons and write the same tables.
*   **`edger_test` (`-eT`)**: `ql` (default) or `exact`, the exactTest used without covariables up to v4.1.0, to reproduce older results.
*   **`lfc_threshold` (`-lfc`)**: minimum |log2FC| to test against (default 0). Above 0, edgeR glmTreat, DESeq2 `lfcThreshold` or limma treat test whether the change exceeds the threshold, which is the valid way to require a minimum fold change.
*   **`lfc_shrink` (`-lfS`)**: with DESeq2, add a `shrunkLFC` column from `lfcShrink` (`ashr`), for ranking and plotting (`no` by default).
*   **`filter` (`-f`)**: gene filter before normalisation and DE: `filterbyexpr` (default since v4.2.0, edgeR's filterByExpr, adapting to library sizes and group sizes), `standard` (CPM > 1 in 3 samples, or `standard,X`), `bin` (any count) or a number (raw count sum per group).
*   **`cores` (`-p`)**: Number of CPU cores to use for multithreading.
*   **`memory_max` (`-M`)**: Max RAM memory to be used in bytes (default is ~240GB).
*   **`number_parallel` (`-P`)**: Number of files/samples to process in parallel.

### Pipeline Control (Alternative Modes)
*   **`debug_step` (`-Dm`)**: Allows you to resume the pipeline from a specific step (e.g., `step1`, `step4`) or run it fully (`all`, default).
*   **`functional_enrichment_analyses` (`-fe`)**: Whether to perform GO/KEGG/Reactome enrichment (`yes` or `no`).
*   **`network_analyses` (`-Na`)**: Whether to perform Weighted Gene Co-expression Network Analysis (WGCNA), pathway GSEA (GO, KEGG, Reactome, MSigDB C2:CP), STRINGdb mapping, and BONOBO network inference (`yes` or `no`).
*   **`wgcna_mode` (`-Wm`)**: WGCNA mode: `all` (canonical, runs on the most variable expressed genes, see `wgcna_max_genes`, default) or `degs` (runs on DEGs only, per comparison).
*   **`wgcna_max_genes` (`-Wg`)**: WGCNA keeps only this many most variable genes (5000 by default, `0` for all); they are also the background of the module enrichment.
*   **`time_course` (`-Tc`)**: Whether to perform specific time-course clustering analyses (`yes` or `no`).
*   **`splicing_option` (`-sO`)**: Alternative splicing / isoform switching analysis — `saseR` (from BAMs) or `IsoformSwitchAnalyzeR` (requires kallisto quantifications).
*   **`alignment_removal` (`-Ar`)**: Genome to map against in order to discard host/contaminant reads before the main alignment.
*   **`bed_mode` (`-B`)**: Also write the DEG lists as `.bed` files for genome browsers.

### Reporting & Output Control
*   **`tidy_tmp_files` (`-Ti`)**: Prepare the run for storage: delete raw fastqs, convert `.bam` to `.cram`, drop `indexes/` and compress logs.
*   **`tidy_report_files` (`-Tr`)**: Shrink the built report tree once Sphinx is done (`yes`, default, or `no`). Sphinx copies whole result folders into `sphinx_report/html`, duplicating most of the analysis; this drops the copies no page links to and hard-links the rest back to their originals, so nothing is lost and every link keeps working.
*   **`exploreDE` (`-eDe`)**: Write an exploreDE file (`yes` or `no`, default) to explore the results interactively in the [exploreDE](https://github.com/fgcz/exploreDE) Shiny app, which the image includes. It is an `.h5ad` with the counts, the DE tables and the clusterProfiler GO over-representation and GSEA results, saved in `exploreDE/` of the results and linked from the report, which also says how to open it. It replaces the `exploreLocalDE` object of earlier versions; their YAML key `exploreDE_se` is still read.
*   **`convert_tables_excel` (`-Txls`)**: Also write every result table as `.xlsx` (`yes` or `no`, default). Runs before the report is built so its download links point at the spreadsheets.

Both the report entry point (`final_report.html`) and the folders these options affect are described in [Understanding the Output Directory Structure](Output-Structure).

### Optional AI Annotations & Bibliographic Context
All of these are opt-in and have no effect unless `-Lep` / `-llm_endpoint` is provided.

*   **`llm_endpoint` (`-Lep`)**: OpenAI-compatible chat/completions URL. Providing it activates AI annotation of the MultiQC report via `multiqc_ai.py`, with automatic fallback to standard MultiQC on failure. Empty by default.
*   **`llm_model` (`-Lm`)**, **`llm_api_key` (`-Lk`)**, **`llm_context_window` (`-Lcw`)**: model, credentials and context size for that endpoint.
*   **`ai_insights` (`-aii`)**: which AI annotations to generate, as a comma-separated list of `metadata`, `multiqc`, `qualimap`, `design`, `counts`, `qc_pdf`, `dge`, `enrichment`, `literature`; or `all` (default, all nine); or `no` to disable every AI annotation. Each has a 5-minute per-response cap, after which its box reads `ai_insights timeout. Please try again`.
*   **`literature` (`-lit`)** and **`literature_args`  (`-lita`)**: gather bibliographic context for the top DEGs of each comparison from NCBI Gene and PubMed (`yes` or `no`, default). Requires outbound access to `eutils.ncbi.nlm.nih.gov` and gene identifiers NCBI recognises for the organism; set `NCBI_API_KEY` to raise the rate limit from 3 to 10 requests/s.

*For a complete list of all parameters, please run `reanalyzerGSE.sh -h` or consult the `scripts/config_template.yaml` file.*
