# Installation & Setup

`reanalyzerGSE` offers multiple installation options depending on your environment and preferences.

## 1. Apptainer / Singularity (Recommended)
This is the cleanest and easiest way to run the pipeline, as it encapsulates all dependencies. An Apptainer image (~6 GB) is available.

You have two choices for using the container:

**Option A: Download the pre-built image**
```bash
wget -q https://bit.ly/reanalyzer_appt_image -O reanalyzerGSE.sif
```

**Option B: Build it locally from the definition file**
```bash
git clone https://github.com/BioinfoIPBLN/reanalyzerGSE
# Note: You may need to set or clean APPTAINER_TMPDIR or APPTAINER_CACHEDIR depending on your system's space
apptainer build reanalyzerGSE.sif reanalyzerGSE/external_software/installation/reanalyzerGSE.def | tee -a reanalyzerGSE.sif.build.log
```

## 2. Conda-based Local Installation
If you prefer not to use containers, you can install the dependencies natively using the provided scripts. This method relies heavily on `miniconda3`.

```bash
git clone https://github.com/BioinfoIPBLN/reanalyzerGSE
bash reanalyzerGSE/external_software/installation/install.sh 2>&1 | tee -a reanalyzerGSE/external_software/installation/install.sh.log 
```
*Important: Always check the `install.sh.log` to ensure that all Conda environments and dependencies were installed successfully.*

## 3. Manual Installation (Not Recommended)
If you require a fully custom setup, you can manually install the required software tools. You can find the list of required dependencies by inspecting the `.def` file in `external_software/installation/reanalyzerGSE.def` or the `.yml` Conda environment files in the same directory. Note that you may need to manually update script interpreters (shebang lines) in the `scripts/` folder if you choose this route.
