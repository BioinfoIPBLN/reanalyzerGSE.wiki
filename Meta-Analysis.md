# Meta-analysis of several runs

`R_meta_analysis.R` pools one comparison over several finished reanalyzerGSE runs, for example the same knockout against wild type in four GEO studies. Each study is processed the usual way, one run per study. The meta-analysis then combines their differential expression tables gene by gene. It is a separate command that runs after the pipeline, not a pipeline option.

The checks and the pooling follow [metaXpress](https://github.com/hossainlab/metaXpress), and the random-effects models come from the R package [metafor](https://www.metafor-project.org).

## Before you start

*   **Same organism, same gene identifiers.** Genes are matched by their `Gene_ID`, ignoring Ensembl version suffixes and case. Runs with different kinds of identifier (Ensembl IDs in one, symbols in another) share few genes, and the concordance table flags them.
*   **Tables from this version.** The DE tables carry a `logFC_SE` column, the standard error of the log2 fold change (see [Output Directory Structure](Output-Structure)). For tables of earlier versions it is derived from the p-value, which works for tests against no change. It does not work for tables tested against a minimum fold change (`-lfc`), so the script stops and asks to run their differential expression again.
*   **Same direction.** Every study has to compare the conditions the same way round (case vs control). A comparison given as `A vs B` that a run has as `B vs A` is found and reversed automatically, and the concordance check catches the rest.
*   **Enough studies.** Two studies give a pooled estimate, but the between-study variance and the leave-one-out check need three or more, and the random-effects test has little power with fewer than about five.

## The studies table

A tab-separated file with a header and one row per study:

| Column | Content |
| --- | --- |
| `study` | A short unique label, used in the column names and plots |
| `path` | A DE table (`.../DGE/DGE_analysis_compN.txt`), or the results folder of a run (`final_results_reanalysis0_*`) or its `DGE` folder |
| `comparison` | With a folder: the comparison number (`3` or `comp3`) or its conditions (`KO vs WT`, as in `DGE/list_comp.txt`) |
| `reverse` | Optional: `yes` reverses the log2FC of that study |
| `n` | Optional: the number of samples of the comparison, for the Stouffer weights (read from `DGE/de_methods.txt` otherwise) |

```
study	path	comparison
GSE1001	/data/rgse/GSE1001/final_results_reanalysis0_rgse	KO vs WT
GSE1002	/data/rgse/GSE1002/final_results_reanalysis0_rgse	2
GSE1003	/data/rgse/GSE1003/final_results_reanalysis0_rgse/DGE/DGE_analysis_comp1.txt
GSE1004	/data/rgse/GSE1004/final_results_reanalysis0_rgse	KO vs WT
```

Write each comparison the way you want it pooled. If the run of GSE1004 compared the conditions as `WT vs KO`, the script finds that comparison, reverses its log2FC and says so in the log and in `meta_studies.tsv`. A comparison given by number or as a table file is used as it is; set `reverse` to `yes` to turn it round.

## Running it

```
apptainer exec -B /data reanalyzerGSE.sif R_meta_analysis.R studies.tsv meta_KO_vs_WT 8
```

The arguments, in order:

1.  The studies table.
2.  The output folder.
3.  Cores (default 1).
4.  The estimator of the between-study variance: `REML` (default), `DL` (DerSimonian-Laird) or `PM` (Paule-Mandel).
5.  The test of the pooled estimate: `z` (default) or `knha` (Hartung-Knapp-Sidik-Jonkman, a t-test with k - 1 degrees of freedom; more reliable coverage, but conservative with few studies).
6.  The minimum number of studies a gene must be measured in to be pooled (default 2).

With `-B`, bind the folders that hold the runs, since apptainer only sees the current directory and your home otherwise.

## What it does

1.  **Reads each study.** The log2FC, its standard error and the p-value of the chosen comparison. Genes that DESeq2 did not test (`DESeq2_excluded`: `cooks_outlier`, `zero_counts`) count as not measured in that study. When two rows map to the same gene, the one with the higher `logCPM` is kept.
2.  **Checks the concordance.** For every pair of studies, the Spearman correlation of the log2FC over the genes significant in either (FDR < 0.05; all shared genes when fewer than 10). A negative correlation is flagged, since it usually means a study compares the conditions the other way round; a low share of common genes is flagged too.
3.  **Pools every gene** measured in enough studies:
    *   random effects (metafor `rma.uni`): the pooled log2FC with its 95% confidence interval, p-value and FDR, the between-study variance tau², I² (the share of the variation due to differences between studies), Cochran's Q, and the 95% prediction interval, the range of the log2FC expected in a new study (genes in 3 or more studies);
    *   fixed effect (inverse-variance), which assumes one true log2FC shared by all studies;
    *   Stouffer: the signed z of each study's p-value, combined with weights of the square root of the number of samples (equal weights when a study's size is unknown).
4.  **Leave-one-out** (3 or more studies): the model is fitted again without each study in turn. A gene is `Robust` when it stays at FDR ≤ 0.05 with the same direction in every one of those runs.

## Output

| File | Content |
| --- | --- |
| `meta_analysis_results.tsv` | One row per gene, sorted by the random-effects p-value: `k` (studies pooled), `logFC_RE`, `SE_RE`, `CI_low`, `CI_high`, `PValue_RE`, `FDR_RE`, `tau2`, `I2_percent`, `Q`, `Q_PValue`, `PI_low`, `PI_high`, `logFC_FE`, `SE_FE`, `PValue_FE`, `FDR_FE`, `Stouffer_Z`, `PValue_Stouffer`, `FDR_Stouffer`, `same_direction` (studies with the sign of the pooled log2FC), `LOO_significant`, `Robust`, and the `logFC_`, `SE_` and `PValue_` of each study |
| `meta_studies.tsv` | Per study: the table, the comparison, whether it was reversed, the DE method, the samples, the genes used, where the standard error came from, and its DEGs |
| `meta_concordance.tsv` | The pairwise correlations of the log2FC and their flags |
| `meta_analysis_plots.pdf` | The concordance heatmap, the volcano plot of the pooled estimates, and the distribution of I² |
| `meta_forest_top_genes.pdf` | Forest plots of the 20 genes with the lowest random-effects p-value |
| `meta_analysis_summary.txt` | The number of genes pooled and significant by each method, the robust genes and the median I² |
| `README_meta_analysis.txt`, `meta_analysis.log` | What every column means, and the log of the run |

## Reading the results

*   Start from the genes with `FDR_RE` ≤ 0.05 and `Robust` = `yes`: they do not depend on any single study.
*   A gene significant by the fixed effect or Stouffer but not by random effects has a consistent direction but an effect that varies between studies; I² and the prediction interval show how much.
*   A wide prediction interval that crosses zero means that a new study could find the opposite change, even when the pooled log2FC is significant.
*   The studies differ in more than the biology (tissue handling, library preparation, sequencing depth). The random-effects model absorbs that as heterogeneity, but it cannot fix a confounded study design.

---
*For further assistance, please refer to the [main repository README](https://github.com/BioinfoIPBLN/reanalyzerGSE) or open an [issue](https://github.com/BioinfoIPBLN/reanalyzerGSE/issues).*
