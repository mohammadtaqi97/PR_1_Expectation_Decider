# Expectation Decider

A Mathematics and Advanced Statistics project that analyzes the probability of students passing a competitive mathematics examination, based on their academic performance and participation.

## Dataset

`Expectation_Decider_Dataset.csv` contains 200 student records with 6 columns and no missing values.

| Column | Description |
|---|---|
| `student_id` | Student identifier |
| `study_hours` | Study hours (2 to 20) |
| `attendance` | Attendance percentage (40 to 100) |
| `group_discussion` | Took part in group discussion (Yes/No) |
| `previous_test_score` | Previous test score (20 to 95) |
| `final_exam_pass` | Final result (Pass/Fail) |

## What the notebook covers

- **Exploratory data analysis:** dataset preview, summary statistics, pass/fail counts, bar chart and pie chart
- **Basic probability:** probability of passing, failing, and studying more than 10 hours
- **Empirical vs theoretical probability**
- **Binomial distribution:** 3 trials with p = 0.655, including mean and variance
- **Venn diagram:** study hours above 10 and attendance above 80%
- **Contingency table:** group discussion against exam result
- **Marginal, joint and conditional probability**
- **Independence and mutual exclusivity**
- **Bayes' theorem:** probability of passing given high attendance

## Key results

| Measure | Value |
|---|---|
| Students passed / failed | 131 / 69 |
| P(Pass) | 0.655 |
| P(Fail) | 0.345 |
| P(Study hours > 10) | 0.525 |
| Theoretical P(Pass), assuming two equally likely outcomes | 0.5 |
| P(Pass \| Group discussion = Yes) | 0.667 |
| Binomial mean / variance | 1.965 / 0.678 |
| P(Pass \| High attendance) | 0.764 |

## Observations

- About two thirds of the students passed.
- Students who joined group discussions passed slightly more often (66.7%) than students overall (65.5%).
- Group discussion and passing are not exactly independent (0.290 observed against 0.285 expected), but the difference is very small.
- The two events are not mutually exclusive, since 58 students both joined discussions and passed.


## Requirements

- Python 3
- Jupyter Notebook
- numpy, pandas, matplotlib, scipy, matplotlib-venn

## Video explanation

[Watch the video on Google Drive]
https://drive.google.com/file/d/11cHIp2CqOtKo9p8JY8f5jzaxvDDKeRPi/view?usp=drivesdk

- **Name:** Mohammad Taqi Panjwani
- **Branch:** Computer Science
- **College:** Government Engineering College, Bhavnagar
