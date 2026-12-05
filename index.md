---
layout: default
title: Yufeng Zhang — Data Science Portfolio
---

# Yufeng Zhang

*Data Science student · University of Macau*

I turn messy, real-world data into clear answers: cleaning and auditing the raw
records first, then using exploratory analysis and simple, interpretable models
to say what the data actually supports. This page collects my data science work,
starting with a study of income and carbon emissions across 164 countries.

---

## Technical skills

- **Programming:** Python, SQL basics, Git and GitHub
- **Data analysis:** pandas, NumPy, data cleaning, missing-data handling, exploratory analysis
- **Statistics and modelling:** regression, hypothesis testing, model evaluation
- **Visualization:** Matplotlib, chart design for non-specialist readers
- **Reproducibility:** virtual environments, `requirements.txt`, scripted pipelines

---

## Project showcase

### Income, CO₂ and the last three decades

**Research question:** How closely does a country's income per person track its
CO₂ emissions per person, and how have per-capita emissions moved across income
groups since 1990?

#### Income and emissions in 2022

[![Scatter plot of GDP per capita against CO₂ per capita across 164 countries in 2022](assets/fig1_income_vs_emissions.png)](https://github.com/yufengsam/data-science-project)

Across 164 countries, the log-log regression of CO₂ per capita on GDP per
capita had a slope of 1.04 and an R² of 0.82. In this sample, a 1% higher GDP
per capita was associated with about 1% higher CO₂ per capita.

#### Emissions by income group, 1990–2023

![Line chart showing population-weighted CO₂ per capita by income group](https://raw.githubusercontent.com/yufengsam/data-science-project/main/figures/fig2_income_group_trends.png)

Population-weighted CO₂ per capita fell by 23% in the high-income group and
rose by 132% in the upper-middle-income group between 1990 and 2023.

#### Largest country-level changes, 1990–2023

![Bar chart showing the largest increases and decreases in CO₂ per capita](https://raw.githubusercontent.com/yufengsam/data-science-project/main/figures/fig3_biggest_movers.png)

Among countries with at least one million people in 1990, the largest
decreases were in Estonia, Ukraine, and Czechia. The largest increases were
in Trinidad and Tobago, Oman, and Mongolia.

#### Limitations

Territorial CO₂ counts emissions produced within a country's borders. The
measure leaves out emissions generated abroad to make imported goods. The
2022 regression shows an association between income and emissions. It cannot
establish whether higher income causes higher emissions.

The project repository contains the full write-up, code, and data notes.

- **Repository:** [github.com/yufengsam/data-science-project](https://github.com/yufengsam/data-science-project)
- **Status:** completed

### More projects

This portfolio is growing. The next case study will be added here.

---

## About this site

Built with GitHub Pages. Source for this page:
[data-science-portfolio](https://github.com/yufengsam/data-science-portfolio).

*Last updated: December 2026.*
