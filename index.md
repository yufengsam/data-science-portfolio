---
layout: portfolio
title: Yufeng Zhang — Data Science Portfolio
---

<section class="hero shell" id="project-showcase" aria-labelledby="income-co-and-the-last-three-decades">
  <div class="hero-copy">
    <p class="project-meta">Completed research <span aria-hidden="true">/</span> 1990–2023</p>
    <h1 id="income-co-and-the-last-three-decades">Income, CO₂ and the last three decades</h1>
    <p class="lead">How closely does income per person track CO₂ emissions per person? How have those emissions changed across income groups since 1990?</p>
    <a class="button" href="https://github.com/yufengsam/data-science-project">View project repository <svg viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M7 17 17 7M7 7h10v10"/></svg></a>
  </div>

  <figure class="hero-figure" id="income-and-emissions-in-2022">
    <a class="chart-link" href="{{ '/assets/fig1_income_vs_emissions.png' | relative_url }}" aria-label="Open full-size income and emissions scatterplot">
      <img src="{{ '/assets/fig1_income_vs_emissions.png' | relative_url }}" width="1612" height="1055" alt="The fitted line rises across 164 countries in 2022, with visible variation in CO₂ emissions among countries at similar income levels.">
    </a>
    <figcaption><strong>Income and emissions in 2022</strong><span>GDP and territorial CO₂ per person, shown on log scales.</span></figcaption>
  </figure>
</section>

<section class="results" aria-labelledby="findings">
  <div class="shell results-inner">
    <h2 id="findings">Key findings</h2>
    <dl class="metrics">
      <div><dt>2022 regression fit</dt><dd>0.82 <small>R²</small></dd><dd>Log-log model across 164 countries</dd></div>
      <div><dt>High-income countries</dt><dd>−23%</dd><dd>CO₂ per person, 1990–2023</dd></div>
      <div><dt>Upper-middle-income countries</dt><dd>+132%</dd><dd>CO₂ per person, 1990–2023</dd></div>
    </dl>
  </div>
</section>

<section class="shell evidence" aria-labelledby="emissions-over-time">
  <div class="section-intro">
    <h2 id="emissions-over-time">Emissions over time</h2>
    <p>Income groups moved in different directions. The country-level changes show how widely outcomes varied.</p>
  </div>

  <figure class="evidence-row" id="emissions-by-income-group-19902023">
    <figcaption>
      <h3>Trends by income group</h3>
      <p>From 1990 to 2023, population-weighted emissions fell from 12.8 to 9.8 tonnes per person in the high-income group and rose from 2.6 to 6.0 in the upper-middle-income group.</p>
    </figcaption>
    <a class="chart-link" href="{{ '/assets/fig2_income_group_trends.png' | relative_url }}" aria-label="Open full-size income-group trend chart">
      <img src="{{ '/assets/fig2_income_group_trends.png' | relative_url }}" width="1751" height="979" loading="lazy" alt="Line chart showing a decline in high-income emissions per person and an increase in upper-middle-income emissions per person from 1990 to 2023.">
      <span class="chart-action">Open full-size chart <svg viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M7 17 17 7M7 7h10v10"/></svg></span>
    </a>
  </figure>

  <figure class="evidence-row" id="largest-country-level-changes-19902023">
    <figcaption>
      <h3>Largest country-level changes</h3>
      <p>Among countries with at least one million people in 1990, Estonia, Ukraine, and Czechia saw the largest decreases through 2023. Trinidad and Tobago, Oman, and Mongolia saw the largest increases.</p>
    </figcaption>
    <a class="chart-link" href="{{ '/assets/fig3_biggest_movers.png' | relative_url }}" aria-label="Open full-size country changes chart">
      <img src="{{ '/assets/fig3_biggest_movers.png' | relative_url }}" width="1608" height="1258" loading="lazy" alt="Diverging bar chart ranking the largest changes in CO₂ emissions per person, led by Estonia on the decrease side and Trinidad and Tobago on the increase side.">
      <span class="chart-action">Open full-size chart <svg viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M7 17 17 7M7 7h10v10"/></svg></span>
    </a>
  </figure>
</section>

<section class="reading-notes" id="limitations" aria-labelledby="methods-heading">
  <div class="shell notes-inner">
    <div>
      <h2 id="methods-heading">Methods and limitations</h2>
      <p>I combined Our World in Data emissions and GDP with World Bank income groups. The fitted slope was 1.04, so 1% higher GDP per person was associated with about 1% higher CO₂ emissions per person in the 2022 sample.</p>
      <a class="text-link" href="https://github.com/yufengsam/data-science-project#reproduce">See data, code, and reproduction steps <svg viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M7 17 17 7M7 7h10v10"/></svg></a>
    </div>
    <dl class="limitations">
      <div><dt>Territorial emissions</dt><dd>The measure counts CO₂ produced within national borders. It leaves out emissions generated abroad to make imported goods.</dd></div>
      <div><dt>Causality</dt><dd>The 2022 regression measures an association. It cannot establish whether higher income causes higher emissions.</dd></div>
    </dl>
  </div>
</section>

<section class="shell profile" id="technical-skills" aria-labelledby="yufeng-zhang">
  <div>
    <h2 id="yufeng-zhang">About Yufeng</h2>
    <p>I’m a data science student at the University of Macau. I use Python to prepare, explore, and visualize data, and document my methods so readers can reproduce the analysis.</p>
  </div>
  <div>
    <h3>Technical skills</h3>
    <dl class="skills">
      <div><dt>Programming</dt><dd>Python, basic SQL, Git and GitHub</dd></div>
      <div><dt>Data and statistics</dt><dd>pandas, NumPy, exploratory analysis, regression, hypothesis testing, model evaluation</dd></div>
      <div><dt>Visualization and reproducibility</dt><dd>Matplotlib, virtual environments, dependency files, scripted pipelines</dd></div>
    </dl>
  </div>
</section>
