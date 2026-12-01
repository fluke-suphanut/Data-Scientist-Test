# Data-Scientist-Test

> Three Google Colab notebooks that answer a three-question data scientist test, for readers who want to see the submitted solutions.

## Overview

Three Google Colab notebooks that answer a three-question data scientist test.

The notebook file names start with `ข้อ`, Thai for "question", so `ข้อ_1` means Question 1.

## Objectives

The repository name and the question-numbered notebook names show that this is a submission for a data scientist test. The repository does not name the company or test.

## Key Features

- Question 1: data wrangling with pandas.
- Question 2: a logistic regression mini task with scikit-learn.
- Question 3: a logic puzzle that builds a duty schedule with `itertools`.

## Architecture

The repository holds three independent notebooks. They share no code and no files.

| Notebook | Question | Input |
| --- | --- | --- |
| `ข้อ_1_Data_Wrangling.ipynb` | 1, Data Wrangling | `Q1 Data.csv` (not in the repository) |
| `ข้อ_2_Machine_Learning_Mini_Task.ipynb` | 2, Machine Learning Mini Task | `Q2 Data.csv` (not in the repository) |
| `ข้อ_3_Logic_&_Problem_Solving.ipynb` | 3, Logic & Problem Solving | none |

## System Workflow

- `ข้อ_1_Data_Wrangling.ipynb` (Question 1) cleans a table with the columns
  `id`, `department`, `work_hours` and `performance_score`. It:
  - converts the columns to the correct types,
  - fills missing `work_hours` values with the mean,
  - removes rows where `performance_score` is outside 0–100,
  - reports the average `work_hours` for each department.
- `ข้อ_2_Machine_Learning_Mini_Task.ipynb` (Question 2) predicts `passed_exam` from
  `age`, `experience_years` and `training_hours`. It:
  - splits the data 80/20 with stratification,
  - trains a scaled logistic regression with balanced class weights,
  - reports accuracy, a confusion matrix and a classification report,
  - ranks the features by coefficient and odds ratio.
- `ข้อ_3_Logic_&_Problem_Solving.ipynb` (Question 3) builds a three-day duty schedule
  for four people (A, B, C, D), with one pair on duty each day. It:
  - lists all 216 possible schedules,
  - finds the schedules where the same pair works all three days,
  - keeps the schedules where nobody works all three days,
  - ranks them by workload spread and pair variety, and picks the best two.

## Tech Stack

- Python 3 in Google Colab
- pandas and NumPy
- scikit-learn and Matplotlib (Question 2)
- `itertools` and `collections.Counter` (Question 3)

## Quick Start

The input files `Q1 Data.csv` and `Q2 Data.csv` are not in the repository.
Question 3 needs no input file.

1. Open a notebook in Google Colab.
2. Run the first cell of Question 1 or 2 and upload the matching CSV file.
3. Run the remaining cells in order.

To run the notebooks locally with Jupyter, skip the `google.colab` upload cell
and put the CSV file next to the notebook:

```bash
pip install pandas numpy scikit-learn matplotlib notebook
jupyter notebook
```

Each notebook also has a `!pip install` cell near the top.

## Configuration

The notebooks use no environment variables. The settings are fixed in the cells. Question 2 uses `test_size=0.20`, `random_state=42` and `stratify=y` for the split, and `LogisticRegression(solver='liblinear', max_iter=1000, class_weight='balanced')` after a `StandardScaler`.

## Usage

Question 3 ends with the two best schedules:

| Schedule | Day 1 | Day 2 | Day 3 |
| --- | --- | --- | --- |
| 1 | A, B | A, C | B, D |
| 2 | A, B | A, C | C, D |

Each schedule uses a different pair every day, and nobody works all three days.

## Project Structure

All files sit in the repository root, except the banner image.

```text
ข้อ_1_Data_Wrangling.ipynb                Question 1: data wrangling
ข้อ_2_Machine_Learning_Mini_Task.ipynb    Question 2: logistic regression
ข้อ_3_Logic_&_Problem_Solving.ipynb       Question 3: duty schedule
docs/banner.png                           Banner image
README.md                                 This file
```

## Testing & Evaluation

This repository has no automated tests. Question 2 evaluates its model on the 20% test split with accuracy, a confusion matrix and a classification report.

## Deployment

There is no deployment setup; the notebooks run in Google Colab or local Jupyter only.

## Monitoring & Observability

The notebooks have no logging or monitoring. They show their results in the cell outputs.

## Security

The notebooks use no secrets or environment variables. Questions 1 and 2 read a CSV file that you upload or place next to the notebook.

## Troubleshooting

- **The first cell fails outside Colab.** The upload cell imports `google.colab`, which works only in Google Colab. Skip it and put the CSV file next to the notebook.
- **`Q1 Data.csv` or `Q2 Data.csv` is not found.** The files are not in the repository. Upload them in Colab, or place them next to the notebook.
- **Question 1 shows a pandas warning.** `fillna(..., inplace=True)` on a column causes it.

## Known Limitations

- The repository does not contain the input data or the test questions.
- The first cell of Questions 1 and 2 works only in Google Colab.
- Question 1 calls `fillna(..., inplace=True)` on a column, which makes pandas show a warning.
- Question 3 works only for four people and three days.
- The repository has no requirements file.

## Contributing

This is a test submission kept as a personal project. Open an issue to report a bug or suggest a change.

## Documentation

- This README and the code comments and notes inside the notebooks.
- Portfolio: https://suphanut.pages.dev

## License & Ownership

This repository has no licence file, so default copyright applies.

Maintained by fluke-suphanut.
