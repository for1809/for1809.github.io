---
layout: page
title: "rebook: footnote-based debt recomputation from 10-K filings"
description: Accounting competition finals, Oct to Nov 2026, team lead
img: assets/img/rebook/scenario.png
importance: 1
category: Competition
permalink: /projects/rebook/
---

[한국어]({{ '/ko/projects/rebook/' | relative_url }}), [Dashboard](https://rebook-fwhz.onrender.com) (in Korean; hosted on a free server, so the first load may take about 30 seconds)

A five-person team project submitted to the finals of the 6th University Accounting Competition (AI accounting analysis track), where I served as team lead. The team was selected as one of the top 5 teams for the final presentation.

We used a language model to extract joint venture guarantees, unrecognized litigation and server useful lives from the 10-K footnotes of US data center companies, and analyzed how financial ratios change once these items are reflected in debt and earnings. The results are published as a web dashboard.

| Metric        | Description                                                                        |
| ------------- | ------------------------------------------------------------------------------ |
| 0.938         | Precision of the values the dashboard uses (12 held-out companies, target 0.85) |
| 99.8%         | Share of extracted amounts that appear in the source filing           |
| 33.8% → 26.6% | META's ROIC after reflecting footnote items                                |
| 39            | Data center companies recomputed (FY2025)                                      |

### Background

As investment in AI data centers accelerates, the obligations companies take on are growing, and much of this appears only in the footnotes rather than on the face of the financial statements. META, for example, discloses a maximum loss exposure of USD 45.95B related to its Hyperion data center joint venture, while the equity stake recognized on its balance sheet is USD 1.83B. The Federal Reserve's November 2026 Financial Stability Report likewise noted that such off-balance-sheet obligations reach the trillions of dollars.

Because this information is spread across narrative text rather than tables, it is difficult to compare companies on a consistent basis. We therefore chose to extract footnote information in structured form with a language model.

### Role

I defined the accounting criteria together with teammates majoring in accounting, and was responsible for the extraction model, the evaluation design and the dashboard.

The initial approach generated an answer per question, but it repeatedly selected the wrong case within the same filing. I therefore moved to a structure that transfers every item of a filing into an item table with 11 sections. I fine-tuned Gemma 4 31B with LoRA (one epoch on an H200, USD 26.56) and combined it with a verifier that confirms each extracted value appears on the source line it cites.

Before evaluation, I fixed the acceptance criterion (precision 0.85) and the rule for selecting the final configuration in writing, and locked the test answer files with a hash before any prediction. I defined the recomputation method based on accounting standards and credit rating practice, and deployed a dashboard on Render that recalculates the ratios as assumptions change.

Implementation used a coding agent (Claude Code). Design decisions, evaluation criteria and the judgment of results were my own, and the work performed by AI is disclosed separately in the AI usage statement submitted to the competition.

### Method

1. Collect the footnote blocks of a 10-K, supplement them with passages retrieved from elsewhere in the filing (BM25, bge-small), and split the text into segments of about 4,000 tokens.
2. The model writes one row per item and cites its evidence by line number rather than copying text.
3. Code verifies that the amount and unit appear on the cited line; unverified values are discarded.
4. A separately trained second model is used as a cross-check; only values produced by both are kept, and rows produced by only one are re-verified with Gemma 4 12B.
5. The remaining values are used to recompute the debt ratio, ROIC, net debt to EBITDA and net income, reflecting the non-deductibility of fines and penalties.

### Results

| Configuration                    | Row F1 | Amount precision | Dashboard precision | Dashboard recall |
| -------------------------------- | -----: | ---------------: | ------------------: | ---------------: |
| Initial fine-tuned model         |  0.682 |            0.725 |               0.835 |            0.606 |
| Final (cross-check + 12B check)  |  0.680 |            0.766 |           **0.938** |            0.528 |

The 12 test companies were never used in training. Dashboard precision exceeded the 0.85 criterion, while amount precision reached 0.766 and fell short. The final configuration was selected on the validation set only; the test set was evaluated once per configuration, five times in total, as stated in the report.

14 of the 39 companies had footnote items to reflect. The largest changes were at META, with substantial off-balance-sheet guarantees (debt ratio 68% → 92%), and the miner CleanSpark, whose unrecognized claims are large relative to earnings (net income down 40.1%); changes at the other companies were small.

For hyperscalers, the reflected items were mostly latent obligations such as leases not yet commenced and guarantees, whereas other operators also carried litigation already in progress. All USD 61.98B of latent obligations related to data center facilities, while only 4.4% of the USD 6.59B of litigation did.

### Dashboard

{% include figure.liquid loading="lazy" path="assets/img/rebook/scenario.png" title="Scenario panel" class="img-fluid rounded z-depth-1" %}

<div class="caption">Accounting-assumption sensitivity. Changing the useful life, the share of JV exposure reflected, or the lawsuits included recomputes the ratios on the right.</div>

{% include figure.liquid loading="lazy" path="assets/img/rebook/debt-sankey.png" title="META debt including footnote items" class="img-fluid rounded z-depth-1" %}

<div class="caption">META's debt including footnote items: USD 47.3B of off-balance-sheet debt added to USD 148.8B of reported liabilities.</div>

{% include figure.liquid loading="lazy" path="assets/img/rebook/stock-events.png" title="Stock price and lawsuit milestones" class="img-fluid rounded z-depth-1" %}

<div class="caption">Stock price and litigation milestones, used to check whether the market reacted to events disclosed only in the footnotes.</div>

### Limitations and next steps

Recall did not improve beyond about 0.6. Most missed items were rows the model never produced, and misses were more frequent in segments with few target items. The dashboard therefore uses values verified against the source text, with the in-house model serving as a cross-check.

The amount precision errors were not fabricated numbers but judgment errors, such as assigning items to the wrong section or writing the same item twice.

The first training run had a critical defect: the model output NONE for all 78 validation segments. The cause was per-example loss averaging, which weighted the first token of empty segments about 60 times more heavily. I switched to a token-level loss, retrained, and thereafter monitored first-decision accuracy during training.

The training data was concentrated in technology companies, and performance was lower on energy filings (mean per-filing score 0.83 vs 0.62). Future work will broaden the industry coverage of the training data.

### Tools

Python, Gemma 4 31B and 12B, LoRA, Modal (H200, A100), BM25 and bge-small, SEC EDGAR and inline XBRL, JavaScript, Render, Claude API (Haiku 5.5), Claude Code
