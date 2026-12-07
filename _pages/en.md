---
layout: page
title: English
permalink: /en/
description: Sangmin Lee, Applied Statistics, Yonsei University
nav: true
nav_order: 3
display_categories: [Competition, Coursework]
---

I am an undergraduate in Applied Statistics at Yonsei University, studying data analysis and machine learning on a statistical foundation. I am interested in carrying out the full analysis process myself, from data collection and cleaning through model design and evaluation to communicating results. Projects from coursework and competitions are listed below.

**Interests:** statistical modeling and exploratory data analysis; machine learning and LLM applications; visualization and deployment of analytical results.

**Skills:** Python, R, JavaScript; LLM fine-tuning (LoRA), regression, exploratory data analysis (LOESS, coplots); SEC EDGAR (inline XBRL), Seoul Open Data, weather station data; GitHub Pages, Render, Shiny; development with coding agents (Claude Code).

GitHub: [github.com/for1809](https://github.com/for1809)

<div class="projects">
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <div class="container">
    <div class="row row-cols-1">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% endfor %}
</div>
