# EEG CNP Risk Prediction

## What this project is about
This project explores whether resting-state EEG data can be used to predict which spinal cord injury patients are likely to develop central neuropathic pain (CNP).

The goal is to identify patterns in preprocessed brain-activity features that separate:
- patients who later developed pain,
- from those who did not.

## Why this matters
Central neuropathic pain can be difficult to treat once it develops.

If patients at higher risk can be identified earlier, that could help support more selective monitoring or preventive treatment decisions.

## Data used
The project uses preprocessed EEG data collected from spinal cord injury patients during:
- eyes closed,
- eyes open,
- and ratio-based comparisons of those states.

The public notebook describes:
- 18 subjects,
- 10 repeated samples per subject,
- 48 electrodes,
- 432 EEG-derived features per sample.

## What the repository does
This repository:
1. loads the EEG feature table and labels,
2. compares baseline classifiers,
3. evaluates several feature-selection strategies,
4. measures accuracy, sensitivity, and specificity,
5. identifies the best-performing feature-selection/classifier combination.

## Main methods compared
- Logistic Regression
- Support Vector Machine (SVM)
- Mutual Information feature selection
- ANOVA feature selection
- RFECV / backward feature elimination
- Embedded L1 and L2 feature selection

## Main result
The best-performing public result in the notebook is an SVM-based model using L2 embedded feature selection.

## Repository structure
- `Case Study 1.ipynb`  
  Main notebook containing the full analysis and results.

- `data.csv`  
  EEG feature matrix.

- `feature_names.csv`  
  Feature identifiers.

- `labels.csv`  
  Binary class labels.

- `Tkinter.ipynb`  
  Currently empty / placeholder notebook.

## What a non-technical reader should take away
This is a biomedical machine-learning case study focused on identifying an EEG-based signal of future pain risk, with strong emphasis on feature selection and model comparison rather than only raw classification.

## What should be improved next
To make the repository stronger, it would help to add:
- a proper README,
- a short explanation of the evaluation design,
- package/environment requirements,
- and a brief note on how the EEG features were generated before this notebook stage.
