---
layout: default
title: Yufeng Zhang — Data Science Portfolio
---

<style>
  .page-header {
    color: #f3faf8;
    background: #173c39;
    border-bottom: 4px solid #67a89a;
  }

  .page-header .project-tagline { color: #e2f1ee; opacity: 1; }
  .page-header .btn { color: #fff; border-color: #a9cec7; }

  .main-content { color: #263b3a; }
  .main-content h1, .main-content h2,
  .main-content h3, .main-content h4 { color: #173c39; }
  .main-content h1, .main-content h2 { font-family: Georgia, serif; }
  .main-content p { max-width: 70ch; }
  .main-content a { color: #155d60; text-decoration: underline; }

  .main-content a:focus-visible {
    outline: 3px solid #176f72;
    outline-offset: 4px;
  }

  .page-header a:focus-visible {
    outline: 3px solid #f3faf8;
    outline-offset: 4px;
  }

  .portfolio-nav {
    display: flex;
    flex-wrap: wrap;
    gap: .5rem 1.25rem;
    margin: 1.25rem 0 2.5rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid #d3e2df;
  }

  .finding {
    margin: 1.5rem 0;
    padding: .9rem 1.15rem;
    background: #eef6f3;
    border-left: 4px solid #34796e;
  }

  .finding p { margin: 0; }

  .project-figure { margin: .75rem 0 2rem; }
  .project-figure img {
    display: block;
    width: 100%;
    height: auto;
    border: 1px solid #d3e2df;
  }

  .project-figure figcaption {
    max-width: 75ch;
    margin-top: .65rem;
    color: #425957;
    font-size: .95rem;
  }
</style>

# Yufeng Zhang

*Data Science student at the University of Macau*

I use Python to clean, explore, and visualize data. I document my methods so readers can check the findings and rerun the analysis.

<nav class="portfolio-nav" aria-label="On this page">
  <a href="#project-showcase">Featured project</a>
  <a href="#limitations">Limitations</a>
  <a href="#technical-skills">Technical skills</a>
</nav>

## Project showcase

### Income, CO₂ and the last three decades

*Completed · 1990–2023*

How closely does income per person track CO₂ emissions per person, and how have those emissions changed across income groups since 1990?

<div class="finding">
  <p><strong>Key finding.</strong> Higher income was associated with higher CO₂ emissions per person across 164 countries in 2022. Over 1990–2023, population-weighted emissions per person fell 23% in the high-income group and rose 132% in the upper-middle-income group.</p>
</div>

[View project code, data notes, and run instructions on GitHub](https://github.com/yufengsam/data-science-project)

#### Income and emissions in 2022

<figure class="project-figure">
  <a href="assets/fig1_income_vs_emissions.png" aria-label="Open the full-size 2022 income and emissions scatterplot">
    <img src="assets/fig1_income_vs_emissions.png" width="1612" height="1055" alt="Scatterplot of GDP and CO₂ emissions per person across 164 countries. The fitted line slopes upward, with visible variation at similar income levels.">
  </a>
  <figcaption>The log-log regression had a slope of 1.04 and an R² of 0.82. A 1% higher GDP per person was associated with about 1% higher CO₂ emissions per person in this sample.</figcaption>
</figure>

#### Emissions by income group, 1990–2023

<figure class="project-figure">
  <a href="https://raw.githubusercontent.com/yufengsam/data-science-project/main/figures/fig2_income_group_trends.png" aria-label="Open the full-size income-group trends chart">
    <img src="https://raw.githubusercontent.com/yufengsam/data-science-project/main/figures/fig2_income_group_trends.png" width="1751" height="979" alt="Line chart showing that high-income emissions per person fell while upper-middle-income emissions per person more than doubled." loading="lazy">
  </a>
  <figcaption>Population-weighted emissions fell from 12.8 to 9.8 tonnes per person in the high-income group and rose from 2.6 to 6.0 in the upper-middle-income group.</figcaption>
</figure>

#### Largest country-level changes, 1990–2023

<figure class="project-figure">
  <a href="https://raw.githubusercontent.com/yufengsam/data-science-project/main/figures/fig3_biggest_movers.png" aria-label="Open the full-size country changes chart">
    <img src="https://raw.githubusercontent.com/yufengsam/data-science-project/main/figures/fig3_biggest_movers.png" width="1608" height="1258" alt="Bar chart ranking the largest increases and decreases in CO₂ emissions per person. Estonia had the largest decrease and Trinidad and Tobago had the largest increase." loading="lazy">
  </a>
  <figcaption>Among countries with at least one million people in 1990, Estonia, Ukraine, and Czechia had the largest decreases. Trinidad and Tobago, Oman, and Mongolia had the largest increases.</figcaption>
</figure>

#### Limitations

- **Territorial emissions:** The measure counts CO₂ produced within national borders. It leaves out emissions generated abroad to make imported goods.
- **Causality:** The 2022 regression measures an association. It cannot establish whether higher income causes higher emissions.

## Technical skills

- **Programming and version control:** Python, basic SQL, Git and GitHub
- **Data preparation and analysis:** pandas, NumPy, data cleaning, missing-data handling, exploratory analysis
- **Statistics:** Regression, hypothesis testing, model evaluation
- **Visualization:** Matplotlib and chart design for non-specialist readers
- **Reproducibility:** Virtual environments, dependency files, and scripted pipelines

## About this site

Built with GitHub Pages. [View the portfolio source on GitHub](https://github.com/yufengsam/data-science-portfolio).

*Last updated December 2026.*
