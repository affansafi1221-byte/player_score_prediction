# 🏏 MS Dhoni ODI Score Prediction

A classification project in **Altair AI Studio** that predicts whether MS Dhoni will score **30 or more runs** in an ODI innings, using only information known before he bats.

```mermaid
flowchart LR
A[Raw CSV<br>350 rows] --> B[Preprocessing<br>297 rows] --> C[Decision Tree] --> D[10-fold<br>Cross Validation] --> E[Predictions]
```

## 1. Dataset
[`MSDhoni_ODI_Stats.csv`](MSDhoni_ODI_Stats.csv) has 350 rows and 12 columns, one row per match entry.

| Columns | Meaning |
|---|---|
| Runs, Mins, BF, 4s, 6s, SR, Dismissal | What happened during the innings |
| Pos, Inns | Batting position and match innings (1st or 2nd) |
| Opposition, Ground, Start Date | Match details |

## 2. Data Source
[Kaggle: MS Dhoni ODI Stats](https://www.kaggle.com/datasets/sudarshan24byte/ms-dhoni-odi-stats)

## 3. Data Preprocessing

| Operator | What it does | Why |
|---|---|---|
| Filter Examples | Removes DNB and TDNB rows (350 → 297) | He did not bat, so there is no score |
| Replace | Removes `*` from Runs | `*` means not out and blocks numeric conversion |
| Parse Numbers | Converts Runs to a number | Needed to compare with 30 |
| Replace | Removes `v ` from Opposition | Cleaner category names |
| Generate Attributes | `Result` = Yes if Runs ≥ 30, else No | Creates the target (150 Yes, 147 No) |
| Select Attributes | Keeps Pos, Inns, Opposition, Result | Other columns are dropped; in-innings stats would leak the answer |
| Set Role | Marks Result as label | Tells the model what to predict |

![Main process](screenshots/1_process.png)

## 4. Model Design
- **Algorithm:** Decision Tree, maximal depth 4. It is easy to read and handles categorical inputs.
- **Inputs:** Pos, Inns, Opposition
- **Output:** Result (Yes / No)
- **Validation:** 10-fold Cross Validation. The data is split into 10 parts; each part is tested once while the other 9 train the model. This suits a small dataset.

![Cross validation](screenshots/2_cross_validation.png)

## 5. Implementation Results
Each branch of the tree is a condition on the inputs, and each leaf gives the predicted class.

![Decision tree](screenshots/3_decision_tree.png)

## 6. Classifier Evaluation
**Accuracy: 55.21% ± 7.44%** (164 of 297 correct)

| | Actual No | Actual Yes | Precision |
|---|---|---|---|
| **Predicted No** | 78 | 64 | 54.93% |
| **Predicted Yes** | 69 | 86 | 55.48% |
| **Recall** | 53.06% | 57.33% | |

- **Precision:** of the innings predicted as a class, how many were right.
- **Recall:** of the innings that really belong to a class, how many were found.

![Accuracy](screenshots/4_accuracy.png)

**Why is accuracy low?** It is only a little above the 50.5% majority baseline. The inputs carry limited information, there is no data on pitch, bowlers or match situation, and 297 rows is small.

## 7. Predictions
The trained model was applied to all 297 rows. Each row shows the actual `Result`, `prediction(Result)` and a confidence for each class. These rows were also used for training, so the cross-validation accuracy is the fair measure.

![Predictions](screenshots/5_predictions.png)



---
**Submitted by:** Safeeullah
