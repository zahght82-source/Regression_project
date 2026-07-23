# ⚽ Football Player Rating Prediction & Position Recommender

> **Final Project for Regression Analysis Course**
> **Institution:** University of Tehran — Faculty of Mathematics, Computer Science & Statistics  
> **Instructor:** Prof. Amini  
> **Team Members:** Zahra Ghazi, Mohammad Babaei Asl (Winter 2025)

---

## 📌 Abstract & Project Overview

In this project, we assume the role of a technical director for a major football club operating under the philosophy that **every player must be deployed in their optimal position**. 

We challenge the traditional **"One-Size-Fits-All"** modeling approach and demonstrate that global linear regression models suffer from severe limitations when predicting player Overall Rating (`OVR`). To overcome this, we implemented a smart system based on a **Divide & Conquer** strategy using position-segmented **Random Forest** models.

### Key Achievements:
* 📉 **63.64% Improvement in Prediction Accuracy** compared to the global linear baseline.
* 💡 **Position Recommender System:** Successfully identified **44 players** across top European leagues with significant potential rating gains (+2.0 OVR or more) if transitioned to a different positional role.

---

## 🧹 Data Preprocessing & Leakage Prevention

To prevent overfitting and strict **data leakage**:
1. **Goalkeeper Removal:** Removed **1,816 goalkeepers** from the dataset due to non-comparable skill metrics (e.g., `GK Diving`, `GK Reflexes`).
2. **Proxy & High-Correlation Removal:** Features that directly proxy or post-calculate `OVR` were dropped:
   * High-correlation features: `Rank` ($r = 0.97$), `Reactions` ($r = 0.88$), and `Composure` ($r = 0.81$).
   * Summary base stats: `PAC`, `SHO`, `PAS`, `DRI`, `DEF`, `PHY`, `TotalStats`, `BaseStats`.
3. **Data Splitting Workflow:** Global **80/20 train/test split** was performed *before* applying scaling and Principal Component Analysis (PCA) to ensure zero data leakage from the test split into model training.

---

## 🔬 Methodology


[Raw Dataset: male_players.csv]
│
▼
[Data Cleaning & Leakage Fixes]
(Drop Goalkeepers, Remove Proxies)
│
▼
[Global 80/20 Train/Test Split]
├──> Train Set (11,476 players)
└──> Test Set  (2,869 players)
│
┌────────┴──────────────────────────┐
▼                                   ▼
[Phase 1: Global Baseline]       [Phase 2: Divide & Conquer]
 * Principal Component Regression - Segmented by Role: DEF, MID, ATT
 * High Error in Complex Roles    - Position-Dedicated Random Forests

1. **Dimensionality Reduction (PCA):** Reduced 34 collinear skill attributes down to **11 Principal Components**, retaining **90% of total variance**.
2. **The Generalization Trap (Global PCR):** Evaluated a single linear model fitted across all positions. The global model failed to capture positional nuances, showing high residual error in complex roles like `CM` and `CAM`.
3. **Specialized Models (Random Forest):** Categorized players into 3 core groups (**Defenders - DEF**, **Midfielders - MID**, **Attackers - ATT**) and trained dedicated Random Forest regressors per category.

---

## 📊 Results & Model Benchmark

Models were evaluated on the exact same holdout test dataset using Mean Absolute Error (MAE):

| Model Architecture | Algorithm | MAE | Accuracy Improvement |
| :--- | :--- | :---: | :---: |
| **Global Baseline** | Principal Component Regression (PCR) | **1.87** | Baseline |
| **Segmented — Defenders (DEF)** | Specialized Random Forest | **0.68** | **~63.64% Error Reduction** |
| **Segmented — Midfielders (MID)** | Specialized Random Forest | **0.71** | **Significant Gain** |
| **Segmented — Attackers (ATT)** | Specialized Random Forest | **0.69** | **Significant Gain** |

---

## 💡 Top 10 Position Recommender Discoveries

By comparing a player's `Predicted Current Category OVR` against their `Predicted Alternative Category OVR` across the Top 10 European Leagues, we uncovered the top position switches with the highest potential rating increase:

| Player Name | Club | Current Pos | Recommended Role | Predicted OVR | **Potential Gain** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Samuele Vignato** | Monza | ST | **MID** | 66.31 | **+4.96** |
| **Florian Grillitsch** | TSG Hoffenheim | CB | **MID** | 78.61 | **+4.76** |
| **Vieirinha** | PAOK FC | LB | **MID** | 73.61 | **+4.49** |
| **Raphaël Guerreiro** | FC Bayern München | LB | **MID** | 85.25 | **+4.11** |
| **Cristo González** | Arouca | ST | **MID** | 79.52 | **+3.48** |
| **Felix Nmecha** | Borussia Dortmund | CM | **DEF** | 81.02 | **+3.34** |
| **Rani Khedira** | Union Berlin | CDM | **DEF** | 76.99 | **+3.19** |
| **Lennard Maloney** | Heidenheim | CDM | **DEF** | 74.32 | **+3.01** |
| **Reda Belahyane** | Hellas Verona | CDM | **DEF** | 67.67 | **+2.94** |
| **Alfred Duncan** | Venezia | CM | **DEF** | 78.36 | **+2.93** |

---

## 🛠️ Tech Stack & Requirements

* **Language:** Python 3.x
* **Data Processing:** `pandas`, `numpy`
* **Machine Learning & Statistics:** `scikit-learn` (`StandardScaler`, `PCA`, `LinearRegression`, `RandomForestRegressor`)
* **Visualization:** `matplotlib`

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
   cd YOUR_REPO_NAME

 * Install required libraries:
   pip install pandas numpy matplotlib scikit-learn

 * Run the Notebook:
   Open and run REGproject_CORRECTED.ipynb inside Jupyter Notebook or VS Code.

