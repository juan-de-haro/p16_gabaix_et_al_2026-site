---
date: "2026-12-07 10:32:50"
tags: "Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data"
category: "Figure, Benchmark, Return Comovement, Replication"
---

# Chart: Figure 10: return comovement, embeddings plus characteristics
RC of each 10-dimensional embedding model alone and combined with the six characteristics


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T16:32:50+00:00" title="2026-12-07 16:32 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T06:09:53+00:00" title="2026-12-07 06:09 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars.html)




Reproduces Figure 10 of Gabaix, Koijen, Richmond and Yogo (Section 7.2): do
the holdings-based embeddings add to the firm characteristics in explaining
return comovement?

For each large (10-dimensional) embedding model, the first bar repeats its RC
from Figure 9. The second is the RC of the combined model: the embeddings and
the six characteristics in one ridge regression. Placebo (at 10 dimensions),
Beta and Chars are single bars, as in the paper.

The placebo plus the characteristics checks that the combination adds nothing
by itself. It is in the plotted values (`drawn` = false) but not in the figure,
as in the paper. The whiskers are ±1.96 bootstrap standard errors across test
firms, and the short dark marks are the paper's values.

The scores pool the months of the period, as in Figure 9: return quarters
2005Q2–2022Q4 in the replication, 2023Q2–2025Q4 in the update.

Made by `doit figures:figure10_return_comovement_emb_plus_chars` and, for the update,
`doit figures:figure10_return_comovement_emb_plus_chars_update` (`src/plots/plot_figure10.py` with
`--period`).
Both read the dataframe `return_comovement_results` and write the PNG, a PDF
and the plotted values to their folder in `_output/figures/`.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure10_return_comovement_emb_plus_chars/figure10_return_comovement_emb_plus_chars.html`                                                                 |
| Content                        | `sha256:c7fbe7a0cf9113c09601fb15a1d36e7d1560c514dd380cc41d5e1b2d68303759` · 100,966 bytes                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars`: now at `sha256:5732a2c174ae…`





## Chart Specs

| Chart Name             | Figure 10: return comovement, embeddings plus characteristics                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure10_return_comovement_emb_plus_chars                                               |
| Tags                   | Figure, Benchmark, Return Comovement, Replication                                      |
| Data Frequency         | Monthly returns, quarterly embeddings                                              |
| Observation Period     | Month end, pooled over the return quarters of 2005Q2-2022Q4 in the sample                                     |
| Units                  | Out-of-sample R-squared (RC, eq. 17)                                                  |
| Data Series            | Embeddings, Embeddings plus characteristics                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars.html)    |


## Dataframe Manifest

| Dataframe Name                 | Figure 10: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure10_return_comovement_emb_plus_chars](../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Return Comovement, Replication                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the return comovement summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure10_return_comovement_emb_plus_chars/figure10_return_comovement_emb_plus_chars.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure10_return_comovement_emb_plus_chars.md)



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
