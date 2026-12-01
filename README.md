# Bayesian-Structural-Equation-Modeling

# Longitudinal Analysis of BMI and Binge-Eating Behaviours in ALSPAC

## 1. Project Overview

This project investigates the longitudinal relationship between Body Mass Index (BMI) and binge-eating behaviours using data from the Avon Longitudinal Study of Parents and Children (ALSPAC).

The analysis focuses on repeated measurements collected at different stages of adolescence and early adulthood, allowing the study of how BMI and binge-eating behaviours evolve over time and how they relate to each other.

## 2. Research Objectives

The main objectives are to:

- Investigate the longitudinal association between BMI and binge-eating behaviours.
- Explore how these measures vary across different developmental stages.
- Examine potential differences in these associations across assessment time points.

## 3. Data

The project uses longitudinal data from ALSPAC, covering five assessment ages:

- 12.5 years
- 14 years
- 16 years
- 18 years
- 24 years

The dataset includes BMI measurements and binge-eating-related variables collected at repeated assessment points.

No individual-level or restricted research data are included in this repository.

## 4. Data Preparation

The analytical workflow includes:

- Data inspection and quality assessment.
- Data cleaning and variable harmonisation.
- Restructuring repeated measurements into an appropriate longitudinal format.
- Assessment of missing observations.
- Preparation of variables for statistical analysis.

## 5. Statistical Analysis

The analysis uses longitudinal statistical approaches to investigate associations between BMI and binge-eating behaviours over time.

The methodological workflow is designed to account for the repeated-measures structure of the data and to investigate changes in the relationships across assessment ages.

## 6. Repository Structure

```text
├── README.md
├── R/
│   ├── 01_data_preparation.R
│   ├── 02_exploratory_analysis.R
│   ├── 03_statistical_analysis.R
│   └── 04_visualisation.R
├── results/
│   └── figures/
└── renv.lock
```

## 7. Tools and Technologies

- R
- Longitudinal data analysis
- Statistical modelling
- Data visualisation

## 8. Data Availability and Reproducibility

ALSPAC data are subject to controlled access and are not redistributed through this repository.

The repository contains only code and materials that can be shared in accordance with the applicable data access and research agreements.
