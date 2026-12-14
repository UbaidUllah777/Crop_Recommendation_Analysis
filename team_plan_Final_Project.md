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

Each member owns a consecutive block of sections and the class cells behind it, so we can work in parallel without editing the same cell.

| Member | ID | Branch | Sections | Class cells (Section 2) | Speaking time |
|---|---|---|---|---|---|
| Rangeetha | 9081357 | `final-project/rangeetha` | 1, 3–6: use case, data sources, data in one minute, tests, PCA | `CropAnalyzer`, `HypothesisTester`, `FieldPCA` | 0:00–6:00 |
| Koushik Balne | 9087547 | `final-project/koushik` | 7–8: final dataset and split, clustering | `StudyData`, `ClimateClusterer` | 6:00–9:00 |
| Ubaid Ullah | 9110715 | `final-project/ubaid` | 9–12: regression, classification, soil tests, conclusion | `NitrogenModels`, `SoilTestAdvisor` | 9:00–15:00 |

**Ubaid stays the repo owner and integrator.** He owns Section 2 (setup) and the shared imports, configuration and data-loading cells, merges the three branches and runs the final checks.

## What each owner checks

- **Rangeetha** — the use case stays near 500 words (currently 510); the dataset reasons in Section 3; the one-minute script in Section 4; every test in Section 5 shows what it decides; the PCA discussion links to Q1 and Q3.
- **Koushik** — every split check passes in Section 7; the pairing table in Section 8 matches the cluster table in our Workshop B notebook.
- **Ubaid** — regression numbers match Workshop C; classification numbers match the Classification notebook; the soil-test charts; the conclusion table matches the outputs above it; plus the shared setup cells.

Every owner also reads and understands their code, rewrites their discussion cells in their own words, and can explain their charts if asked.

## Key numbers to verify

| Section | Number | Expected |
|---|---|---|
| 5 | Legume N gap (Welch's t) | 35.8 N, t = 31.4 |
| 6 | Strongest correlation of N with a PCA component | r = -0.21 |
| 8 | K-Means variance explained; ANOVA across groups | 87.4%; F = 73.4 |
| 9 | Legume effect alone / after climate needs | -36.3 / -16.3 N |
| 9 | Final model test RMSE (guess the mean) | 16.0 (37.1) |
| 10 | Naive Bayes accuracy / sensitivity | 83.2% / 89.9% |
| 11 | Crop explains N; share of pH set by crop | 89.4%; 37% |

## Steps

- [ ] **1. Agree the split.** Sign off on this plan and the 12 statement titles. [All]
- [ ] **2. Publish the starting notebook.** Push `Final_Project_Crop_Analyzer.ipynb` and `crop_study_file.csv` to `final-project`. [Ubaid]
- [ ] **3. Branch.** Each member branches from `final-project` using the branch names above. [All]
- [ ] **4. Work on your block in parallel.** Edit only your own class cells and section cells. Run All before each commit. [Each owner]
- [ ] **5. Commit without outputs.** Clear all outputs before committing, so notebook diffs stay small and merge cleanly. [Each owner]
- [ ] **6. Open pull requests** into `final-project`, one per member. [Each owner]
- [ ] **7. Merge one at a time** and rerun after each merge. [Ubaid]
- [ ] **8. Final run.** Fresh clone, restart the kernel, Run All with `PRESENTATION_MODE` both `True` and `False`. [Ubaid]
- [ ] **9. Export** the presentation copy with the command in the notebook's "How to present" cell. [Ubaid]
- [ ] **10. Rehearse** the 15 minutes from the notebook; each member explains the data in under a minute. [All]
- [ ] **11. Submit** the notebook and the repository link. [Ubaid]

## Rules that keep merges clean

- Change a shared cell (imports, configuration, data loading) only through Ubaid; ask in the team chat first.
- Keep the statement titles unless the team agrees a change, because the slides and appendix use them.
- If a class needs a new method, add it to your own class cell, not someone else's.

## Presenting

- Code cells are collapsed; `PRESENTATION_MODE = True` hides supporting tables and `SHOW_OPTIONAL` turns optional charts on or off.
- Present from the notebook, or from the HTML export, which removes code, setup cells and owner labels:

```
jupyter nbconvert --to html --no-input --TagRemovePreprocessor.remove_cell_tags='["presentation-skip"]' Final_Project_Crop_Analyzer.ipynb
```
