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

**Ubaid owns the repository and integration.** He maintains the shared imports, configuration and data loading, and runs final checks. All three members completed their contributions. Rangeetha's Sections 1 and 3–6, Koushik's Sections 7–8, and Ubaid's shared setup and Sections 9–12 were integrated through PRs #20, #21 and #22, respectively. Rangeetha's final storyline revision merged in PR #24 at `35f1c1e`.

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
| 10 | Gaussian Naive Bayes | 83.41% test accuracy, 84.28% balanced accuracy, 90.48% sensitivity, 78.09% specificity |
| 11 | Crop-name training adjusted R² for N and between-crop share of pH variance | 89.38% and 36.78% |
| 12 | Hypothesis | Partly supported. The adjusted legume coefficient is negative, and 3 of 6 groups have a qualifying pairing. |

## Final notebook and submission

The final notebook has 44 cells, including 22 code cells, across 12 numbered sections with seven analysis classes. The presentation instructions cell, the `hide-input` and `presentation-skip` tags, empty tag lists, and `source_hidden` settings were removed. Code is accessible directly in Jupyter.

- [x] Integrate all three contributions and Rangeetha's storyline revision. [All]
- [x] Verify both modes in fresh kernels. Both runs produced execution counts 1–22, zero execution errors, the expected tables and metrics, and disjoint training and test rows. The saved presentation-mode notebook includes all eight figures in Sections 3, 4, 5, 6, 8, 9, 10 and 11. [Ubaid]
- [ ] Review the saved presentation-mode notebook before publishing. [Ubaid]
- [ ] Rehearse the 15-minute presentation directly in Jupyter. Each member explains their data in under a minute. [All]
- [ ] Submit the executed Jupyter notebook and the repository link. [Ubaid]

## Rules that keep merges clean

- Change a shared cell (imports, configuration, data loading) only through Ubaid; ask in the team chat first.
- Keep the statement titles unless the team agrees a change, because the slides and appendix use them.
- If a class needs a new method, add it to your own class cell, not someone else's.

## Presenting

- Start Jupyter from the project `.venv` with both CSV files beside the notebook. Restart the project kernel and run all cells with `PRESENTATION_MODE = False` to review the supporting tables. Set it to `True`, restart the kernel, and run all cells again. `SHOW_OPTIONAL` still controls optional output. Keep `actual_vs_predicted` off for the eight-figure presentation.
- Present and submit `Final_Project_Crop_Analyzer.ipynb` directly in Jupyter. Save the final notebook with `PRESENTATION_MODE = True`, fresh outputs, and execution counts intact. The clear-output policy applied to development commits. Keep the outputs in the final presentation and submission notebook.
