# Football Player Rating Prediction & Position Recommender

Final project for the Regression course (Instructor: Prof. Amini), University of Tehran — Winter 2025.

**Team:** Zahra Ghazi, Mohammad Babaei Asl

## Overview

A single "one-size-fits-all" linear regression model struggles to predict a football player's Overall Rating (OVR) across every position on the pitch. This project tests that assumption, shows where it breaks down, and builds a better system.

## Approach

1. **Preprocessing** — Cleaned the dataset (removed 1,816 goalkeepers, handled missing values) and dropped leakage-prone features (`Rank`, `Reactions`, `Composure`) that correlate directly with the target.
2. **Dimensionality reduction (PCA)** — Reduced 34 collinear skill features down to 11 principal components while retaining 90% of the variance.
3. **Baseline model (PCR)** — Trained a global linear regression (PCR) model on all positions together. Result: MAE = 2.31, with error heavily concentrated in complex midfield roles (CM, CAM) — proof that a single line can't fit every position.
4. **Specialized models (Random Forest)** — Split players into position groups (defenders, midfielders, attackers) and trained a dedicated Random Forest per group. Result: **MAE = 0.84, a 63.6% improvement** over the global model.
5. **Recommender system** — Applied the specialized models across players from the top 10 leagues to flag players whose rating would improve significantly in a different position. Identified **44 players** with a projected OVR gain of **+2.0 or more** from a position change.

## Key Results

| Model | MAE | Improvement |
|---|---|---|
| Global PCR | 2.31 | — |
| Position-segmented Random Forest | 0.84 | 63.6% |

## Tech Stack

Python, Pandas, NumPy, Scikit-learn, Matplotlib

## Files

- Full write-up and analysis: see the project notebook / report in this repo.
