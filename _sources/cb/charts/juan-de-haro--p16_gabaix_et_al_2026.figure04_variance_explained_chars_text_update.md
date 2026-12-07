---
date: "2026-12-07 15:04:12"
tags: "Earlier public P16 ChartBook figure pages"
category: "Figure, Embeddings, Update"
---

# Chart: Figure 4 (update): variance explained by holdings, characteristics and text
R-squared of holdings, JKP characteristics and text embeddings on the first K factors of each way of describing firms, 2025Q4


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T21:04:12+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T21:04:13+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Earlier public P16 ChartBook figure pages</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text_update.html)




Reproduces Figure 4 of Gabaix, Koijen, Richmond and Yogo (Section 6.2,
equations 20–23): how much of one data set the first K factors of each way of
describing firms explain, for K = 1 to 128.

The five ways are the holdings (RS-Ranks embeddings), the 153 JKP
characteristics (their first K principal components, after a cross-sectional
rank transform), the Cohere and OpenAI text embeddings (their first K
principal components) and the placebo embeddings. The panels explain:

- **A** the holdings, one regression per investor across firms;
- **B** the 153 rank-normalized JKP characteristics;
- **C** the Cohere vectors;
- **D** the OpenAI vectors.

Each reports the pooled R². The text embeddings are downloaded for one
quarter per period, so the figure is a single cross section: 2022Q4 in the
replication, 2025Q4 in the update.

Made by `doit figures:figure04_variance_explained_chars_text` and, for the update,
`doit figures:figure04_variance_explained_chars_text_update` (`src/plots/plot_figure4.py` with
`--period`). Each
writes the PNG, a PDF and the plotted values (long format: `quarter`, `panel`,
`target`, `method`, `dimension`, `r2`) to its folder in `_output/figures/`.


**About this archive.** This page displays the original published figure. Its linked inventory identifies the archived HTML by file hash. The numerical source tables are not distributed in this edition.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure04_variance_explained_chars_text_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure04_variance_explained_chars_text_update/figure04_variance_explained_chars_text_update.html`                                                                 |
| Content                        | `sha256:80f4f11bbf0227bdaff5940a117b80d8265304655b7dfa9b2677aa202b7e59c4` · 360,870 bytes                                                               |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure_archive_inventory`: now at `sha256:85fb11df3237…`





## Chart Specs

| Chart Name             | Figure 4 (update): variance explained by holdings, characteristics and text                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure04_variance_explained_chars_text_update                                               |
| Tags                   | Figure, Embeddings, Update                                      |
| Data Frequency         | Single cross section (2025Q4)                                              |
| Observation Period     | Quarter end                                     |
| Units                  | R-squared                                                  |
| Data Series            | Holdings-based, JKP, Cohere, OpenAI, Placebo                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text_update.html)    |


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

