# Predicting High-Risk Intersections in Berkeley

Final project for IEOR 142A at UC Berkeley, Fall 2026.

As Berkeley students we regularly walk through busy intersections, so we wanted to see if past collisions can predict which ones will be high risk the next year. We counted an intersection as high risk if it had 3 or more collisions in its next recorded year.

- [Report (PDF)](142_report.pdf): the write-up is the first 6 pages, the rest is the notebook printed out
- [Notebook](INDENG142_finalproject.ipynb): data cleaning, models, and charts

## Data

Reported collisions from 2011 to 2025, from the Berkeley Police Department's Transparency Hub. We kept only collisions at intersections and grouped them by intersection and year. We trained on 2011-2020, tuned on 2021-2022, and tested on 2023-2024.

## Results

| Model | Recall | Precision | Accuracy | F1 | ROC AUC |
|---|---|---|---|---|---|
| Logistic Regression | 69.4% | 42.3% | 63.2% | 0.525 | 0.719 |
| CART | 57.5% | 47.2% | 68.7% | 0.519 | 0.707 |
| Random Forest | 64.9% | 40.8% | 62.1% | 0.501 | 0.706 |

Logistic regression did best overall, but the three were close. Always guessing low risk would get 70.7% accuracy and catch nothing, so we focused on recall and F1.

These are the 10 intersections the random forest ranked highest for 2025:

![Top 10 predicted high-risk intersections for 2025](top10_2025.png)

The data only has years where an intersection had at least one reported collision, so the "next year" is sometimes more than a year later. We would fix that first if we kept going.

## Team

Hirotaka Aihara (random forest), Bryan Yu, Trinity Nguyen, Alexa Munoz Chavez, Jaiya Kaur Marie Labana
