# CSIT558-Data-Mining-Project

Programming Project for **CSIT 558 – Data Mining** at Montclair State University.

## Project Overview & Dataset

This project explores hospital readmission patterns among diabetic patients using the **Diabetes 130-US Hospitals for Years 1999–2008** dataset from the UCI Machine Learning Repository (ID `296`).

- **Source:** Cerner **Health Facts** national electronic health record (EHR) warehouse covering 130 U.S. hospitals and integrated delivery networks (1999–2008).
- **Scale:** `101,766` inpatient encounters across `50` attributes (`2` identifiers, `47` clinical/demographic/medication features, and `1` target variable `readmitted`).
- **Primary Reference:** Strack, B., DeShazo, J. P., Gennings, C., Olmo, J. L., Ventura, S., Cios, K. J., & Clore, J. N. (2014). *Impact of HbA1c Measurement on Hospital Readmission Rates: Analysis of 70,000 Clinical Database Patient Records*. BioMed Research International, 2014, 781670.

---

## Research Questions

The project investigates three research questions (also tracked in [`research-questions.md`](./research-questions.md)):

1. **Prior visit history vs. current hospital stay:** How do prior healthcare utilization counts (`number_inpatient`, `number_emergency`, `number_outpatient`) compare against current-stay resource intensity (`time_in_hospital`, `num_lab_procedures`, `num_procedures`, `num_medications`) in distinguishing `<30`-day readmissions from `>30` and `NO`?
2. **Clinical diagnosis & patient demographics:** Across age brackets and primary diagnosis groups (`diag_1`, after cleaning its 21 missing entries and grouping ICD-9 codes), which patient groups carry disproportionately high `<30`-day readmission rates relative to the `11.2%` baseline?
3. **Systematic missingness & modeling impact:** Because missingness ranges from `2.2%` (`race`) to `~40%–49%` (`payer_code`, `medical_specialty`) and `>83%–96%` (`A1Cresult`, `max_glu_serum`, `weight`), is that missingness systematic rather than random—and how could filling missing values with a label like `"Unknown"` create artificial patterns in clustering or classification?

---

## Local Prerequisites & Setup

### System Requirements
- **Python:** `3.10+` (tested on Python `3.10.4`; required for PEP 585 type hints used in the notebook and `scipy>=1.14`)
- **Package Manager:** `pip`
- **Internet Access:** Required when running `fetch_ucirepo(id=296)` to download the dataset from the UCI ML Repository

### Required Python Packages (Minimum / Tested Versions)

All dependencies are listed in [`requirements.txt`](./requirements.txt):

| Package | Minimum / Tested Version | Role in Notebook |
| :--- | :--- | :--- |
| `ucimlrepo` | `>= 0.0.7` | Fetches UCI ML Repository dataset ID `296` |
| `pandas` | `>= 2.3.3` | Data loading, schema auditing, EDA tables, and cleaning |
| `numpy` | `>= 1.26.4` | Numerical operations and missing-value standardization |
| `scipy` | `>= 1.14.1` | Skewness, kurtosis, Pearson/Spearman tests, Chi-square, Z-score/MAD |
| `scikit-learn` | `>= 1.3.1` | `SimpleImputer`, `OrdinalEncoder`, `RobustScaler`, `mutual_info_classif`, `IsolationForest` |
| `matplotlib` | `>= 3.8.2` | Multi-panel figure layout and chart rendering |
| `seaborn` | `>= 0.13.0` | Statistical visualizations (countplots, histograms/KDE, heatmaps) |
| `mlxtend` | `>= 0.23.0` | Frequent pattern mining (`apriori`, `association_rules`) in Task 2 |
| `jupyterlab` | `>= 4.0.9` | Local Jupyter runtime (or `notebook >= 7.0.6`) |
| `ipykernel` | `>= 6.26.0` | Python kernel for Jupyter execution (includes `ipython >= 8.17.2` for `display()`) |

### Installation & Running Locally

1. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   ```

2. **Install all prerequisites from `requirements.txt`:**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

3. **Launch JupyterLab and open the notebook:**
   ```bash
   jupyter lab "Programming Project.ipynb"
   ```
   *(Alternatively, open [`Programming Project.ipynb`](./Programming%20Project.ipynb) in VS Code or Jupyter Notebook and select the `.venv` Python kernel.)*

> **Databricks Note:** Cell 1 of [`Programming Project.ipynb`](./Programming%20Project.ipynb) keeps `# pip install ucimlrepo` commented out for local runs using `requirements.txt`; uncomment it if running in a Databricks cluster where `ucimlrepo` is not pre-installed.

---

## Repository Structure & Notebook Workflow

| File | Description |
| :--- | :--- |
| [`Programming Project.ipynb`](./Programming%20Project.ipynb) | Main Jupyter notebook covering dataset loading, description, EDA, cleaning, feature prep, and mining tasks |
| [`research-questions.md`](./research-questions.md) | Project research questions guiding downstream modeling and analysis |
| [`checklist.md`](./checklist.md) | Rubric and task progress tracker |
| [`requirements.txt`](./requirements.txt) | Minimum/tested Python package requirements for local execution |
| [`README.md`](./README.md) | Project overview, research questions, and local setup instructions |

### Notebook Sections (`Programming Project.ipynb`)
1. **Setup & Diagnosis Verification:** Imports libraries, extracts `encounter_id`/`patient_nbr`, standardizes `'?'` and lab `'None'` placeholders into `df_raw_std`, and verifies ICD-9 `250*` diabetes diagnosis presence across `diag_1`–`diag_3`.
2. **Dataset Description:** Documents source/citation, size & memory footprint, 50-column schema & dtype audit, and `readmitted` class distribution.
3. **Exploratory Data Analysis (EDA):** Summary statistics (parametric & non-parametric), distributions & missingness audit, correlations & feature-target associations (`Pearson`, `Spearman`, `Chi-square`/`Cramér's V`, `mutual_info_classif`), and four visualizations.
4. **Data Cleaning (With Justifications):** Produces:
   - `df_raw_std` & `df_missing_flags` (preserving missingness provenance for RQ3)
   - `df_clean` (encounter-level cleaned dataset preserving the `~11.2%` baseline, clean `diag_1`, and unclipped utilization counts for RQ1/RQ2)
   - `df_clean_patient_dedup` (first encounter per `patient_nbr`, excluding expired/hospice discharges)
   - `df_clean_robust` (99th-percentile upper winsorization + `RobustScaler`)
5. **Feature Preparation & Engineering (Task 1):** Adds Strack et al. (2014) 9-group ICD-9 categories + 5 coarse `250*` diabetes subtypes across `diag_1`–`diag_3`, engineered utilization/regimen features, leakage-safe `ColumnTransformer` blueprints, `X_cluster_scaled`, `df_rq3_unknown`, and discretized `df_pattern_items`.
6. **Frequent Pattern & Association Rule Mining (Task 2 — In Progress):**
   - **6.1 Transaction-Style Representation:** Builds the patient-level boolean basket matrix `df_tx_bool` (`pd.get_dummies(..., dtype=bool)`) with presence-only pruning ready for Apriori.
