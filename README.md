# Overwatch 2 Rank Prediction

[![lang](https://img.shields.io/badge/lang-hu-green.svg)](https://github.com/0324bence/overwatch2_rank_prediction/blob/master/README.hu.md)

[![nbviewer](https://img.shields.io/badge/Render_on-nbviewer-orange?logo=jupyter&logoColor=white)](https://nbviewer.org/github/0324bence/overwatch2_rank_prediction/blob/master/NEPTUN_mestint_project.ipynb) [![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/) [![Status](https://img.shields.io/badge/Status-Done-green.svg)]()

## Overview

Can a hero's average combat statistics reveal which competitive rank players are competing in?

This project was created as part of a **university Artificial Intelligence (Machine Learning) course** and tackles a **7-class classification problem** predicting Overwatch 2 **`Skill Tier`** (`Bronze` through `Grandmaster`) from per-hero combat metrics and roles across 4 Competitive seasons (`1,440` raw rows, `1,008` cleaned Competitive records). Using a chronological train/test split (`Season 1–3` for training, `Season 4` for testing) and a tuned **`DecisionTreeClassifier`** enhanced with hero-relative deviation features, the model reaches **48.65% Accuracy** (**0.4807 Macro F1**) and **84.17% Within-1-Tier accuracy**—more than 3.4× the accuracy of the most-frequent baseline (`14.29%`).

## Key Questions Explored

- **Rank Trends Across Roles:** How do metrics such as `Win Rate, %`, `Pick Rate, %`, `Deaths / 10min`, and `Objective Time / 10min` shift from `Bronze` to `Grandmaster` across `Tank`, `Damage`, and `Support` heroes?
- **Hero-Relative Feature Engineering:** Why do raw statistics struggle to separate ranks (`29.73%` Accuracy), and how much does measuring each record's deviation from its hero's training-set mean improve performance (`48.65%` Accuracy)?
- **Cross-Season Generalization & Error Patterns:** How well do rules learned on `Season 1–3` transfer to `Season 4`, and how do adjacent rank overlaps (`Master` vs. `Grandmaster`), balance patches, or newly added heroes (`Lifeweaver`) affect predictions?

## Viewing the Notebook

If GitHub has trouble rendering the charts or larger outputs, view the full notebook directly via **[nbviewer](https://nbviewer.org/github/0324bence/overwatch2_rank_prediction/blob/master/NEPTUN_mestint_project.ipynb)**.

## Dataset

The analysis is based on the Kaggle [Overwatch 2 Statistics](https://www.kaggle.com/datasets/mykhailokachan/overwatch-2-statistics) dataset (Competitive `Season 1–4` and `Quick Play` hero stats scraped from Overbuff). You can download the CSV files into the `data/` folder by running `python download_data.py`.
