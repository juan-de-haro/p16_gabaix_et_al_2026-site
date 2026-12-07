---
date: "2026-12-07 15:04:12"
tags: "Earlier public P16 ChartBook figure pages"
category: "Figure, Benchmark, Managed Portfolio, Update"
---

# Chart: Figure 13 (update): managed portfolio benchmark at high dimensions
MP of the RS-L-Min embeddings at 4 to 128 dimensions with its 95% bootstrap band, against the paper's RS-L-Min and PS-BERT, 2025Q4


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T21:04:12+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T21:04:13+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Earlier public P16 ChartBook figure pages</p>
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


**About this archive.** This page displays the original published figure. Its linked inventory identifies the archived HTML by file hash. The numerical source tables are not distributed in this edition.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure13_managed_portfolio_high_dim_update/figure13_managed_portfolio_high_dim_update.html`                                                                 |
| Content                        | `sha256:9dbbb60a5d1ff9dcd615533e581c8ce2c9b84530a1cb76b655a2cd8d6fe6f1ae` · 108,732 bytes                                                               |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure_archive_inventory`: now at `sha256:85fb11df3237…`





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

| Dataframe Name                 | Inventory of the archived figure files                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure_archive_inventory](../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure_archive_inventory.md)                                       |
| Sources                        | Earlier public P16 ChartBook figure pages                                          |
| Tags                           | Archive, Figures                                             |
| Dataframe Path                 | `archive/figure_inventory.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure03_rs_variance_explained](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure03_rs_variance_explained.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure03_rs_variance_explained_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure03_rs_variance_explained_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure04_variance_explained_chars_text](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure04_variance_explained_chars_text.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure04_variance_explained_chars_text_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure04_variance_explained_chars_text_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure05_relative_valuation](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure05_relative_valuation.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure05_relative_valuation_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure05_relative_valuation_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure06_relative_valuation_emb_plus_chars](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure06_relative_valuation_emb_plus_chars.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure06_relative_valuation_emb_plus_chars_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure06_relative_valuation_emb_plus_chars_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure07_relative_valuation_text](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure07_relative_valuation_text.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure07_relative_valuation_text_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure07_relative_valuation_text_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure09_return_comovement](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure09_return_comovement.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure09_return_comovement_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure09_return_comovement_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure10_return_comovement_emb_plus_chars.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure10_return_comovement_emb_plus_chars_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure11_return_comovement_high_dim](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure11_return_comovement_high_dim.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure11_return_comovement_high_dim_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure11_return_comovement_high_dim_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure12_managed_portfolio](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure12_managed_portfolio.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure12_managed_portfolio_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure12_managed_portfolio_update.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure13_managed_portfolio_high_dim.md)

- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure13_managed_portfolio_high_dim_update.md)



## Pipeline Manifest

| Pipeline Name                   | P16. Asset and Investor Embeddings                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [juan-de-haro/p16_gabaix_et_al_2026](../../index.md)              |
| Maintainer                      | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li               |
| Contributors                    | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li |
| Repository                     | https://github.com/juan-de-haro/p16_gabaix_et_al_2026                  |
| OS Compatibility                | Windows, Linux, macOS |
| Linked Dataframes               |  [juan-de-haro/p16_gabaix_et_al_2026:figure_archive_inventory](../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure_archive_inventory.md)<br>  |

