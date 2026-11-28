# CSIT 558 – Data Mining Project Checklist

High-level progress audit comparing [CSIT 558 Programming Project Fall 2026.pdf](./CSIT%20558%20Programming%20Project%20Fall%202026.pdf) against [Programming Project.ipynb](./Programming%20Project.ipynb), [research-questions.md](./research-questions.md), [README.md](./README.md), and [requirements.txt](./requirements.txt).

**Final Submission Deadline:** Wednesday, December 2, 2026 (Week 12) | **Total Points:** 40

---

## Rubric Progress Overview (40 Points)

| Rubric Component | Points | Status | Current Coverage |
| :--- | :---: | :--- | :--- |
| **Task 1:** Problem formulation, data understanding, and preparation | 4 | Partial | Dataset description, EDA + 4 visualizations, and cleaning done; modeling feature prep & consulting context paragraph remaining |
| **Task 2:** Frequent pattern and association rule mining | 6 | Remaining | Not started (`mlxtend` not yet added) |
| **Task 3:** Classification | 9 | Remaining | Not started |
| **Task 4:** Cluster analysis | 9 | Remaining | Not started |
| **Task 5:** Integrated insights and conclusions | 4 | Remaining | Not started |
| **Report quality and code quality** *(organization, clarity, reproducibility)* | 4 | Partial | Notebook sections 1–4 executed, `README.md` & `requirements.txt` ready; full clean run + 8–12 page PDF report remaining |
| **Presentation and Q&A** | 2 | Remaining | 10-minute presentation + slides + 3–5 min Q&A prep remaining |
| **AI Usage Log** | 2 | Remaining | Formal log (≥5 entries, ≥2 verification/correction examples) remaining |
| **Total** | **40** | **In Progress** | Foundation & Task 1 EDA/cleaning complete |

---

## Prerequisites, Dataset Selection & Required Tools (Sections 3–4)

- [x] **Dataset selection criteria verified:** UCI ID `296` (*Diabetes 130-US Hospitals for Years 1999–2008*) has `101,766` records (≥5,000), `50` attributes (≥10), mixed numeric & categorical features, missing/noisy values, clear target (`readmitted`), public academic access, and anonymized IDs (no PII).
- [x] **Core Python environment & documentation:** Python `3.10.4`, `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`, `ucimlrepo`, `jupyterlab`, and `ipykernel` documented in [README.md](./README.md) and [requirements.txt](./requirements.txt).
- [ ] **Add `mlxtend`:** Install/import `mlxtend` for Apriori and association rules (Task 2) and add it to [requirements.txt](./requirements.txt) and [README.md](./README.md).
- [ ] **Consistent random seed:** *(Partial)* `random_state=42` is set in `mutual_info_classif` and `IsolationForest`; apply a consistent global seed across all upcoming Tasks 2–4 splits, tuning, and clustering.

---

## Task 1: Problem Formulation, Data Understanding, and Preparation (4 Points)

- [x] **Three research questions defined:** Formulated in [research-questions.md](./research-questions.md), [README.md](./README.md), and Cell 0 of [Programming Project.ipynb](./Programming%20Project.ipynb).
- [ ] **Business / clinical problem formulation:** Add a brief consulting-context narrative in the notebook tying the 3 research questions to reducing preventable `<30`-day hospital readmissions.
- [x] **Describe the dataset:** Size (`101,766` × `50`, `71,518` unique patients), attributes & types (`schema_audit`), class distribution (`NO` `53.91%`, `>30` `34.93%`, `<30` `11.16%`), and source (Cerner Health Facts / Strack et al., 2014) completed in Section 2.
- [x] **Exploratory data analysis (EDA):** Numeric & categorical summary stats, distributions, correlations (`Pearson`, `Spearman`, `Chi-square`/`Cramér's V`, `mutual_info_classif`), and **4 meaningful visualizations** with interpretations completed in Section 3.
- [x] **Clean the data with justifications:** Missingness flags (`df_missing_flags`), placeholder/drop/imputation decisions (`df_clean`: `101,742` × `48`), patient deduplication & expired/hospice flags (`df_clean_patient_dedup`: `69,962` × `48`), and outlier audit/winsorization (`df_clean_robust`) completed in Section 4.
- [ ] **Prepare features for mining & modeling:** *(Partial — `RobustScaler` & exploratory `OrdinalEncoder` implemented)* Still remaining:
  - [ ] Group ICD-9 `diag_1` codes into clinical categories (needed for RQ2, Task 2, and Task 3).
  - [ ] Engineer/encode features for classification & clustering (`OneHotEncoder` / `OrdinalEncoder`, target encoding, and RQ3 `"Unknown"` vs. mode/complete-case dataset variants).
  - [ ] Discretize/bin continuous and count variables into categorical items for Task 2 pattern mining.

---

## Task 2: Frequent Pattern and Association Rule Mining (6 Points)

- [ ] **Transaction-style representation:** Transform discretized clinical/demographic/utilization features into a one-hot boolean transaction matrix.
- [ ] **Apriori with ≥3 minimum support thresholds:** Run `apriori` across at least 3 `min_support` values, report frequent itemset counts for each, and discuss threshold effects.
- [ ] **Association rules across ≥2 minimum confidence thresholds:** Evaluate rules using `support`, `confidence`, and `lift` across at least 2 `min_confidence` settings.
- [ ] **Top 10 rules & critical interpretation:** Present the top 10 rules, interpret at least 5 in plain language, and identify + explain at least 1 high-confidence but misleading/uninteresting rule (e.g., low lift).
- [ ] **Decision support:** Discuss how discovered patterns inform clinical readmission interventions.

---

## Task 3: Classification (9 Points)

- [ ] **Stratified train/test split & validation strategy:** Define stratified splitting (accounting for `patient_nbr` deduplication/grouping to prevent leakage) and cross-validation strategy.
- [ ] **Build & compare ≥3 classifiers:** Train Decision Tree, Naïve Bayes, and k-Nearest Neighbors (plus any additional baseline/ensemble models).
- [ ] **Hyperparameter tuning:** Systematically tune ≥2 hyperparameters per applicable model (e.g., `GridSearchCV` / `RandomizedSearchCV` with CV).
- [ ] **Model evaluation & class imbalance handling:** Report confusion matrix, accuracy, precision, recall, and F1-score for every model; explain imbalance handling and why accuracy alone is insufficient (`11.16%` `<30` minority rate).
- [ ] **Decision Tree visualization & feature importance:** Visualize/interpret the Decision Tree (or feature importances) and identify the top influential predictors.
- [ ] **Error analysis & deployment recommendation:** Analyze where the best model fails and why, and recommend a model for deployment with justification.

---

## Task 4: Cluster Analysis (9 Points)

- [ ] **Attribute selection, scaling & clustering tendency:** Select and scale appropriate attributes (e.g., `df_clean_robust`), justify selection, and assess clustering tendency (Hopkins statistic or visual distance inspection).
- [ ] **Apply ≥2 clustering families:** Implement at least two distinct families:
  - [ ] Partitioning (K-Means or K-Medoids)
  - [ ] Hierarchical (Agglomerative with dendrogram and ≥2 linkage options, on representative sample if needed for memory)
  - [ ] Density-based (DBSCAN, HDBSCAN, or OPTICS)
- [ ] **Justified parameter / $k$ selection:** Use elbow method, silhouette analysis, or $k$-distance plots.
- [ ] **Intrinsic & extrinsic evaluation:** Report intrinsic metrics (silhouette, Davies-Bouldin, or Calinski-Harabasz) and ≥1 extrinsic metric (Adjusted Rand Index or homogeneity/completeness against `readmitted`).
- [ ] **Visualize & profile clusters:** Project clusters via PCA or t-SNE/UMAP and profile what distinguishes each cluster.
- [ ] **Compare methods & noise handling:** Compare stability/meaningfulness across methods and discuss noise/outlier handling.

---

## Task 5: Integrated Insights and Conclusions (4 Points)

- [ ] **Cross-task synthesis:** Connect findings across Tasks 2, 3, and 4 (e.g., alignment between cluster profiles, association rules, and top classification predictors).
- [ ] **Answer Task 1 research questions with evidence:** Provide data-backed conclusions for RQ1, RQ2, and RQ3.
- [ ] **Limitations & next steps:** Discuss data quality, systematic missingness/bias, modeling assumptions, risks, ethics, and ≥3 concrete next steps.

---

## Deliverables, Code/Report Quality & AI Policy (Sections 6 & 8 — 8 Points)

- [ ] **Clean, fully executed `.ipynb` notebook:** *(Partial — Sections 1–4 executed)* Complete Tasks 2–5 and re-run top-to-bottom without errors with all outputs visible.
- [ ] **Project Report PDF (8–12 pages excluding appendices):**
  - [ ] Introduction & objectives
  - [ ] Data description & preparation
  - [ ] Methods & results for Tasks 2, 3, and 4
  - [ ] Integrated insights
  - [ ] Limitations & future work
  - [ ] References & Appendix (AI Usage Log + individual contribution statement)
- [ ] **Presentation & Q&A (2 pts):** Prepare 10-minute team presentation slides (submit before presenting) and prepare for 3–5 minutes of Q&A across all team members.
- [ ] **AI Usage Log (2 pts):** Document ≥5 meaningful entries (tool, purpose, prompt/summary, verification/modification) and ≥2 specific cases where AI output was checked, corrected, or rejected (confirming no PII was shared).

---

## Research Questions Readiness Tracker (`research-questions.md`)

- **RQ1 — Prior visit history vs. current hospital stay:**
  - [x] Unclipped utilization counts (`number_inpatient`, `number_emergency`, `number_outpatient`) and current-stay counts (`time_in_hospital`, `num_lab_procedures`, `num_procedures`, `num_medications`) preserved in `df_clean` alongside scaled `df_clean_robust`.
  - [ ] Compare predictive power, association rules, and feature importances between prior-visit vs. current-stay features in Tasks 2–3 & synthesize in Task 5.
- **RQ2 — Clinical diagnosis & patient demographics:**
  - [x] `age` brackets, string-formatted `diag_1` (21 missing entries cleaned), and `11.16%` `<30` encounter baseline preserved in `df_clean`.
  - [ ] Group `diag_1` ICD-9 codes into clinical chapters, quantify `<30` readmission rates vs. the `11.2%` baseline across `age` × diagnosis groups, and validate in Tasks 2–5.
- **RQ3 — Systematic missingness & `"Unknown"` imputation impact:**
  - [x] Standardized missingness (`df_raw_std`) and binary indicator flags (`df_missing_flags` across all 9 incomplete columns, covering `race`, `payer_code`, `medical_specialty`, `A1Cresult`, `max_glu_serum`, `weight`, `diag_1`–`3`) preserved.
  - [ ] Test whether missingness is systematic vs. random (MCAR/MAR/MNAR checks) and compare `"Unknown"`-imputed vs. non-`"Unknown"` pipelines in Task 3 classification and Task 4 clustering.
