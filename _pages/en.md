---
layout: page
title: English
permalink: /en/
description: Sangmin Lee, Applied Statistics, Yonsei University
nav: true
nav_order: 3
display_categories: [Competition, Coursework]
---

### Education

- Yonsei University, B.S. student in Applied Statistics, Mar. 2024 ~ present (expected graduation 2028)
  GPA 3.87 / 4.5

### Research interests

- Medical AI, deep learning, computer vision, statistical machine learning

### Experience

- Research Intern, AI Development Team, NewcureM, Feb. 2025 ~ May 2026
  Developed and evaluated 3D ResNet-10 models for parkinsonism classification using dual-phase FP-CIT PET from 1,962 patients at three institutions. Contributed to methodology, software, data curation, validation, formal analysis, and manuscript review and editing. External macro-F1: 0.917 and 0.924.

### Manuscript

- Early-Phase FP-CIT PET improves deep learning classification of Parkinsonism: a multicenter study. Co-first author, revision in progress.

### Conference presentations

1. Deep Learning-Based Differential Diagnosis of Parkinsonism Using Dual-Phase 18F-FP-CIT PET/CT
   Korean Society of Nuclear Medicine, Ilsan, Korea, Nov. 2025. Poster.
2. Deep Learning-Based Differential Diagnosis Between Idiopathic Parkinson Disease and Atypical Parkinsonism on Dual-Phase 18F-FP-CIT PET/CT
   AD/PD 2026, Copenhagen, Denmark, Mar. 2026. ePoster (online).
3. Deep Learning-Based Differential Diagnosis of Parkinsonism Using Dual-Phase 18F-FP-CIT PET/CT: A Multi-Center External Validation Study
   SNMMI 2026, Los Angeles, United States, May ~ Jun. 2026. Poster.

### Other projects

- Pitch-type prediction using machine learning
  Yonsei Sports Analysis Lab (YSAL), student club, Mar. 2025 ~ May 2025

### Training

- LG Aimers, 9th cohort, completed Phase 1 and Phase 2
  LG AI Research, Jun. 22 ~ Sep. 2, 2026 (11 weeks)

### Selected coursework

- Machine Learning (A+), Mathematical Statistics I (A-), Mathematical Statistics II (A+), Statistical Machine Learning (A0), R and Python Programming (A+), Discrete Structures (A0), Object-Oriented Programming (A+)

### Skills

- Languages: Python, R, JavaScript
- Modeling: PyTorch, computer vision, LLM fine-tuning (LoRA), regression, exploratory data analysis
- Deployment: GitHub Pages, Render, Shiny
- Development tools: Git, coding agents (Claude Code)

GitHub: [github.com/for1809](https://github.com/for1809)

### Projects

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
