# Installation & Setup

`reanalyzerGSE` is distributed as an Apptainer/Singularity container (~2 GB), which is the recommended and supported way to install it.

## 1. Apptainer / Singularity (Recommended)
This is the cleanest and easiest way to run the pipeline, as it encapsulates all dependencies.

**Option A: Download the pre-built image**
```bash
wget -q https://github.com/BioinfoIPBLN/reanalyzerGSE/releases/latest/download/reanalyzerGSE.sif -O reanalyzerGSE.sif
```
This is the image of the latest [release](https://github.com/BioinfoIPBLN/reanalyzerGSE/releases), built from its tag. A release that carries an image has it at `https://github.com/BioinfoIPBLN/reanalyzerGSE/releases/download/<tag>/reanalyzerGSE.sif`.

**Option B: Build it locally from the definition file**
```bash
git clone https://github.com/BioinfoIPBLN/reanalyzerGSE
# Note: You may need to set or clean APPTAINER_TMPDIR or APPTAINER_CACHEDIR depending on your system's space
apptainer build reanalyzerGSE.sif reanalyzerGSE/external_software/installation/reanalyzerGSE.def | tee -a reanalyzerGSE.sif.build.log
```
This packs the latest commit of the main branch. To pack a release, which is what a publication should cite, pass its tag (or a full commit hash): `apptainer build --build-arg REANALYZERGSE_REF=v4.2.9 reanalyzerGSE.sif ...`. The commit used is written into the image and recorded by every run in `provenance/`. The image also includes the [exploreDE](https://github.com/fgcz/exploreDE) app that opens the files written with `-eDe yes`, from the latest commit of its main branch by default. Pass `--build-arg EXPLOREDE_REF=<tag, branch or full commit hash>` to choose another. The exploreDE commit used is also written into the image, and every run lists it in `provenance/R_packages.txt`.

## 2. Manual Installation (Not Recommended)
If you cannot use containers, you can install the required software natively. There is no installer script for this route — the authoritative list of tools and versions is the container definition file, `external_software/installation/reanalyzerGSE.def`, so work through its package lists and install them yourself.

Two things to be aware of if you go this way:

*   Many scripts (bash, perl, R, python) inside the `scripts/` folder are called by the pipeline, so you may need to adjust the interpreter in their shebang line (`#!`) for your system, and make them executable with `chmod`.
*   `scripts/` and the pipeline entry point must be on your `PATH` for the pipeline to find them.

Because this route is unsupported and easy to get subtly wrong, prefer the container unless you have a specific reason not to.
