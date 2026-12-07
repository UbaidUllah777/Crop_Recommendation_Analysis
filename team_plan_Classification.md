# Team Plan — Group Presentation 2 (Classification)

- **Course** — PROG8431, Data Analysis, Mathematics, Modeling and Algorithms
- **Project** — Crop Recommendation Analysis, Group 6
- **Collaborative notebook** — [Crop_Recommendation_Workshop_Classification.ipynb](Crop_Recommendation_Workshop_Classification.ipynb)
- **Repository** — [UbaidUllah777/Crop_Recommendation_Analysis](https://github.com/UbaidUllah777/Crop_Recommendation_Analysis)
- **Integration branch** — `Workshop-Classification`. Merge member branches through reviewed pull requests.

## Research question

How accurately can we classify a record as **High N (N ≥ 50)** or **Low N (N < 50)** using measured soil and climate variables and the crop’s legume status? Which of logistic regression and Naive Bayes performs better on the held-out records?

Use the same augmented study dataset and 80/20 row split as Workshop C (seed `6174`). The study file has 2,200 rows and 47 columns. The seven predictors exclude `N` because it defines the target. Section 5 reports nine checks of train/test comparability.

## Team responsibilities and presentation

| Member | ID | Branch | Notebook responsibility | Speaking time |
|---|---|---|---|---|
| Rangeetha | 9081357 | `classification/Rangeetha` | Title, problem and Sections 1–6. Cover setup, augmented data, binary target, predictors, train/test split and one-hot encoding. Sections merged in PR #16 and verified in a fresh kernel. | 0:00–2:15 |
| Ubaid Ullah | 9110715 | `classification/ubaid` | Sections 7–9. Section 7 logistic regression is implemented and verified. Sections 8–9 are pending. Build Naive Bayes, compare each model’s train and test confusion matrices using accuracy, balanced accuracy and sensitivity (recall for High N), and explain the choice of classifier. | 2:15–4:15 |
| Koushik Balne | 9087547 | `classification/koushik` | Sections 10–11. Discuss circumstances where another classifier would be preferred, summarize findings and limitations, and coordinate the final integrated run and submission. Pending. | 4:15–7:00 |

Present from the same notebook submitted for grading. Plan for seven minutes, which the presentation instructions mark as mandatory. The grading instructions also refer to a five-minute slot. Everyone should be ready to present, connect to the classroom projector and answer questions about the code and results.

## Submission and individual requirements

- By December 10 at 10 p.m., submit the `.ipynb` file directly to the assignment folder and include the GitHub repository link. HTML is optional.
- Each team member completes and uploads an individual feedback form to **Problem Analysis Workshop C — Feedback**.
- Use GitHub for the collaboration record. Attend on time, participate, and submit the in-class feedback on other teams’ presentations.
