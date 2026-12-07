---
date: "2026-12-07 15:04:12"
tags: "Earlier public P16 ChartBook figure pages"
category: "Figure, Benchmark, Return Comovement, Update"
---

# Chart: Figure 10 (update): return comovement, embeddings plus characteristics
RC of each 10-dimensional embedding model alone and combined with the six characteristics


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T21:04:12+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T21:04:13+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Earlier public P16 ChartBook figure pages</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars_update.html)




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


**About this archive.** This page displays the original published figure. Its linked inventory identifies the archived HTML by file hash. The numerical source tables are not distributed in this edition.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure10_return_comovement_emb_plus_chars_update/figure10_return_comovement_emb_plus_chars_update.html`                                                                 |
| Content                        | `sha256:e7e2b86011f9ece9b421e67ae3b2015c87cf0a8c136514b45fe1dcd61c7816e5` · 101,824 bytes                                                               |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure_archive_inventory`: now at `sha256:85fb11df3237…`





## Chart Specs

| Chart Name             | Figure 10 (update): return comovement, embeddings plus characteristics                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure10_return_comovement_emb_plus_chars_update                                               |
| Tags                   | Figure, Benchmark, Return Comovement, Update                                      |
| Data Frequency         | Monthly returns, quarterly embeddings                                              |
| Observation Period     | Month end, pooled over the return quarters of 2023Q2-2025Q4 in the sample                                     |
| Units                  | Out-of-sample R-squared (RC, eq. 17)                                                  |
| Data Series            | Embeddings, Embeddings plus characteristics                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars_update.html)    |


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

