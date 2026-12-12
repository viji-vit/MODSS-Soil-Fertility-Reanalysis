# Multi-Objective Decision Support System for Soil Fertility Prediction and Fertilizer Recommendation

## Overview

This repository contains supplementary computational materials and reanalysis files associated with the research article:

**A Multi-Objective Decision Support System for Zone-Specific Fertilizer Recommendation Using Soil Fertility Prediction Models**

**Authors:** Lakshmi R. and Vijayashree J.

**Journal:** Scientific Reports

## Dataset

The primary dataset used in this study is the Soil Sight: Remote Sensing-Based Soil Fertility Dataset (Version 2), publicly available through Mendeley Data.

**Dataset DOI:** https://doi.org/10.17632/h73wn2nw56.2

- Original observations: 138,192
- Retained observations after screening: 137,923
- Excluded observations: 269
- Number of predictor variables: 7
- Fertility classes: Low, Moderate, High, and Very High

## Repository Contents

The `MODSS_GitHub_Reanalysis.zip` archive contains supplementary materials supporting the following analyses:

- Data preprocessing and quality assessment
- Z-score standardization and associated parameters
- Pearson correlation analysis
- Random Forest feature importance analysis
- SHAP feature interaction analysis
- K-means clustering and cluster validity assessment
- Spatial cluster visualization
- Fertilizer allocation scenarios
- Spatial block-based classification validation
- Python implementation files
- Supporting CSV files and figures

## Usage Instructions

1. Download `MODSS_GitHub_Reanalysis.zip` from this repository.
2. Extract the ZIP archive.
3. Review the documentation included in the extracted folder.
4. Obtain the primary Soil Sight dataset from the Mendeley Data repository.
5. Install the required Python dependencies.
6. Execute the corresponding Python scripts according to the accompanying instructions.

## Software Requirements

The computational analyses use Python and relevant scientific computing and machine learning libraries, including:

- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- SHAP

The accompanying requirements file provides additional dependency information.

## Reproducibility and Research Transparency

The supplementary materials document the reproduced preprocessing, correlation analysis, feature importance analysis, SHAP interaction analysis, clustering evaluation, and spatial validation procedures.

The fertilizer allocation scenarios are presented separately from the empirical soil fertility classification and clustering analyses. The assumed NPK values do not represent direct laboratory-based nutrient measurements.

The repository contains supplementary reanalysis materials rather than the complete original experimental archive. The original classification results reported in Tables 6–8 have not been independently reproduced, and the original NSGA-II optimization implementation and associated agronomic calibration records are not included.

## Data and Code Availability

The primary dataset is accessible through the Mendeley Data DOI provided above. The supplementary computational materials and associated implementation files are provided through this GitHub repository to facilitate independent examination and reproducibility of the documented analyses.

## Acknowledgements

The authors acknowledge the contributors of the Soil Sight dataset for making the primary research data publicly accessible.
