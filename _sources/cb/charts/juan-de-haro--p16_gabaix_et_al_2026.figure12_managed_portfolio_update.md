---
date: "2026-12-07 15:04:12"
tags: "Earlier public P16 ChartBook figure pages"
category: "Figure, Benchmark, Managed Portfolio, Update"
---

# Chart: Figure 12 (update): managed portfolio benchmark, base and large models
How well each model predicts a held-out fund's second largest position from its other positions, at 6 and 10 dimensions, 2025Q4


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T21:04:12+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T21:04:13+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Earlier public P16 ChartBook figure pages</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio_update.html)




Reproduces Figure 12 of Gabaix, Koijen, Richmond and Yogo (Section 7.3), the
managed portfolio benchmark, in a single cross section: 2022Q4, the only
quarter the paper reports, in the replication, and 2025Q4 in the update. Each
model predicts the second largest position of held-out S12 funds from their
other positions (1,067 funds in 2022Q4, 1,005 in 2025Q4).

The MP score (eq. 19) is 0 for a uniform guess and 1 for a perfect one. Our
`mp` uses the candidate-normalized form of the 2024 draft. Eq. (19) as printed
in the 2026 paper is a diagnostic in the results table (`mp_eq19_printed`),
pending clarification with the authors.

Each model is drawn at the base dimension (6) and the large one (10). Placebo,
Beta and Chars are single bars, as in the paper.

How to read it:

- The short dark marks are the paper's values.
- The whiskers are ±1.96 bootstrap standard errors across test funds: the
  uncertainty of each score, not of a comparison. The paired standard errors of
  the differences, much smaller, are in
  `_data/benchmarks/managed_portfolio/differences/<quarter>.parquet`.
- The y-axis is the paper's, 0 to 0.30, widened if a value falls outside it.
- Word2Vec is left out, and named in the subtitle, until its estimator is in
  the pipeline.

Made by `doit figures:figure12_managed_portfolio` and, for the update,
`doit figures:figure12_managed_portfolio_update` (`src/plots/plot_figure12.py` with
`--period`). They read
the dataframes `managed_portfolio_results` (2022Q4) and
`managed_portfolio_results_update` (2025Q4), and write the PNG, a PDF and the
plotted values to their folder in `_output/figures/`.


**About this archive.** This page displays the original published figure. Its linked inventory identifies the archived HTML by file hash. The numerical source tables are not distributed in this edition.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure12_managed_portfolio_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure12_managed_portfolio_update/figure12_managed_portfolio_update.html`                                                                 |
| Content                        | `sha256:4a994716945f413088e3f7851ee0cc9b3cf49efbe5d01ff9e274c35163cc8619` · 87,898 bytes                                                               |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure_archive_inventory`: now at `sha256:85fb11df3237…`





## Chart Specs

| Chart Name             | Figure 12 (update): managed portfolio benchmark, base and large models                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure12_managed_portfolio_update                                               |
| Tags                   | Figure, Benchmark, Managed Portfolio, Update                                      |
| Data Frequency         | Single cross section (2025Q4)                                              |
| Observation Period     | Quarter end                                     |
| Units                  | MP score (eq. 19): 0 for a uniform guess, 1 for a perfect one                                                  |
| Data Series            | Placebo, Beta, Chars, RS-Binary, RS-Ranks, RS-L-0, RS-L-Min, RS-L, Word2Vec                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio_update.html)    |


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

