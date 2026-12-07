---
layout: page
title: "rebook: recomputing debt from 10-K footnotes"
description: Accounting competition finals, Oct to Nov 2026, team lead
img: assets/img/rebook/scenario.png
importance: 1
category: Competition
permalink: /en/projects/rebook/
---

[한국어]({{ '/projects/rebook/' | relative_url }}) | [Open the dashboard](https://rebook-fwhz.onrender.com) (in Korean; the free server can take about 30 seconds to wake up)

A five-person team project for the finals of a national university accounting competition (AI accounting analysis track). I led the team. Final results come out on December 9.

We used a language model to pull joint venture guarantees, lawsuits not yet expensed and server useful lives out of the 10-K footnotes of US data center companies, then worked out how much their ratios change once those are counted. The results are in a dashboard that is live on the web.

| Number        | Meaning                                                                        |
| ------------- | ------------------------------------------------------------------------------ |
| 0.938         | Precision of the values the dashboard uses (12 held-out companies, target 0.85) |
| 99.8%         | Share of amounts the model pulled that actually appear in the filing           |
| 33.8% → 26.6% | META's ROIC once its footnote items are counted                                |
| 39            | Data center companies recomputed (FY2025)                                      |

### Why

As money pours into AI data centers, the obligations these companies take on keep growing, and a lot of them only show up in the footnotes. META, for example, says in a footnote that it could lose up to USD 45.95B through its Hyperion data center joint venture, while the stake on its balance sheet is USD 1.83B. The Federal Reserve's November 2026 Financial Stability Report also put off-balance-sheet obligations of this kind in the trillions of dollars.

The trouble is that this information sits in sentences, not tables, so it is hard to compare companies on the same basis. We decided to hand the footnote reading to a model.

### What I did

Accounting judgments were settled together with the teammates who study accounting; I mostly handled the extraction model, the evaluation and the dashboard.

We started by generating an answer for each question, but the model kept picking the wrong case from the same filing. So I switched to copying a whole filing into one table with 11 sections. I fine-tuned Gemma 4 31B with LoRA (one epoch on an H200, USD 26.56) and added a checker that confirms every value the model outputs is actually on the source line it cites.

For evaluation, I wrote down the pass mark (precision 0.85) and the rule for picking the final setup before looking at any results, and locked the test answer files with a hash before running the model. I then set the recomputation rules with reference to accounting standards and credit rating practice, and built a dashboard that recalculates as you change assumptions, deployed on Render.

I built it together with Claude Code. I decided what to build, how to judge it and whether results were right; what the AI did is listed in the AI usage statement we submitted to the competition.

### How it works

1. Collect the footnote sections of a 10-K, add passages from elsewhere in the filing found by search (BM25, bge-small), and cut it into chunks of about 4,000 tokens.
2. The model writes one line per item and points to its evidence by line number instead of copying text.
3. Code checks that the amount and unit really appear on the cited line, and drops the value if not.
4. A second model trained separately is compared against the first; only values both produced are kept, and rows only one produced go to a smaller model (Gemma 4 12B) for a second opinion.
5. The remaining values feed a recomputation of debt ratio, ROIC, net debt to EBITDA and net income, including the fact that fines are not tax-deductible.

### Results

| Setup                            | Row F1 | Amount precision | Dashboard precision | Dashboard recall |
| -------------------------------- | -----: | ---------------: | ------------------: | ---------------: |
| First fine-tuned model           |  0.682 |            0.725 |               0.835 |            0.606 |
| Final (cross-check + 12B check)  |  0.680 |            0.766 |           **0.938** |            0.528 |

The 12 test companies were never used in training. Dashboard precision cleared the 0.85 target, but overall amount precision stopped at 0.766. The final setup was chosen on the validation set only, and the test set was run once per setup, five times in all; the report says so.

14 of the 39 companies had footnote items to add. The big changes came from companies like META, with large off-balance-sheet guarantees (debt ratio from 68% to 92%), and the miner CleanSpark, whose pending claims are large next to its earnings (net income down 40.1%). Most of the rest barely moved.

For the hyperscalers, almost everything was commitments that have not started yet, such as leases and guarantees; the other operators also had lawsuits already under way. All USD 61.98B of commitments were tied to data center facilities, but only 4.4% of the USD 6.59B in lawsuits had anything to do with data centers.

### Dashboard

{% include figure.liquid loading="lazy" path="assets/img/rebook/scenario.png" title="Scenario panel" class="img-fluid rounded z-depth-1" %}

<div class="caption">Changing the useful life, how much JV exposure to count, or which lawsuits to include recomputes the table on the right.</div>

{% include figure.liquid loading="lazy" path="assets/img/rebook/debt-sankey.png" title="META debt including footnote items" class="img-fluid rounded z-depth-1" %}

<div class="caption">META's debt. USD 47.3B of off-balance-sheet debt on top of USD 148.8B of reported liabilities.</div>

{% include figure.liquid loading="lazy" path="assets/img/rebook/stock-events.png" title="Stock price and lawsuit milestones" class="img-fluid rounded z-depth-1" %}

<div class="caption">Lawsuit milestones on the price chart, to see whether the market reacted to events that only appear in the footnotes.</div>

### What I would do differently

Recall got stuck around 0.6. Most missed items were ones the model never wrote at all, and it missed more when a chunk held only a few items. So the dashboard uses values checked against the filing text, and our model serves as a cross-check on them.

Amount precision also fell short of the target, but the errors were not invented numbers; they were items put in the wrong section or written twice.

The part I remember most is the first training run. The model wrote NONE for all 78 validation chunks. It turned out that averaging the loss per example made empty chunks count about 60 times more than they should. I switched to a token-level loss, retrained, and kept an eye on that first decision during every run after that.

The training data leaned toward tech companies, and it showed on energy filings (average score per filing 0.83 vs 0.62). Next time I would widen the industries in training first.

### Tools

Python, Gemma 4 31B and 12B, LoRA, Modal (H200, A100), BM25 and bge-small, SEC EDGAR and inline XBRL, JavaScript, Render, Claude API (Haiku 5.5), Claude Code
