# Analysis code: machine learning for perinatal death among Ethiopian preterm births

Code accompanying the manuscript "Machine and deep learning for perinatal death among Ethiopian preterm births: temporal and external validation and undocumented birth weight".

## Contents
- `analysis_code/revised_analysis_pipeline_v7.ipynb` - the complete analysis (one cell, run top to bottom). Produces every table, figure and the reference predictions reported in the manuscript.
- `Supplementary_Table_Index.csv` - maps each supplementary table file to the manuscript table and to the comment it answers.
- `.zenodo.json` - deposit metadata (edit author names before publishing).

## Data
The input file (`perin.csv`, 8,072 records, 22 fields) contains individual-level health data and cannot be shared openly. It is available from the corresponding author on reasonable request. The notebook expects the file in the Colab file panel (spaces or " (1)" in the file name are tolerated).

## How to run
1. Open the notebook in Google Colab (GPU recommended for TabNet) and upload the data file.
2. In the USER CONFIGURATION block set `QUICK_RUN = False` for the reported numbers (`True` is a fast dry run). Seed 42 is set across libraries.
3. Run the cell. The full run takes several hours. Outputs are written to `./outputs` and zipped as `revision_outputs.zip`.

## Key settings used for the reported results
- Temporal design: development = year of birth 2021-2024, test = 2025-2026. External design: development = four facilities, test = Zewuditu Memorial Hospital.
- Bayesian optimisation: 3-fold grouped CV; 20 evaluations (logistic regression, CatBoost, MLP), 25 (XGBoost), 10 (TabNet). Nested CV: 5 outer folds. Bootstrap: 1,000 resamples of pregnancy groups.
- Reference model for DeLong comparisons: logistic regression (pre-specified). Imbalance rule: no resampling unless another strategy improves CV AUROC by more than 0.002.
- Package versions are written to `outputs/run_manifest.json` and `outputs/requirements.txt` at the end of each run. Copy them into this deposit.

## Licence and citation
Add the licence you choose (for example MIT) and cite the Zenodo DOI in the manuscript: [DOI to be inserted].


## Notes
- Table 17 and Supplementary Figure 2 need the optional register-label file (see `LABEL_FILE`); the aggregated label tables are included here as CSV.
- `Supplementary_Information.pdf` contains the supplementary tables cited in the manuscript.
