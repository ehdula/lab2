# Lab 2 - Analysis Notebooks

## Overview

This lab uses Python and R to examine mean cholesterol levels by sex among patients in the Mayo Clinic primary biliary cirrhosis (PBC) dataset.

## Research Question

How does mean cholesterol differ between female and male patients in the PBC dataset?

## Data Source

The dataset was loaded directly from Rdatasets in both Python and R:

https://vincentarelbundock.github.io/Rdatasets/csv/survival/pbc.csv

## Repository Contents

- `lab2_python.ipynb`: Python notebook
- `lab2_python.html`: Rendered Python notebook
- `lab2_R.Rmd`: R Markdown notebook
- `lab2_R.pdf`: Rendered R notebook
- `environment.yml`: Python environment specification
- `renv.lock`: R environment lockfile
- `README.md`: Project documentation
- `AI_USAGE.md`: Documentation of AI assistance
- `.gitignore`: Allowlist of intended submission files

## Python Environment and Reproducibility

The Python analysis was completed using Ubuntu through WSL and VS Code. The environment was managed using Mamba and included Python 3.12, pandas, matplotlib, and JupyterLab.

To recreate the Python environment, run:

```bash
mamba env create -f environment.yml
mamba activate notebooks
```

Open `lab2_python.ipynb`, restart the kernel, and run all cells.

The notebook was successfully tested using Restart & Run All and exported to HTML. Recreation of the Python environment from `environment.yml` was not separately tested for this lab. 

## R Environment and Reproducibility

The R analysis was completed using RStudio on Windows with R version 4.6.1. The environment was managed using `renv`. 

The original environment was initialized and recorded using: 

```r
renv::init()
renv::snapshot()
```

To reproduce the R analysis on a Windows computer, create a separate directory and copy `lab2_R.Rmd` and `renv.lock` into it.  

After setting the working directory to the temporary folder, run:

```r
getwd()
renv::activate()
renv::restore()
```

If automatic activation does not work, use:

```r
renv::load(project = getwd())
```

If prompted to restore the project library, enter `y`. Otherwise, run `renv::restore()` after loading the environment.

Verify the restored environment using:

```r
renv::status()
```

Open `lab2_R.Rmd` and render the entire notebook using:

```r
rmarkdown::render("lab2_R.Rmd")
```

The restoration test was successfully completed in a separate directory on the same computer without deleting the original package library. The packages were restored, the environment was confirmed to be consistent, and the PDF was successfully generated. 

## Results

Both Python and R produced the same results:

- Female patients: Mean cholesterol of 370.50, based on 249 non-missing observations.
- Male patients: Mean cholesterol of 362.46, based on 35 non-missing observations.

Female patients had a slightly higher mean cholesterol level than male patients in this dataset. These results are descriptive and do not establish statistical significance.

## Graduate Student Comparison

The comparison between Python and R is included at the end of the R Markdown notebook and its rendered PDF.

## AI Assistance

AI assistance was used for coding, troubleshooting, reproducibility testing, and documentation. Additional details are provided in `AI_USAGE.md`. 