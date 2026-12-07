---
date: "2026-12-07 10:32:50"
tags: "Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data"
category: "Figure, Benchmark, Relative Valuation, Update"
---

# Chart: Figure 6 (update): relative valuation, embeddings plus characteristics
RV of each 10-dimensional embedding model alone and combined with the four characteristics, averaged over 2023Q1-2025Q4


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T16:32:50+00:00" title="2026-12-07 16:32 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T06:10:03+00:00" title="2026-12-07 06:10 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars_update.html)




Reproduces Figure 6 of Gabaix, Koijen, Richmond and Yogo (Section 7.1): do
the holdings-based embeddings add to the firm characteristics in the relative
valuation benchmark?

For each large (10-dimensional) embedding model, the first bar repeats its RV
from Figure 5. The second is the RV of the combined model: the embeddings and
the four characteristics in one ridge regression. Placebo (at 10 dimensions),
Beta and Chars are single bars, as in the paper. Scores are averaged over the
quarters of the period: 2005Q1–2022Q4 in the replication, 2023Q1–2025Q4 in the
update.

The paper's values are the short dark marks, and the whiskers are ±1.96
standard errors of the mean over quarters. A model with no result (Word2Vec,
not estimated yet) is left out and named in the subtitle.

Made by `doit figures:figure06_relative_valuation_emb_plus_chars` and, for the update,
`doit figures:figure06_relative_valuation_emb_plus_chars_update` (`src/plots/plot_figure6.py` with
`--period`).
Both read the dataframe `relative_valuation_results` and write the PNG, a PDF
and the plotted values to their folder in `_output/figures/`.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure06_relative_valuation_emb_plus_chars_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure06_relative_valuation_emb_plus_chars_update/figure06_relative_valuation_emb_plus_chars_update.html`                                                                 |
| Content                        | `sha256:7bd5ccdc50323107cbb9a1d3ff763785e8e15c9a937957222d060b898b7631c4` · 102,146 bytes                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars_update`: now at `sha256:a1b797577c76…`





## Chart Specs

| Chart Name             | Figure 6 (update): relative valuation, embeddings plus characteristics                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure06_relative_valuation_emb_plus_chars_update                                               |
| Tags                   | Figure, Benchmark, Relative Valuation, Update                                      |
| Data Frequency         | Quarterly                                              |
| Observation Period     | Quarter end, averaged over the quarters of 2023Q1-2025Q4 in the sample                                     |
| Units                  | Out-of-sample R-squared (RV, eq. 15)                                                  |
| Data Series            | Embeddings, Embeddings plus characteristics                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars_update.html)    |


## Dataframe Manifest

| Dataframe Name                 | Figure 6 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure06_relative_valuation_emb_plus_chars_update](../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Relative Valuation, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the relative valuation summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure06_relative_valuation_emb_plus_chars_update/figure06_relative_valuation_emb_plus_chars_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure06_relative_valuation_emb_plus_chars_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure06_relative_valuation_emb_plus_chars_update.md)



## Pipeline Manifest

| Pipeline Name                   | P16. Asset and Investor Embeddings                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [juan-de-haro/p16_gabaix_et_al_2026](../../index.md)              |
| Maintainer                      | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li               |
| Contributors                    | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li |
| Repository                     | https://github.com/juan-de-haro/p16_gabaix_et_al_2026                  |
| Pipeline Web Page               | <a href="file:///Users/juandeharo/repos/uchicago-data-pipelines-qf/p16_chartbook_outputs/docs/index.html">Pipeline Web Page</a> |
| OS Compatibility                | Windows, Linux, macOS |


**Build Commands:**
```
doit
```
