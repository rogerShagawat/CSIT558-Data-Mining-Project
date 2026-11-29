# AI Usage Log — CSIT 558 Data Mining Programming Project

**Course:** CSIT 558 – Data Mining (Fall 2026), Montclair State University  
**Dataset:** Diabetes 130-US Hospitals for Years 1999–2008 (UCI ML Repository ID `296`)  
**Notebook:** [`Programming Project.ipynb`](./Programming%20Project.ipynb)  
**Project Tracker:** [`checklist.md`](./checklist.md)

---

## 1. Agentic Coding Workflow & Human-in-the-Loop Governance

This project uses **agentic coding** via **Antigravity** (powered by **Gemini 4 Hydrogen**) operating in an iterative **Plan → Review → Approve → Execute → Verify** workflow (`/plan` mode):

1. **Structured Planning & Author Direction:**  
   Before any code or documentation is modified, the agent inspects the workspace and drafts a detailed Markdown implementation plan artifact (`*_plan.md`).

2. **Active Author Review & Artifact Modification:**  
   I actively review each plan artifact, answer open design questions, leave inline line-level comments requesting changes to artifacts, and steer methodological decisions before granting approval.

3. **Local Execution & Empirical Auditing:**  
   After approved edits are applied, I run [`Programming Project.ipynb`](./Programming%20Project.ipynb) locally in Jupyter, inspect the real `101,766`-row / `69,962`-patient outputs and visualizations, and initiate follow-up review cycles whenever numbers, plots, or assumptions need refinement.

4. **Privacy & Academic Integrity Compliance:**  
   Only publicly available, de-identified UCI Machine Learning Repository data (`ID 296`) is used—no confidential or personally identifying information (PII) has been entered into any AI tool. Every code cell, metric, and interpretation has been verified against executed notebook outputs and cited literature.

---

## 2. Detailed AI Usage Entries

> *Minimum required: 5 meaningful entries — **7 entries logged to date**.*

### Entry 1 — Dataset Description, EDA (4 Visualizations) & Justified Cleaning (`Sections 1–4`)
- **Tool Used:** Antigravity Agentic Coding (`Gemini 4 Hydrogen`)
- **Purpose:** Describe UCI ID `296` (size, attributes, types, class distribution, source), run EDA with 4 visualizations, and clean missing values, duplicates, and outliers with Markdown justifications.
- **Prompt / Task Summary:** Requested `/plan` to build the initial data understanding, exploratory analysis, and cleaning pipeline in [`Programming Project.ipynb`](./Programming%20Project.ipynb), followed by requests to align cleaning with [`research-questions.md`](./research-questions.md) and add a Research Questions header block.
- **Author Review, Verification & Modifications:**
  - Provided [`research-questions.md`](./research-questions.md) and directed modifying the plan so cleaning preserves both the encounter-level `df_clean` (`101,742 × 48`) and auxiliary RQ-ready objects (`df_missing_flags`, `df_clean_patient_dedup`, `df_clean_robust`).
  - Executed the notebook locally and caught that `Time in Hospital (Days)` in Visualization 2 looked wiggly with a continuous KDE overlay on integer days—directing a fix to `discrete=True` (`kde=False`).

---

### Entry 2 — Local Environment Documentation, `requirements.txt` & Notebook Cleanup
- **Tool Used:** Antigravity Agentic Coding (`Gemini 4 Hydrogen`)
- **Purpose:** Document local prerequisites, minimum/tested package versions, research questions, and current project progress in [`README.md`](./README.md) and [`requirements.txt`](./requirements.txt).
- **Prompt / Task Summary:** Requested `/plan` to create a README covering local prerequisites and research questions, and later an updated overview incorporating `mlxtend` and completed Task 1–2 progress.
- **Author Review, Verification & Modifications:**
  - Directed creating [`requirements.txt`](./requirements.txt) alongside [`README.md`](./README.md) with minimum/tested versions matching the local environment (`mlxtend 0.23.4`).
  - Instructed removing Databricks-specific notes from `README.md`, deleting the `# pip install ucimlrepo` cell from [`Programming Project.ipynb`](./Programming%20Project.ipynb) for clean local Jupyter runs, and keeping the reference PDF excluded from `README.md`.

---

### Entry 3 — Task 1 Feature Preparation & Section 5 Output Audit (`Section 5`)
- **Tool Used:** Antigravity Agentic Coding (`Gemini 4 Hydrogen`)
- **Purpose:** Group ICD-9 codes into clinical categories (`diag_1`, `diag_2`, `diag_3`), engineer RQ1–RQ3 features, build leakage-safe `ColumnTransformer` blueprints, and discretize features for pattern mining.
- **Prompt / Task Summary:** Requested `/plan` for Task 1 feature preparation, directed grouping `diag_2` and `diag_3` alongside `diag_1` for RQ2 expansion, asked whether `Diabetes` (`250*`) should be split further, and later requested reviewing the executed Section 5 outputs.
- **Author Review, Verification & Modifications:**
  - Approved the dual-level proposal (keeping the 9 Strack et al. clinical categories intact while adding coarse `250*` complication subtypes).
  - Ran Section 5 locally on all `101,766` encounters and initiated an output review—catching `diag_3` `"250"` mode inflation (`16.86%` → `18.26%`), directing `diag_2`/`diag_3` imputation to `"Missing"` (`→ No_Secondary_Diag`), requesting `Diabetes_Unspecified_3Digit` for bare `"250"`, and dropping `weight` from `df_rq3_unknown` (`96.86%` missing) with explicit justification.

---

### Entry 4 — Rubric Audit & Living Project Checklist (`checklist.md`)
- **Tool Used:** Antigravity Agentic Coding (`Gemini 4 Hydrogen`)
- **Purpose:** Compare the assignment PDF rubric against [`Programming Project.ipynb`](./Programming%20Project.ipynb) and [`research-questions.md`](./research-questions.md) to track completed vs. remaining work.
- **Prompt / Task Summary:** Requested `/plan` to audit all rubric sections and deliverables and create [`checklist.md`](./checklist.md).
- **Author Review, Verification & Modifications:**
  - Directed using standard GitHub task checkboxes (`- [x]` / `- [ ]`) across all 40-point rubric sections plus the Research Questions Readiness Tracker.
  - Instructed keeping completed `[x]` items as history in [`checklist.md`](./checklist.md) while updating `checklist_plan.md` to track only unimplemented items.

---

### Entry 5 — Task 2 (Steps 1–2): Boolean Transactions, Apriori & RQ1–RQ3 Synthesis (`Sections 6.1–6.2`)
- **Tool Used:** Antigravity Agentic Coding (`Gemini 4 Hydrogen`)
- **Purpose:** Build the market-basket transaction matrix, run `apriori` across `≥5` minimum support thresholds, analyze threshold effects, and connect findings to RQ1–RQ3.
- **Prompt / Task Summary:** Requested `/plan` incrementally: first Transaction-style representation only, then `apriori` across 6 support thresholds (deferring threshold discussion), then threshold-effects discussion and RQ1–RQ3 interpretation.
- **Author Review, Verification & Modifications:**
  - Left inline line comments on plan artifacts approving `df_clean_patient_dedup` (`69,962` patients) and presence-only pruning (`df_tx_bool`: `69,962 × 89`).
  - Installed `mlxtend 0.23.4` locally, approved the 6-threshold grid `[0.40, 0.30, 0.20, 0.10, 0.05, 0.03]` with `max_len=4`, executed Cell 58 locally (`144` → `28,686` itemsets), and selected Option B (`Cell 60` inspecting the `176` `readmitted=<30` sets) to ground `Cell 61`'s RQ1–RQ3 discussion.

---

### Entry 6 — Task 2 (Steps 3–4): Association Rules, Literature Cross-Check & Citations (`Sections 6.3–6.4`)
- **Tool Used:** Antigravity Agentic Coding (`Gemini 4 Hydrogen`)
- **Purpose:** Generate association rules across `≥3` confidence thresholds evaluated by support, confidence, and lift; interpret top rules and misleading low-lift rules; discuss clinical decision support; and cross-check findings against medical literature.
- **Prompt / Task Summary:** Requested `/plan` for rule generation across `≥3` `min_confidence` settings, followed by requests to discuss the rules, unpack additional top rules, and cross-check them against cited online sources and clinical papers.
- **Author Review, Verification & Modifications:**
  - Reviewed the confidence grid and requested adding `min_confidence = 0.10` alongside `[0.50, 0.65, 0.80, 0.90]` to examine low-base-rate `<30` rules (`280,320` → `11,280` rules).
  - Ran Cell 63 locally, approved updating Cell 63 with `display.max_colwidth = None` and re-executing to remove `...` truncation, and required verified DOIs/PMIDs for Strack et al. (2014), ADA (2025), Mandel et al. (2019), and Mathioudakis et al. (2024).

---

### Entry 7 — Task 3 (Step 1): Stratified 70/15/15 Split & Validation Strategy Comparison (`Sections 7.1–7.2`)
- **Tool Used:** Antigravity Agentic Coding (`Gemini 4 Hydrogen`)
- **Purpose:** Split data into stratified Training, Validation, and Test sets and empirically + theoretically compare multiple validation strategies before selecting the primary CV method.
- **Prompt / Task Summary:** Requested `/plan` for a stratified Train/Validation/Test split and comparison of multiple validation strategies beyond `k`-fold CV, followed by an output review and reassessment of the chosen validation strategy.
- **Author Review, Verification & Modifications:**
  - Confirmed `df_clean_patient_dedup`, the `70/15/15` split ratio, and the benchmarked validation suite via inline artifact comments.
  - Executed Cells 65 & 67 locally and initiated a reassessment review of `StratifiedKFold(k=5)` (`F1 = 0.2085 ± 0.0024`) vs. encounter-level `StratifiedGroupKFold(k=5)` (`F1 = 0.2635 ± 0.0026`, `PR-AUC = 0.1967`).

---

## 3. Documented Cases Where AI Output Was Checked, Corrected, or Rejected

> *Minimum required: 2 documented verification/correction cases — **4 cases logged to date**.*

### Case 1 — Visualization 2 (`Time in Hospital (Days)`): Corrected Continuous KDE Artifact
- **AI Initial Output:** Plotted `time_in_hospital` (`1–14` integer days) with `bins=14` and `kde=True`, creating a misleading wiggly density curve peaking at each integer.
- **Author Check & Correction:** After executing and inspecting the figure locally, I instructed switching `time_in_hospital` to `sns.histplot(..., discrete=True, kde=False)` with integer x-ticks `1..14`.

### Case 2 — Sections 4.1 & 5.1 (`diag_2`/`diag_3` Mode Imputation & `df_rq3_unknown`): Caught Fabricated Diagnoses
- **AI Initial Output:** Imputed low-missingness `diag_2` and `diag_3` using `SimpleImputer(strategy="most_frequent")`, merged bare `"250"` into `Diabetes_Other_Unspecified`, and left `weight` (~96.9% missing) uncleaned inside `df_rq3_unknown`.
- **Author Check & Correction:** After running Section 5 locally and requesting an output review, we discovered mode imputation had filled `1,423` missing `diag_3` rows with `"250"`, artificially inflating `diag_3` Diabetes prevalence from `16.86%` to `18.26%`. I directed switching `diag_2`/`diag_3` to `"Missing"` (`→ No_Secondary_Diag`), adding `Diabetes_Unspecified_3Digit` for bare `"250"`, and explicitly dropping `weight` in `df_rq3_unknown` with written justification.

### Case 3 — Sections 6.3–6.4 (Truncated Rules & Uncited Literature Cross-Check): Enforced Complete Outputs & DOIs/PMIDs
- **AI Initial Output:** Pandas truncated several long `Antecedents` strings with `...` in Cell 63, and the initial literature cross-check lacked full bibliographic identifiers.
- **Author Check & Correction:** I approved updating Cell 63 with `pd.option_context("display.max_colwidth", None, "display.width", 1000)` and re-executing before finalizing Section 6.4, and required full verified citations (`Strack et al., 2014` DOI `10.1155/2014/781670`; `ADA, 2025` DOI `10.2337/dc25-S016`; `Mandel et al., 2019` DOI `10.1080/20009666.2019.1593782`; `Mathioudakis et al., 2024` DOI `10.1111/nyas.15190`).

### Case 4 — Environment & Documentation Scope: Rejected Databricks Artifacts & PDF Exposure
- **AI Initial Output:** Initial drafts included Databricks-specific notes, retained a `# pip install ucimlrepo` notebook cell, and proposed listing the reference PDF in `README.md`.
- **Author Check & Correction:** I directed removing Databricks-specific references, deleting the `# pip install ucimlrepo` cell from the notebook, and excluding the reference PDF from `README.md`.

---

## 4. Ongoing Log Protocol (Remaining Tasks 3–5)

As Tasks 3 (Classifiers, Hyperparameter Tuning, Evaluation, Error Analysis), 4 (Cluster Analysis), and 5 (Integrated Insights & Research Question Answers) plus the final PDF report and slides are developed, new entries and any further verified corrections will continue to be appended to Section 2 and Section 3 of this log.
