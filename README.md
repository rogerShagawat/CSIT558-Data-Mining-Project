# CSIT558-Data-Mining-Project

This repository holds the final programming project for **CSIT 558 – Data Mining** at Montclair State University.
**Authors:** Roger Shagawat and Roxanne Caicedo.

---

## Project Overview and Dataset

The team uses data mining methods to study 30-day hospital readmission among patients with diabetes.
The notebook reads the local copy of the **Diabetes 130-US Hospitals for Years 1999–2008** dataset (`diabetic_data.csv`, UCI ID `296`).

- **Source:** Cerner Health Facts electronic health record database from 130 U.S. hospitals (`1999–2008`).
- **Raw size:** `101,766` inpatient stay records from `71,518` unique patients across `50` columns (`2` IDs, `47` attributes, `1` target `readmitted`).
- **Class balance:** `53.91%` of raw records show no readmission (`NO`), `34.93%` show readmission after 30 days (`>30`), and `11.16%` show readmission within 30 days (`<30`).
- **Primary citations:** Clore et al. (2014), UCI Machine Learning Repository (`10.24432/C5230J`), and Strack et al. (2014), *BioMed Research International*, Article `781670` (`10.1155/2014/781670`).

---

## Research Questions

The project answers four research questions across [data_mining.ipynb](./data_mining.ipynb) and the final report:

1. **Q1:** Does a patient history of prior hospital visits predict readmission within 30 days better than current stay intensity?
2. **Q2:** Which age groups and primary diagnosis groups show a 30-day readmission rate above the cleaned `8.98%` overall rate?
3. **Q3:** Do patients form natural groups based on hospital stay intensity and visit history, and do readmission rates differ across groups?
4. **Q4:** Do patients without an inpatient HbA1c test return within 30 days more often than tested patients, and does the test result matter?

---

## Completed Analysis (`data_mining.ipynb`)

The team completed Tasks 1 through 5 in [data_mining.ipynb](./data_mining.ipynb) on branch `project_V2`.

- **Task 1 — Data Understanding, Cleaning, and Feature Preparation:**
  - The team inspected numeric distributions, skewness, correlations (`0.23` max for prior inpatient visits), and bias-corrected Cramér's `V` (`0.13` max for discharge disposition).
  - Eight cleaning steps dropped sparse or constant columns (`weight`, `payer_code`, `examide`, `citoglipton`), relabeled untested labs as `"Not tested"`, and removed `2,422` died or hospice records.
  - Step 6 kept the first eligible stay per patient (`69,979` unique patients, `46` columns, `8.98%` readmitted within 30 days).
  - The team grouped over `700` ICD-9 codes into `9` clinical diagnosis categories, summarized `20` non-insulin medications into `2` count attributes, and encoded nominals into `93` modeling features.
  - Univariate information gain (`0.0110` max) and gain ratio (`0.0082` max) stayed small, so the team retained all features.
- **Task 2 — Frequent Pattern and Association Rule Mining:**
  - The team transformed each patient into a transaction basket (`69,979 × 87` boolean items, `18.1` average items per patient) and dropped items present in over `90%` of patients.
  - Apriori ran across five minimum support thresholds (`30%` down to `3%`), finding `231` to `28,618` frequent itemsets.
  - Readmission within 30 days appeared only at `5%` support (`18` itemsets) and `3%` support (`123` itemsets).
  - Rules mined at `10%`, `60%`, and `80%` confidence (`278,764` to `21,710` rules) showed strong care-intensity patterns (top lift `3.32`), while `<30` readmission rules stayed weak (lift `1.11–1.16`).
- **Task 3 — Classification:**
  - The team built an `80/20` stratified split (`55,983` training records, `13,996` test records) and tuned three classifiers via 5-fold cross-validation using binary `F1` on the `<30` class.
  - Test results showed similar `F1` across Decision Tree (`0.209`, recall `0.585`, precision `0.127`), Categorical Naive Bayes (`0.206`, recall `0.561`), and k-NN (`0.201`, recall `0.463`).
  - Decision Tree feature importance ranked discharge disposition first and showed prior visits (`21.2%`) outranked current-stay attributes (`12.4%`).
- **Task 4 — Cluster Analysis:**
  - The team applied a `log1p` transform to visit counts, standardized all `8` stay and visit attributes, and checked clustering tendency (`Hopkins = 0.045`).
  - On a `10,000`-patient sample (`k = 4`), K-means beat Ward linkage across silhouette (`0.237` vs. `0.128`), Davies-Bouldin (`1.484` vs. `1.807`), and Calinski-Harabasz (`1,738` vs. `1,318`).
  - Cluster 30-day readmission rates ranged from `7.3%` (short, simple stays) and `9.8%` (intensive stays) to `11.2%` (prior emergency visits) and `15.4%` (prior inpatient visits).
- **Task 5 — Integrated Insights and Conclusions:**
  - All tasks converged on prior inpatient visits and discharge disposition as top signals, while low lifts, `F1 ~ 0.21`, and `ARI = 0.0495` showed that inpatient data misses post-discharge drivers.

---

## System Requirements and Installation

### Prerequisites

- **Python:** Version `3.10` or newer.
- **Package manager:** `pip`.
- **Dataset file:** Local [diabetic_data.csv](./diabetic_data.csv) in the project root directory.

### Python Packages

The table below lists all required packages from [requirements.txt](./requirements.txt).

| Package | Minimum Version | Role in Notebook |
| :--- | :--- | :--- |
| `ucimlrepo` | `>= 0.0.7` | Supports initial Version 1 UCI data download |
| `pandas` | `>= 2.3.3` | Loads data, cleans tables, and prepares features |
| `numpy` | `>= 1.26.4` | Computes numerical arrays and log transforms |
| `scipy` | `>= 1.14.1` | Computes Cramér's `V` and hierarchical linkage |
| `scikit-learn` | `>= 1.3.1` | Runs scaling, classifiers, clustering, PCA, and metrics |
| `matplotlib` | `>= 3.8.2` | Draws charts, box plots, and dendrograms |
| `seaborn` | `>= 0.13.0` | Plots heatmaps and confusion matrices |
| `mlxtend` | `>= 0.23.4` | Runs Apriori and association rule mining |
| `imbalanced-learn` | `>= 0.11.0` | Applies training-fold random undersampling for k-NN |
| `jupyterlab` | `>= 4.0.9` | Runs interactive Jupyter notebooks locally |
| `ipykernel` | `>= 6.26.0` | Provides the Python kernel for Jupyter execution |

### Local Installation Steps

1. Create a virtual environment in the project root directory.
   ```bash
   python3 -m venv .venv
   ```
2. Activate the virtual environment.
   ```bash
   source .venv/bin/activate
   ```
3. Upgrade `pip` and install the required packages.
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
4. Launch JupyterLab and open the main notebook.
   ```bash
   jupyter lab data_mining.ipynb
   ```
5. Run all cells from top to bottom inside the `.venv` kernel.

---

## Repository Files

The table below lists each tracked project file and its role.

| File | Role |
| :--- | :--- |
| [data_mining.ipynb](./data_mining.ipynb) | Final Version 2 notebook containing executed Tasks 1 through 5 |
| [diabetic_data.csv](./diabetic_data.csv) | Raw Diabetes 130-US Hospitals dataset (`101,766` records, `50` columns) |
| [Predicting Hospital Readmission for Patients with Diabetes.docx](./Predicting%20Hospital%20Readmission%20for%20Patients%20with%20Diabetes.docx) | Full research paper including Sections 1–7, References, AI Usage Log, and Contributions |
| [Data_Mining_Presentation.pptx](./Data_Mining_Presentation.pptx) | Final 14-slide team presentation deck with speaker notes |
| [Programming Project.ipynb](./Programming%20Project.ipynb) | Initial Version 1 notebook covering early Tasks 1 and 2 |
| [requirements.txt](./requirements.txt) | Minimum Python package versions for local installation |
| [checklist.md](./checklist.md) | Earlier Version 1 rubric and task progress tracker |
| [research-questions.md](./research-questions.md) | Earlier Version 1 research question notes |
| [README.md](./README.md) | Project summary, final results, setup guide, and file index |
