---
date: "2026-12-07 10:32:50"
tags: "Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data"
category: "Figure, Benchmark, Managed Portfolio, Update"
---

# Chart: Figure 13 (update): managed portfolio benchmark at high dimensions
MP of the RS-L-Min embeddings at 4 to 128 dimensions with its 95% bootstrap band, against the paper's RS-L-Min and PS-BERT, 2025Q4


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T16:32:50+00:00" title="2026-12-07 16:32 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T06:42:04+00:00" title="2026-12-07 06:42 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.html)




Reproduces Figure 13 of Gabaix, Koijen, Richmond and Yogo (Section 7.3): the
MP score of the RS-L-Min embeddings at 4, 8, 16, 32, 64 and 128 dimensions,
in 2022Q4 (replication) or 2025Q4 (update). The band is ±1.96 bootstrap standard errors across test funds.

The dashed lines are the paper's values, read from the coordinates of its
markers in the PDF: RS-L-Min, and PS-BERT, which this project does not
replicate. The y-axis starts from Figure 12's range, 0 to 0.30, and widens to
fit every value (PS-BERT reaches 0.62).

Made by `doit figures:figure13_managed_portfolio_high_dim` and, for the update,
`doit figures:figure13_managed_portfolio_high_dim_update` (`src/plots/plot_figure13.py` with
`--period`).
They read the dataframes `managed_portfolio_results` (2022Q4) and
`managed_portfolio_results_update` (2025Q4), and write the PNG, a PDF and the
plotted values to their folder in `_output/figures/`.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure13_managed_portfolio_high_dim_update/figure13_managed_portfolio_high_dim_update.html`                                                                 |
| Content                        | `sha256:9dbbb60a5d1ff9dcd615533e581c8ce2c9b84530a1cb76b655a2cd8d6fe6f1ae` · 108,732 bytes                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim_update`: now at `sha256:5f676f9845e1…`





## Chart Specs

| Chart Name             | Figure 13 (update): managed portfolio benchmark at high dimensions                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure13_managed_portfolio_high_dim_update                                               |
| Tags                   | Figure, Benchmark, Managed Portfolio, Update                                      |
| Data Frequency         | Single cross section (2025Q4)                                              |
| Observation Period     | Quarter end                                     |
| Units                  | MP score (eq. 19): 0 for a uniform guess, 1 for a perfect one                                                  |
| Data Series            | RS-L-Min, RS-L-Min (paper), PS-BERT (paper)                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.html)    |


## Dataframe Manifest

| Dataframe Name                 | Figure 13 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure13_managed_portfolio_high_dim_update](../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Managed Portfolio, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the managed portfolio results (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure13_managed_portfolio_high_dim_update/figure13_managed_portfolio_high_dim_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure13_managed_portfolio_high_dim_update.md)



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
