# Sleep Health and Lifestyle Analysis

Statistical analysis of a 374-person sleep-and-lifestyle dataset. The
deliverable is a presentation that identifies variable types, computes
measures of center and spread for two key variables, and plots the
heart-rate distribution with outlier identification.

## Files

* `sleep_health_and_lifestyle_dataset.csv` — the source dataset
  (374 rows × 13 columns).
* `sleep_health_analysis.pptx` — the deliverable presentation
  (7 slides: title, agenda, data description, physical activity center+spread,
  daily steps center+spread, heart-rate distribution + outliers).
* `sleep_health_analysis.pdf` — PDF export of the same deck.

## Variables in the dataset

| Type | Columns |
| ---- | ------- |
| Numeric continuous | Age, Sleep Duration, Physical Activity Level, Heart Rate, Daily Steps |
| Numeric ordinal | Quality of Sleep (1–10), Stress Level (1–10) |
| Categorical (binary) | Gender |
| Categorical (multi-level) | Occupation, BMI Category, Sleep Disorder |
| Mixed (text-encoded) | Blood Pressure (e.g. `126/83`) |
| Identifier | Person ID |

## Headline numbers

| Variable | Mean | Median | Mode | Std | IQR |
| -------- | ---- | ------ | ---- | --- | --- |
| Physical activity (min/day) | 59.17 | 60 | 60 | 20.83 | 30 |
| Daily steps | 6,817 | 7,000 | 8,000 | 1,618 | 2,400 |
| Heart rate (bpm) | 70.17 | 70 | — | 4.14 | 4 |

**Heart-rate outliers** (1.5×IQR rule): 15 individuals above the upper
fence of 78 bpm (range 80–86 bpm). Distribution core is symmetric, with a
long right tail when outliers are included.
