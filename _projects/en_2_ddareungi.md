---
layout: page
title: Morning stock-outs in Seoul's public bike system
description: Exploratory data analysis course project, Fall 2026
img: assets/img/ddareungi/map.png
importance: 2
category: Coursework
permalink: /en/projects/ddareungi/
---

[한국어]({{ '/projects/ddareungi/' | relative_url }}), [Code and report](https://github.com/for1809/sta3115-ddareungi), [Slides](https://for1809.github.io/sta3115-ddareungi-deck/), [Shiny app](https://tbowa7-for1809.shinyapps.io/look-before-you-cut/)

Final team project (Group 1) for STA3115 Exploratory Data Analysis at Yonsei University. I authored 87 of the 100 repository commits.

We combined a full year (2025) of trip records and hourly inventory for 2,713 stations of Ddareungi, Seoul's public bike system, to analyze where morning commute stock-outs occur and which factors are associated with them.

| Metric       | Description                                                                   |
| ------------ | ------------------------------------------------------------------------- |
| 4.8% → 25.1% | Morning stock-out rate, stations below 20 m vs 40 m and above             |
| 2.16×        | Odds of a frequently empty station per 10 m of elevation (logistic regression) |
| 128          | of the 427 low-use stations that look like merger candidates are often empty |

### Background

Ddareungi ridership declined for two consecutive years (from 44.91 million trips in 2023 to 37.37 million in 2025), and downsizing discussions tend to start with merging the least-used stations. However, demand that finds no available bike is never recorded. We therefore examined first whether low usage reflects low demand or insufficient supply.

### Role

I was primarily responsible for data collection and integration. I assembled about ten public datasets, including trip records, hourly inventory, weather observations, resident population and contour maps, into a station-level table (2,736 stations, 58 columns). Because the trip and inventory data use different station ID schemes, I linked them through the station list of the real-time rental API, and handled the varying encodings and column names file by file.

After finding that elevations interpolated from contour lines clustered at 5 m steps, I recomputed them by linear interpolation on a triangulated network (TIN) and confirmed that the conclusions were unchanged. The analysis used LOESS surfaces, coplots, residual plots and logistic regression, and I produced the report, the slides and a Shiny app for station-level exploration.

### Results

{% include figure.liquid loading="lazy" path="assets/img/ddareungi/map.png" title="Morning stock-out rate map" class="img-fluid rounded z-depth-1" %}

<div class="caption">Morning stock-out rate (a LOESS surface over station coordinates). The northern foothills and the southeastern edge are highest. Labels are in Korean.</div>

Stock-outs were concentrated at higher elevations, and the relationship held after controlling for other explanatory variables. Distance to subway stations and universities was not associated with stock-outs on its own, and slope did not substitute for elevation. Stock-outs at hilltop stations persisted on rainy mornings, and adding a residential index left the elevation effect unchanged. Estimated separately for each month, the effect was in the same direction in all twelve months (odds ratio 1.78 to 2.21).

Of the 427 low-usage stations that would be classified as merger candidates, 128 frequently ran out of bikes at commute time, 95 of them at 40 m or higher. The conclusion is that supply shortages should be checked before any station is consolidated.

{% include figure.liquid loading="lazy" path="assets/img/ddareungi/logit.png" title="Predicted stock-out probability by elevation" class="img-fluid rounded z-depth-1" %}

<div class="caption">Predicted stock-out probability from the logistic model. Regardless of subway distance, it rises quickly above 40 m. Labels are in Korean.</div>

### Tools

R (LOESS, coplot, glm), R Markdown, Shiny, Python, Node.js, Seoul Open Data APIs, Copernicus DEM, KMA weather stations
