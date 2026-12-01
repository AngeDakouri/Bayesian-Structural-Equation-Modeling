# Longitudinal Analysis of BMI and Binge-Eating Behaviours in ALSPAC

## 1. Project Overview

This project investigates the longitudinal relationship between Body Mass Index (BMI) and binge-eating (BE) behaviours from adolescence to young adulthood, using data from the Avon Longitudinal Study of Parents and Children (ALSPAC).

The study uses repeated measurements collected at five assessment ages (12.5, 14, 16, 18 and 24 years) to examine how BMI and binge-eating behaviours are associated over time, both between individuals and within individuals.

## 2. Research Objectives

The study investigates the longitudinal relationship between BMI and binge-eating behaviours across adolescence and young adulthood.

The main objectives are to:

- Examine the bidirectional temporal associations between BMI and binge eating across successive assessment waves.
- Distinguish stable between-person associations from within-person longitudinal dynamics.
- Investigate whether these associations differ between males and females.

## 3. Data

The project uses longitudinal data from the ALSPAC cohort, covering five assessment ages:

- 12.5 years
- 14 years
- 16 years
- 18 years
- 24 years

The analytical dataset includes repeated BMI measurements and binge-eating-related variables collected at these assessment points.

Binge-eating behaviour is operationalised into three ordinal categories: no binge eating, overeating, and binge eating.

ALSPAC data are subject to controlled access and are not redistributed through this repository.

## 4. Data Management and Analytical Preparation

The analytical workflow involved:

- Harmonisation of repeated BMI and binge-eating measurements across five assessment ages.
- Operationalisation of binge eating into three ordinal categories.
- Assessment of missing data patterns and their associations with observed participant characteristics.
- Evaluation of between-person and within-person variability to inform longitudinal model specification.
- Preparation of the longitudinal dataset for Bayesian structural equation modelling.

## 5. Statistical Analysis

The main analysis employed a Bayesian Random-Intercept Cross-Lagged Panel Model (RI-CLPM) to investigate bidirectional longitudinal associations between BMI and binge eating.

The analytical approach included:

- Descriptive and exploratory analyses of longitudinal patterns, including missingness assessment, transition probabilities and intraclass correlation coefficients (ICCs).
- Estimation of autoregressive and cross-lagged associations, separating stable between-person differences from within-person temporal dynamics.
- Modelling of BMI as a standardised continuous variable and binge eating as an ordinal outcome using a probit link.
- Full-information likelihood estimation under a Missing At Random (MAR) assumption to account for partially observed longitudinal data.
- Bayesian estimation using MCMC, with prior predictive checks and model diagnostics.
- Sensitivity analyses addressing prior specifications, sample restrictions, model structure and sex-specific patterns.

## 7. Data Availability and Reproducibility

ALSPAC data are subject to controlled access and are not redistributed through this repository.

The repository contains only code and materials that can be shared in accordance with the applicable data access and research agreements. Individual-level data and other restricted research materials are excluded.
