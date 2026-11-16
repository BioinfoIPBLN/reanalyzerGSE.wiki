# Configuration & Parameters

The `reanalyzerGSE` pipeline can be configured via a YAML file (recommended) or through command-line arguments. Command-line arguments will always override values provided in the YAML configuration. Every option has a short and a long form (`-p` or `-cores`, as listed by `reanalyzerGSE.sh -h`); since v4.3.1 an option the pipeline does not know stops the run instead of being ignored.

## Using a YAML Configuration File
You can provide a configuration file using the `-options` flag:
```bash
reanalyzerGSE.sh -options config.yaml | tee -a output.log
```

You can find a template configuration file in `scripts/config_template.yaml`.

## Parameter Categories

The parameters are divided into several main categories:

### Input / Output
*   **`input` (`-i`)**: The GEO ID (e.g., GSEXXXXXX), ENA/SRA accessions (BioProject `PRJNA…`/`PRJEB…`, study `SRP…`, sample `SAMN…`, experiment `SRX…` or run `SRR…`, comma-separated), or an absolute path to a local folder containing `.fastq.gz` files. For accessions the runs, samples, layout, organism and study title are read from the ENA portal (from NCBI SRA when ENA does not answer or has no runs for an accession), non-RNA runs are left out, the runs of a sample are merged, and the samples are named after their titles (`reads_study_info/ena_samples.tsv`); the design is given with `design_custom_local` as for local reads.
*   **`dry_run` (`-dry`)**: `yes` validates the configuration and exits without touching the output folder: input (for accessions, the samples ENA would return, in the order the design has to follow), design, reference files and the featureCounts fields in the annotation, databases, tools in `PATH`, R packages, and a summary of the planned run.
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
*   **`organism` (`-O`)**: The scientific name of the organism (e.g., `Homo_sapiens`). If not provided for local data, an interactive prompt will ask for it. Built-in functional annotation (clusterProfiler ORA and GSEA, ReactomePA, PANTHER, REVIGO, gene annotation, the exploreDE file) exists for 18 organisms: human, mouse, rat, zebrafish, fruit fly, *C. elegans*, budding yeast, *Arabidopsis*, chicken, pig, cow, dog, rhesus macaque, chimpanzee, *Xenopus laevis*, *E. coli* K-12, *Anopheles gambiae* and *Plasmodium falciparum*. Common names and subspecies are recognised. Each needs its Bioconductor `org.*.db` package in the image (all 18 are packed by default; the `ORGDBS` build argument changes the set) or in a bound R library. Enrichr (autoGO) runs for the mammals and chicken on the main site and for zebrafish, fly, worm and yeast on their modEnrichr sites; Reactome, WikiPathways, MSigDB and the GO-level tables only cover the species those resources know, and the report lists what was skipped. Any other organism falls back to the annotation-file enrichment of `non_reference_funct_enrichm`.
*   **`design_custom_local` (`-D`)**: Manually specify the experimental design for local data and ENA/SRA accessions (comma-separated list matching the sample order, `/` between several designs; `auto` derives it from the sample names or titles, `llm` asks the configured LLM).
*   **`design_formula` (`-Dfm`)** / **`design_contrasts` (`-Dcon`)**: a custom model on top of the pairwise comparisons. The formula uses the designs `D1`, `D2`, … (in the order given) and the covariables `Cov1`, …, e.g. `~ 0 + D1:D2`; the contrasts are `name=expression` pairs in limma `makeContrasts` syntax on the coefficient names printed by the log, separated by `;`, e.g. `interaction=(D1KO.D2MCAO-D1KO.D2ctrl)-(D1WT.D2MCAO-D1WT.D2ctrl)`. Each contrast is one more `DGE_analysis_compN` table (edgeR, DESeq2 or limma), recorded in `DGE/custom_model.txt`.
*   **`covariables` (`-C`)** / **`covariables_format` (`-Cf`)**: covariables of the differential expression model, one comma-separated list per covariable (one value per sample, in the order of `samples_info.txt`), several separated by `;`, e.g. `"1,1,2,2;F,M,F,M"` with `-Cf "num;fact"`. A covariable that is constant or confounded with the condition in a design is left out of that design, with a note in the log. Without `-C`, a batch vector given with `-b yes` is used as a factor covariable unless it is confounded with the condition.

### Processing & Performance
*   **`aligner` (`-A`)**: The alignment software to use (`star`, `hisat2`, or `kallisto`). Default is `star`. `small_rna: yes` forces `bowtie1`.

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
*   **`aligner_index_cache` (`-Ac`)**: STAR only. `yes` (default) loads the genome index once into shared memory for all the parallel alignments and removes it at the end; `no` lets every alignment load its own copy, which takes that much more RAM per parallel job but leaves nothing in shared memory if the run is killed. Up to v4.3.0 the option had no effect.
*   **`compression_level` (`-cG`)**: compression level, `1` (fastest) to `9` (smallest), of the gzipped fastq files (GEO/SRA downloads, fastp output, re-paired local input) and of the final BAM files (samtools sort or markdup, Picard). Default `6`, the standard gzip and samtools level. Up to v4.3.0 the default was `9` and the BAMs were always written at `9`, which makes files only a few percent smaller and the compression several times slower.

### Small RNA-seq (miRNA) mode
*   **`small_rna` (`-sR`)**: `yes` runs the small RNA recipe of miARma-seq: fastp adapter trimming and length selection, bowtie1 (`-k 1 --best`), featureCounts on the `miRNA` features of the miRBase GFF3 given in `annotation` (`https://www.mirbase.org/download/<species>.gff3`; `-Of miRNA -Os Name` unless set), then the usual differential expression and report. Strand `yes` unless given. Decontamination, rRNA QC, host removal, splicing and Qualimap are skipped.
*   **`small_rna_adapter` (`-sRa`)**: `auto` (default: fastp detects it and trims the known kit adapters of `assets/small_rna_adapters.fa`), `none` or the adapter sequence (`TGGAATTCTCGGGTGCCAAGG` Illumina TruSeq/NEXTflex/Lexogen, `AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC` NEBNext, `AACTGTAGGCACCATCAAT` QIAseq; the run stops when most reads stay longer than the maximum length, i.e. the adapter was not found; NEXTflex 4N ends need `fastp_extra_args: "--trim_front1 4 --trim_tail1 4"`).
*   **`small_rna_length` (`-sRl`)**: minimum,maximum read length kept (`15,35` by default). **`bowtie1_extra_args` (`-Ab`)**: extra bowtie1 arguments.
*   **`mirna_target_tables` (`-sRt`)**: the functional enrichment of a small RNA run tests the multiMiR targets of the DE miRNAs (human, mouse and rat) against the targets of every tested miRNA: `validated` (default), `predicted` or `all`. The DE miRNAs behind each term are listed in the tables (`mirna_targets_<set>.tsv` holds the pairs).
*   **`mirna_novel` (`-sRn`)** with **`mirna_mature_fa` (`-sRm`)** and **`mirna_hairpin_fa` (`-sRh`)**: `yes` predicts novel miRNAs with miRDeep2 from the pooled reads (miRBase `mature.fa`/`hairpin.fa` needed); the results go to `miARma_out0/miRDeep2_results` and are not added to the count matrix.

### Pipeline Control (Alternative Modes)
*   **`debug_step` (`-Dm`)**: Allows you to resume the pipeline from a specific step (e.g., `step1`, `step4`) or run it fully (`all`, default). A name that is not a step stops the run. A resume picks up the annotation, the reads of the last completed stage (recorded relative to the project folder, so a moved or copied project resumes from its own reads) and the strandedness predicted in step 3a.
*   **`functional_enrichment_analyses` (`-fe`)**: Whether to perform GO/KEGG/Reactome enrichment (`yes` or `no`).
*   **`clusterProfiler_gsea` (`-cPg`)**: the clusterProfiler GSEA of GO, KEGG and Reactome on every gene tested, ranked by log2FC (`yes`, default, or `no`). It runs whatever the number of DEGs; `clusterProfiler_full` (`-cPf`) keeps the slower WikiPathways, KEGG module and disease analyses, the DOSE permutation GSEA and the extra GSEA plots.
*   **`network_analyses` (`-Na`)**: Whether to perform Weighted Gene Co-expression Network Analysis (WGCNA), pathway GSEA (GO, KEGG, Reactome, MSigDB C2:CP), STRINGdb mapping, and BONOBO network inference (`yes` or `no`).
*   **`wgcna_mode` (`-Wm`)**: WGCNA mode: `all` (canonical, runs on the most variable expressed genes, see `wgcna_max_genes`, default) or `degs` (runs on DEGs only, per comparison).
*   **`wgcna_max_genes` (`-Wg`)**: WGCNA keeps only this many most variable genes (5000 by default, `0` for all); they are also the background of the module enrichment.
*   **`time_course` (`-Tc`)**: Whether to perform specific time-course clustering analyses (`yes` or `no`).
*   **`splicing_option` (`-sO`)**: Alternative splicing / isoform switching analysis — `saseR` (from BAMs) or `IsoformSwitchAnalyzeR` (requires kallisto quantifications).
*   **`alignment_removal` (`-Ar`)**: Genome to map against in order to discard host/contaminant reads before the main alignment.
*   **`bed_mode` (`-B`)**: Also write the DEG lists as `.bed` files for genome browsers.

### Reporting & Output Control
*   **`report_images` (`-rA`)**: plot previews of the functional enrichment report as PNG files in `DGE/functional_enrichment_report_files/` next to the HTML (`folder`, default; keep the folder with the report) or embedded in one self-contained HTML (`embedded`, up to 100 MB with many comparisons).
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
