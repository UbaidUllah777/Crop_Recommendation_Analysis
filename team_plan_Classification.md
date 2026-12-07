# Team Plan — Group Presentation 2 (Classification)

**Course:** PROG8431 — Data Analysis, Mathematics, Modeling and Algorithms  
**Project:** Crop Recommendation Analysis  
**Assignment:** Group Presentation 2 — Classification (logistic regression and Naive Bayes)  
**Final notebook:** [`Crop_Recommendation_Workshop_Classification.ipynb`](Crop_Recommendation_Workshop_Classification.ipynb)  
**Member branches:** `classification/rangeetha`, `classification/ubaid`, `classification/koushik`  
**Integration branch:** _[to confirm, e.g. `Worshop/classification`]_ — each member branch merges only through a reviewed pull request  
**Repository:** [UbaidUllah777/Crop_Recommendation_Analysis](https://github.com/UbaidUllah777/Crop_Recommendation_Analysis)  
**Submission format:** Jupyter notebook (`.ipynb`) with HTML export; confirm against the assignment instructions  
**Team number:** _[add — required in the notebook's title cell]_



## 1. Project goal and research question

**Problem analysis statement:** In Workshop C, regression predicted the soil nitrogen level (`N`) at which each crop grows well. A grower usually needs a simpler, yes-or-no answer: does this field's crop belong to the high-nitrogen group? A wrong answer can mean under-fertilising a nitrogen-hungry crop (yield loss) or wasting fertiliser on one that needs little.

**Research question:** From soil and climate measurements, and whether the crop is a legume, how accurately can we classify a row as **High N (N ≥ 50)** or **Low N (N < 50)**, and which classifier from class (logistic regression or Naive Bayes) does it better?

Workshop C predicted `N` as a number. This assignment turns `N` into a binary dependent variable, splits the augmented dataset into training and test sets, builds the two classifiers shown in class, and compares their train and test confusion matrices using accuracy, balanced accuracy and sensitivity.

The notebook reads `crop_study_file.csv`, the augmented study file created by the Workshop C notebook (section 2.9): **2,200 rows, 22 crops (100 rows each), 47 columns**.

**Method boundary:**   `ColumnTransformer` with `OneHotEncoder(drop="first")`, `LogisticRegression(penalty=None, max_iter=5000)`, `GaussianNB()`, a 0.5 probability cutoff and confusion matrices. 

- **80/20 split**  to keep exactly the same rows as the Workshop C regression.
- **KS and chi-square comparability tests**, reused from Workshop C.
- **Balanced accuracy and sensitivity**, calculated directly from the confusion matrix.
- **`StandardScaler`**, used only in the section 10 check so logistic regression converges with 24 predictors.
- **A two-predictor decision-boundary chart**, 



**Interpretation boundary:** Classifications describe associations in this teaching dataset. They are not fertiliser recommendations, causal effects or verified advice for real farms.

## 2. Team members, responsibilities and speaking order

| Member | Student ID | GitHub | Branch | Responsibility | Presentation order |
|---|---|---|---|---|---|
| **Rangeetha** (Member 1) | **9081357** | [rangeethasajeer-debug](https://github.com/rangeethasajeer-debug) | `classification/rangeetha` | Title and team table, Problem and approach, notebook sections 1–6: setup and configuration, loading the study file, dependent variable (High N), predictors, train/test split and comparability checks, one-hot encoding | **Part 1 — 0:00–2:15** |
| **Ubaid Ullah** (Member 2) | **9110715** | [UbaidUllah777](https://github.com/UbaidUllah777) | `classification/ubaid` | Notebook sections 7–8: logistic regression (fit, execution time, odds ratios) and Naive Bayes (fit, execution time), with train and test confusion matrices for both; repository settings as repository owner | **Part 2 — 2:15–4:15** |
| **Koushik Balne** (Member 3) | **9087547** | [koushikbalne97](https://github.com/koushikbalne97) | `classification/koushik` | Notebook sections 9–11: the three measures, choice of best classifier, decision-boundary explanation, when logistic regression is preferred, conclusion; final integrated run, HTML export and submission | **Part 3 — 4:15–7:00** |



## 3. Work in the notebook

The assignment lists its requirements in its own order, and the notebook numbers its sections 1–11, so the two numbers differ. This plan always refers to **notebook sections**.

| Assignment requirement | Notebook section | Owner |
|---|---|---|
| 1. Team number, member names and IDs | Title cell | Member 1 |
| 2. Setup and configuration | 1: Environment setup | Member 1 |
| 3. Augmented dataset; binary dependent variable (transform if needed) | 2: Load the dataset; 3: Dependent variable; 4: Predictors | Member 1 |
| 4. Train/test split | 5: Split test/train; 6: One-hot encoding | Member 1 |
| 5. Build the classifiers (logistic regression, Naive Bayes) | 7: Logistic regression; 8: Naive Bayes | Member 2 |
| 6. Compare confusion matrices (train and test); accuracy, balanced accuracy and one other measure; choose the best and give reasons; when other classifiers are preferred | 9: Compare the classifiers; 10: When logistic regression is preferred; 11: Conclusion | Member 3 |
| 7. Explain any tools beyond the class demo | Notes in sections 5, 9 and 10 | All |
| 8. Seven-minute presentation from the notebook | Whole notebook | All |

| Notebook section | Owner | Planned / implemented content | Status |
|---|---|---|---|
| Title, Problem and approach | Member 1 | Team list; classification question; link to Workshop C | Written; **team number still to add** |
| 1: Environment setup | Member 1 | Commented `requirements.txt` install, demo workspace reset, imports, one configuration cell (`TRAIN_SIZE = 0.80`, `RANDOM_STATE = 6174`, `N_THRESHOLD = 50`, `CUTOFF = 0.5`, α = 0.05) | Confirmed on full run |
| 2: Load the augmented dataset | Member 1 | Reads `crop_study_file.csv` (stops with a clear message if missing); rebuilds crop name from the 21 dummies (apple = reference) | Confirmed on full run |
| 3: Dependent variable | Member 1 | `High_N = 1 if N ≥ 50`; why the existing binary columns are not used; crop table | Confirmed on full run |
| 4: Predictors | Member 1 | 7 predictors; `N` and crop-level variables excluded, with reasons | Written |
| 5: Split test/train | Member 1 | 80/20 split, seed 6174; class counts; chi-square and KS comparability table | Confirmed on full run; all nine checks pass |
| 6: One-hot encoding | Member 1 | Demo `ColumnTransformer`; `show_confusion()` helper repeating the demo's confusion-matrix steps | Confirmed on full run |
| 7: Logistic regression | Member 2 | Demo pipeline, execution time, coefficients and odds ratios, train/test confusion matrices | Confirmed on full run |
| 8: Naive Bayes | Member 2 | Demo pipeline, execution time, train/test confusion matrices | Confirmed on full run |
| 9: Compare the classifiers | Member 3 | Three measures with reasons; comparison table; side-by-side test confusion matrices; best classifier; decision-boundary chart (temperature vs pH); table of spreads; per-crop accuracy | Confirmed on full run |
| 10: When logistic regression is preferred | Member 3 | Refit with the 24 Workshop C regression predictors; circumstances where each classifier (and other lecture techniques) is preferred | Confirmed on full run |
| 11: Conclusion | Member 3 | Summary, best classifier, limitations | Written; numbers match the run |



