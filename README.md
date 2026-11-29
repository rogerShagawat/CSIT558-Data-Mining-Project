# CSIT558-Data-Mining-Project

Programming Project for **CSIT 558 – Data Mining** at Montclair State University.

## Project Overview & Dataset

This project explores hospital readmission patterns among diabetic patients using the **Diabetes 130-US Hospitals for Years 1999–2008** dataset from the UCI Machine Learning Repository (ID `296`).

- **Source:** Cerner **Health Facts** national electronic health record (EHR) warehouse covering 130 U.S. hospitals and integrated delivery networks (1999–2008).
- **Scale:** `101,766` inpatient encounters across `50` attributes (`2` identifiers, `47` clinical/demographic/medication features, and `1` target variable `readmitted`).
- **Primary Reference:** Strack, B., DeShazo, J. P., Gennings, C., Olmo, J. L., Ventura, S., Cios, K. J., & Clore, J. N. (2014). *Impact of HbA1c Measurement on Hospital Readmission Rates: Analysis of 70,000 Clinical Database Patient Records*. BioMed Research International, 2014, Article ID 781670. DOI: `10.1155/2014/781670`.

---

## Research Questions

The project investigates three research questions (also tracked in [`research-questions.md`](./research-questions.md)):

1. **Prior visit history vs. current hospital stay:** How do prior healthcare utilization counts (`number_inpatient`, `number_emergency`, `number_outpatient`) compare against current-stay resource intensity (`time_in_hospital`, `num_lab_procedures`, `num_procedures`, `num_medications`) in distinguishing `<30`-day readmissions from `>30` and `NO`?
2. **Clinical diagnosis & patient demographics:** Across age brackets and primary diagnosis groups (`diag_1`, after cleaning its 21 missing entries and grouping ICD-9 codes), which patient groups carry disproportionately high `<30`-day readmission rates relative to the `11.2%` baseline?
3. **Systematic missingness & modeling impact:** Because missingness ranges from `2.2%` (`race`) to `~40%–49%` (`payer_code`, `medical_specialty`) and `>83%–96%` (`A1Cresult`, `max_glu_serum`, `weight`), is that missingness systematic rather than random—and how could filling missing values with a label like `"Unknown"` create artificial patterns in clustering or classification?

---

## What Has Been Built So Far

Progress is tracked in [`checklist.md`](./checklist.md). Two core project tasks are complete and executed in [`Programming Project.ipynb`](./Programming%20Project.ipynb):

- **Task 1 — Problem Formulation, Data Understanding & Preparation (Complete):**
  - Documented dataset source, size (`101,766 × 50`, `71,518` unique patients), 50-column schema/dtypes, and class distribution (`NO` `53.91%`, `>30` `34.93%`, `<30` `11.16%`).
  - Completed EDA across numeric/categorical statistics, Pearson/Spearman correlations, Chi-square/Cramér's $V$, `mutual_info_classif`, and **4 visualizations**.
  - Executed justified cleaning producing `df_raw_std`, `df_missing_flags` (`9` binary missingness indicators), `df_clean` (`101,742 × 48`), `df_clean_patient_dedup` (`69,962 × 48` non-expired unique patients), and `df_clean_robust` (99th-percentile winsorization + `RobustScaler`).
  - Engineered ICD-9 clinical groupings (`diag_1`–`diag_3` mapped to the 9 Strack et al. groups + `No_Secondary_Diag` and 5 coarse `250*` diabetes subtypes including `Diabetes_Unspecified_3Digit`), RQ1/RQ2/RQ3 features, leakage-safe `ColumnTransformer` blueprints, `X_cluster_scaled` (`69,962 × 37`), `df_rq3_unknown`, and discretized `df_pattern_items`.
- **Task 2 — Frequent Pattern & Association Rule Mining (Complete):**
  - Built patient-level boolean basket matrix `df_tx_bool` (`69,962 × 89`, `18.19` avg active items/basket) with presence-only pruning of dominant negative/unmeasured labels.
  - Ran `mlxtend` `apriori` (`max_len=4`) across **6 `min_support` thresholds** (`0.40` → `0.03`, yielding `144` → `28,686` itemsets), analyzed threshold effects, and inspected all `176` `readmitted=<30` itemsets (`0.03`) in reference to **RQ1–RQ3**.
  - Generated `association_rules` across **5 `min_confidence` thresholds** (`[0.10, 0.50, 0.65, 0.80, 0.90]`, yielding `280,320` → `11,280` rules), interpreted top clinical and readmission rules, analyzed misleading high-confidence/low-lift rules (`21,693` rules with `conf >= 0.80` & `lift <= 1.05`), outlined hospital care-transition decision support, and cross-checked findings against published literature (Strack et al., 2014; ADA *Standards of Care in Diabetes—2025*).
- **Remaining Work:** Tasks 3–5 (Classification, Cluster Analysis, Integrated Insights/RQ Answers) plus final deliverables tracked in [`checklist.md`](./checklist.md).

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
| `pandas` | `>= 2.3.3` | Data loading, schema auditing, EDA tables, discretization, and cleaning |
| `numpy` | `>= 1.26.4` | Numerical operations and missing-value standardization |
| `scipy` | `>= 1.14.1` | Skewness, kurtosis, Pearson/Spearman tests, Chi-square, Z-score/MAD |
| `scikit-learn` | `>= 1.3.1` | `SimpleImputer`, `ColumnTransformer`, `OneHotEncoder`, `OrdinalEncoder`, `RobustScaler`, `StandardScaler`, `VarianceThreshold`, `mutual_info_classif`, `IsolationForest` |
| `matplotlib` | `>= 3.8.2` | Multi-panel figure layout and chart rendering |
| `seaborn` | `>= 0.13.0` | Statistical visualizations (countplots, histograms/KDE, heatmaps) |
| `mlxtend` | `>= 0.23.4` | Frequent pattern mining (`apriori`, `association_rules`) in Task 2 |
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

---

## Repository Structure & Notebook Workflow

| File | Description |
| :--- | :--- |
| [`Programming Project.ipynb`](./Programming%20Project.ipynb) | Main Jupyter notebook covering dataset loading, description, EDA, cleaning, feature prep, and pattern mining |
| [`research-questions.md`](./research-questions.md) | Project research questions guiding downstream modeling and analysis |
| [`checklist.md`](./checklist.md) | Rubric and task progress tracker |
| [`ai-usage-log.md`](./ai-usage-log.md) | Living AI usage log documenting agentic coding entries, human review, and verified corrections |
| [`requirements.txt`](./requirements.txt) | Minimum/tested Python package requirements for local execution |
| [`README.md`](./README.md) | Project overview, research questions, progress summary, and local setup instructions |

### Notebook Sections (`Programming Project.ipynb`)
1. **Setup & Diagnosis Verification:** Imports libraries, extracts `encounter_id`/`patient_nbr`, standardizes `'?'` and lab `'None'` placeholders into `df_raw_std`, and verifies ICD-9 `250*` diabetes diagnosis presence across `diag_1`–`diag_3`.
2. **Dataset Description:** Documents source/citation, size & memory footprint, 50-column schema & dtype audit, and `readmitted` class distribution.
3. **Exploratory Data Analysis (EDA):** Summary statistics (parametric & non-parametric), distributions & missingness audit, correlations & feature-target associations (`Pearson`, `Spearman`, `Chi-square`/`Cramér's V`, `mutual_info_classif`), and four visualizations.
4. **Data Cleaning (With Justifications):** Produces `df_raw_std`, `df_missing_flags`, `df_clean`, `df_clean_patient_dedup`, and `df_clean_robust`.
5. **Feature Preparation & Engineering (Task 1):** Adds Strack et al. (2014) 9-group ICD-9 categories + 5 coarse `250*` diabetes subtypes across `diag_1`–`diag_3`, engineered utilization/regimen features, leakage-safe `ColumnTransformer` blueprints, `X_cluster_scaled`, `df_rq3_unknown`, and discretized `df_pattern_items`.
6. **Frequent Pattern & Association Rule Mining (Task 2):**
   - **6.1 Transaction-Style Representation:** Builds `df_tx_bool` (`69,962 × 89`) with presence-only pruning.
   - **6.2 Apriori Across 6 Support Thresholds:** Evaluates `[0.40, 0.30, 0.20, 0.10, 0.05, 0.03]`, discusses threshold effects, and inspects the `176` `readmitted=<30` itemsets in reference to RQ1–RQ3.
   - **6.3 Association Rules Across 5 Confidence Thresholds:** Generates and evaluates rules across `[0.10, 0.50, 0.65, 0.80, 0.90]` using `support`, `confidence`, and `lift`.
   - **6.4 Rule Interpretation, Misleading Rules & Decision Support:** Plain-language interpretations of top clinical/readmission rules, high-confidence/low-lift rule analysis, hospital care-transition recommendations, and cited clinical literature cross-check.
