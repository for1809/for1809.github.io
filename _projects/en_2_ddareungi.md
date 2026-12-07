---
layout: page
title: Why Seoul's bike stations on hills run empty
description: Exploratory data analysis course project, Fall 2026
img: assets/img/ddareungi/map.png
importance: 2
category: Coursework
permalink: /en/projects/ddareungi/
---

[한국어]({{ '/projects/ddareungi/' | relative_url }}) | [Code and report](https://github.com/for1809/sta3115-ddareungi) | [Slides](https://for1809.github.io/sta3115-ddareungi-deck/) | [Shiny app](https://tbowa7-for1809.shinyapps.io/look-before-you-cut/)

A final team project (Group 1) for STA3115 Exploratory Data Analysis at Yonsei University. 87 of the 100 repository commits are mine.

We joined a full year (2025) of trip records and hourly inventory for 2,713 stations of Ddareungi, Seoul's public bike system, to see which stations have no bikes during the morning commute and what they have in common.

| Number       | Meaning                                                                   |
| ------------ | ------------------------------------------------------------------------- |
| 4.8% → 25.1% | Morning stock-out rate, stations below 20 m vs 40 m and above             |
| 2.16×        | Odds of a frequently empty station per 10 m of elevation (logistic regression) |
| 128          | of the 427 low-use stations that look like merger candidates are often empty |

### Why

Ddareungi ridership fell two years in a row (from 44.91 million trips in 2023 to 37.37 million in 2025), and when downsizing comes up, merging the least-used stations is usually the first idea. But nobody records the rides that never happened because the rack was empty. I wanted to check first whether low use meant low demand or simply no bikes.

### What I did

Mostly the data work. I downloaded about ten public datasets, including trips, hourly inventory, weather observations, resident population and contour maps, and joined them into one table with a row per station (2,736 stations, 58 columns). The trip and inventory data number stations differently, so I linked them through the station list of the real-time rental API, and went file by file because encodings and column names kept changing.

I noticed that elevations interpolated from contour lines clumped at 5 m steps, so I recomputed them with a triangulated network (TIN) and checked that the conclusions held afterwards. The analysis used LOESS surfaces, coplots, residual plots and logistic regression. I also put together the report, the slides and a Shiny app for looking up individual stations.

### Results

{% include figure.liquid loading="lazy" path="assets/img/ddareungi/map.png" title="Morning stock-out rate map" class="img-fluid rounded z-depth-1" %}

<div class="caption">Morning stock-out rate (a LOESS surface over station coordinates). The northern foothills and the southeastern edge are highest. Labels are in Korean.</div>

Stock-outs clustered on high ground, and nothing else we tried made that go away. Distance to a subway station or a university had no relation to stock-outs on its own, and slope could not stand in for elevation. Hilltop stations stayed empty even on rainy mornings, and accounting for whether an area is residential left the elevation effect the same. Estimated month by month, the effect pointed the same way all twelve months (odds ratio 1.78 to 2.21).

Of the 427 low-use stations that would look like merger candidates, 128 were often empty at commute time, and 95 of those sit 40 m or higher. Our takeaway: before cutting a station, check whether it is short of bikes.

{% include figure.liquid loading="lazy" path="assets/img/ddareungi/logit.png" title="Predicted stock-out probability by elevation" class="img-fluid rounded z-depth-1" %}

<div class="caption">Predicted stock-out probability from the logistic model. Whatever the distance to the subway, it climbs fast above 40 m. Labels are in Korean.</div>

### Tools

R (LOESS, coplot, glm), R Markdown, Shiny, Python, Node.js, Seoul Open Data APIs, Copernicus DEM, KMA weather stations
