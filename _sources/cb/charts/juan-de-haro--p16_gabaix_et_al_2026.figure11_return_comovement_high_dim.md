---
date: "2026-12-07 10:32:50"
tags: "Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data"
category: "Figure, Benchmark, Return Comovement, Replication"
---

# Chart: Figure 11: return comovement at high dimensions
RC of the RS-L-Min embeddings at 4 to 128 dimensions with its 95% bootstrap band, against the paper's RS-L-Min and OS-BERT


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T16:32:50+00:00" title="2026-12-07 16:32 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T06:41:58+00:00" title="2026-12-07 06:41 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim.html)




Reproduces Figure 11 of Gabaix, Koijen, Richmond and Yogo (Section 7.2): the
RC score of the RS-L-Min embeddings as the number of dimensions grows, at
K = 4, 8, 16, 32, 64 and 128, with its 95% bootstrap band.

The dashed lines are the paper's values, read from the coordinates of its
markers in the PDF: RS-L-Min, and OS-BERT ("Transformer"), which this project
does not replicate. The RC of the six characteristics is in the plotted values
(`chars_rc`) but not drawn, as in the paper.

The scores pool the months of the period, as in Figure 9: return quarters
2005Q2–2022Q4 in the replication, 2023Q2–2025Q4 in the update.

Made by `doit figures:figure11_return_comovement_high_dim` and, for the update,
`doit figures:figure11_return_comovement_high_dim_update` (`src/plots/plot_figure11.py` with
`--period`).
Both read the dataframe `return_comovement_results` and write the PNG, a PDF
and the plotted values to their folder in `_output/figures/`.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure11_return_comovement_high_dim`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure11_return_comovement_high_dim/figure11_return_comovement_high_dim.html`                                                                 |
| Content                        | `sha256:2e66bff02ca199053c69e6832b37e03d757447404c05878d15ce3d7cae7ae4ea` · 154,058 bytes                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure11_return_comovement_high_dim`: now at `sha256:ff4ba42edf9a…`





## Chart Specs

| Chart Name             | Figure 11: return comovement at high dimensions                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure11_return_comovement_high_dim                                               |
| Tags                   | Figure, Benchmark, Return Comovement, Replication                                      |
| Data Frequency         | Monthly returns, quarterly embeddings                                              |
| Observation Period     | Month end, pooled over the return quarters of 2005Q2-2022Q4 in the sample                                     |
| Units                  | Out-of-sample R-squared (RC, eq. 17)                                                  |
| Data Series            | RS-L-Min, RS-L-Min (paper), OS-BERT (paper)                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim.html)    |


## Dataframe Manifest

| Dataframe Name                 | Figure 11: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure11_return_comovement_high_dim](../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Return Comovement, Replication                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the return comovement summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure11_return_comovement_high_dim/figure11_return_comovement_high_dim.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure11_return_comovement_high_dim](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure11_return_comovement_high_dim.md)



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
