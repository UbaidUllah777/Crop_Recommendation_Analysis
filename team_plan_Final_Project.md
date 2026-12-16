# Team Plan — Final Project (Same climate, less fertilizer)

- **Course** — PROG8431, Data Analysis, Mathematics, Modeling and Algorithms
- **Project** — Crop Recommendation Analysis, Group 6
- **Collaborative notebook** — [Final_Project_Crop_Analyzer.ipynb](Final_Project_Crop_Analyzer.ipynb)
- **Repository** — [UbaidUllah777/Crop_Recommendation_Analysis](https://github.com/UbaidUllah777/Crop_Recommendation_Analysis)
- **Integration branch** — `final-project`. Merge member branches through reviewed pull requests.
- **Data files** — `Crop_recommendation.csv` and `crop_study_file.csv` (from `main`), beside the notebook.

## Problem statement and questions

**How can a grower spend less on nitrogen?** Audience: nutrient-management advisors and farmer associations.

1. **Q1.** Which legumes grow in the same moisture conditions as high-nitrogen crops?
2. **Q2.** How much lower is legumes' soil nitrogen once climate needs are counted, and can a simple field flag detect high nitrogen?
3. **Q3.** Where do soil tests pay off?

**Final hypothesis.** Legumes grow at much lower soil nitrogen than other crops, even after climate needs are accounted for, so climate groups that hold a heavy-nitrogen crop also offer a low-nitrogen legume partner.

## Team responsibilities and presentation

Each member owns the sections and analysis classes below. Ubaid also owns the shared setup and notebook integration.

| Member | ID | Branch | Sections | Class cells (Section 2) | Speaking time |
|---|---|---|---|---|---|
| Rangeetha | 9081357 | `final-project/rangeetha` on the Rangeetha fork | 1, 3–6: use case, data sources, data in one minute, tests, PCA | `CropAnalyzer`, `HypothesisTester`, `FieldPCA` | 0:00–6:00 |
| Koushik Balne | 9087547 | `final-project-koushik` | 7–8: final dataset and split, clustering | `StudyData`, `ClimateClusterer` | 6:00–9:00 |
| Ubaid Ullah | 9110715 | `final-project-ubaid` | 2: shared setup and integration. 9–12: linear regression and backward selection, logistic regression and Gaussian Naive Bayes, soil-test analysis, hypothesis and conclusion | `NitrogenModels`, `SoilTestAdvisor` | 9:00–15:00 |

**Ubaid owns the repository and integration.** He maintains the shared imports, configuration and data loading, and runs final checks. Rangeetha's Sections 1 and 3–6 and Koushik's Sections 7–8 are already merged into `final-project` through PRs #20 and #21. Ubaid integrates Sections 9–12 with their analysis in the same notebook.

## What each owner checks

- **Rangeetha** — the use case stays near 500 words (currently 510); the dataset reasons in Section 3; the one-minute script in Section 4; every test in Section 5 shows what it decides; the PCA discussion links to Q1 and Q3.
- **Koushik** — Section 7 verifies that the training and test rows are disjoint and reports 23 KS tests and three chi-square tests. Section 8 applies the 20-record rule and the overall crop mean N threshold of 50.
- **Ubaid** — regression and classification reuse the Workshop C split. Rebuild the five Box-Cox inputs from raw data, estimate the parameters on training rows, and apply them to the test rows. Fit separate classifier preprocessors on the training data. Verify the soil-test figure and the Q1–Q3 conclusions against the notebook outputs.

Every owner also reads and understands their code, rewrites their discussion cells in their own words, and can explain their charts if asked.

## Key numbers to verify

The integrated notebook uses the archived Workshop C transformations for the descriptive comparison in Section 7. Sections 9–10 use Box-Cox parameters fitted on the training rows. Workshop C selected those features after exploring the full dataset.

| Section | Check | Verified result |
|---|---|---|
| 5 | Legume N gap (Welch's t) | 35.8 N, t = 31.4 |
| 6 | Strongest correlation of N with a PCA component | r = -0.21 |
| 7 | Fixed-seed split | 1,760 training records, 440 test records, zero overlap |
| 8 | K-Means groups and explained climate variation | 6 groups, 87.4%, ANOVA F = 73.4 |
| 9 | Legume coefficient alone and after climate adjustment | -36.3 N and -16.3 N |
| 9 | Backward-selected regression | 21 of 24 predictors, test RMSE 16.0064, training adjusted R² 81.7%, mean-only test RMSE 37.0583 |
| 10 | Logistic regression | 72.27% test accuracy, adjusted legume odds ratio 0.00946 |
| 10 | Gaussian Naive Bayes | 83.41% test accuracy, 84.28% balanced accuracy, 90.48% sensitivity |
| 11 | Crop-name training adjusted R² for N and between-crop share of pH variance | 89.38% and 36.78% |
| 12 | Hypothesis | Partly supported. The adjusted legume coefficient is negative, and 3 of 6 groups have a qualifying pairing. |

## Steps

- [ ] **1. Agree the split.** Sign off on this plan and the 12 statement titles. [All]
- [ ] **2. Publish the starting notebook.** Push `Final_Project_Crop_Analyzer.ipynb` and `crop_study_file.csv` to `final-project`. [Ubaid]
- [ ] **3. Branch.** Each member branches from `final-project` using the branch names above. [All]
- [ ] **4. Work on your block in parallel.** Edit only your own class cells and section cells. Run All before each commit. [Each owner]
- [ ] **5. Commit without outputs.** Clear all outputs before committing, so notebook diffs stay small and merge cleanly. [Each owner]
- [ ] **6. Open pull requests** into `final-project`, one per member. [Each owner]
- [ ] **7. Merge one at a time** and rerun after each merge. [Ubaid]
- [ ] **8. Final run on the merged branch.** Use a fresh clone and the project environment. Run all cells in a fresh kernel for each setting of `PRESENTATION_MODE`. Verify 12 numbered sections, 57 cells, 22 code cells, seven analysis classes, no execution errors, the tables and metrics above, and disjoint training and test rows. [Ubaid]
- [ ] **9. Export the merged presentation copy.** Check that sections 3, 4, 5, 6, 8, 9, 10 and 11 each show their figure in the HTML. Keep the executed notebook and HTML outside the repository. [Ubaid]
- [ ] **10. Rehearse** the 15 minutes from the notebook; each member explains the data in under a minute. [All]
- [ ] **11. Submit** the notebook and the repository link. [Ubaid]

## Rules that keep merges clean

- Change a shared cell (imports, configuration, data loading) only through Ubaid; ask in the team chat first.
- Keep the statement titles unless the team agrees a change, because the slides and appendix use them.
- If a class needs a new method, add it to your own class cell, not someone else's.

## Presenting

- Start Jupyter from the project `.venv`, open the notebook with both CSV files beside it, and select the `Python (project .venv)` kernel. Restart the kernel and run all cells with `PRESENTATION_MODE = False` to check the supporting tables. Set it to `True`, restart the kernel and run all cells again for the presentation. Keep `actual_vs_predicted` off for the eight-figure export.
- Present from the executed notebook or export that saved copy to HTML using the project environment. Replace the input and output paths with your actual paths. The export hides code and omits setup and owner cells. Keep `PRESENTATION_MODE = True` in the tracked notebook and clear its outputs and execution counts before committing.

```powershell
python -m nbconvert --to html --no-input --TagRemovePreprocessor.remove_cell_tags=presentation-skip --output-dir "C:/path/outside/repo" "C:/path/outside/repo/Final_Project_Crop_Analyzer_Executed.ipynb"
```
