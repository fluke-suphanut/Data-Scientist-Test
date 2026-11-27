# Data-Scientist-Test

![Banner: three open notebooks under a broom sweeping dots into a row, two bowls of sorted dots and a magnifying glass](docs/banner.png)

Three Google Colab notebooks that answer a three-question data scientist test.

Portfolio: https://suphanut.pages.dev

## What it does

The notebook file names start with `ข้อ`, Thai for "question", so `ข้อ_1` means Question 1.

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

## Why

The repository name and the question-numbered notebook names show that this is
a submission for a data scientist test. The repository does not name the company or test.

## Tech stack

- Python 3 in Google Colab
- pandas and NumPy
- scikit-learn and Matplotlib (Question 2)
- `itertools` and `collections.Counter` (Question 3)

## How to run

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

## Example

Question 3 ends with the two best schedules:

| Schedule | Day 1 | Day 2 | Day 3 |
| --- | --- | --- | --- |
| 1 | A, B | A, C | B, D |
| 2 | A, B | A, C | C, D |

Each schedule uses a different pair every day, and nobody works all three days.

## Limits

- The repository does not contain the input data or the test questions.
- The first cell of Questions 1 and 2 works only in Google Colab.
- Question 1 calls `fillna(..., inplace=True)` on a column, which makes pandas show a warning.
- Question 3 works only for four people and three days.
- The repository has no requirements file.

## Licence

This repository has no licence file, so default copyright applies.
