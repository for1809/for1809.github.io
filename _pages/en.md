---
layout: page
title: English
permalink: /en/
description: Sangmin Lee, Applied Statistics at Yonsei University
nav: true
nav_order: 3
display_categories: [Competition, Coursework]
---

I study applied statistics at Yonsei University. Most of my projects start with numbers scattered across messy sources, like company filings or city open data, and end with recomputing something from them. Most recently I fine-tuned a language model to read the footnotes of US 10-K filings.

What I usually work with: Python, R and JavaScript; LLM fine-tuning (LoRA) and evaluation, regression and exploratory analysis; public data such as SEC EDGAR filings and Seoul Open Data; putting results on the web with GitHub Pages, Render and Shiny; and building alongside coding agents such as Claude Code.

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
