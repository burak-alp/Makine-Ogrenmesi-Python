# Data preprocessing with Python

A set of small exercises showing how a CSV table becomes a feature matrix. The examples use pandas, NumPy and scikit-learn. Original filenames and column labels are in Turkish.

## Follow the data

| Step | File | Focus |
| --- | --- | --- |
| 1 | [Load the table](VeriYükleme.py) | Read a local CSV and select columns |
| 2 | [Missing values](eksikVeriler.py) | Work with incomplete observations |
| 3 | [Categorical features](KategorikVeriler.py) | Convert categories to numeric features |
| 4 | [Combine columns](VerileriBirleştirme.py) | Assemble features, split data and explore scaling |

## Reproduce the exercises

From the repository root, install pandas, NumPy, Matplotlib and scikit-learn in a virtual environment. Keep [veriler.csv](veriler.csv) and [eksikveriler.csv](eksikveriler.csv) beside the scripts, then run `python VerileriBirleştirme.py`.

These exercises use fixed column positions and a small sample table. For an evaluation pipeline, split the data first, fit the imputer, encoder and scaler on training rows, and reuse those fitted transformations on the test set. The original combined exercise fits the scaler separately on the two splits.
