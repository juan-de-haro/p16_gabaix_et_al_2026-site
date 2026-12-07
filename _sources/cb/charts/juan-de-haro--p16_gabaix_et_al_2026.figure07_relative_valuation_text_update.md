---
date: "2026-12-07 15:04:12"
tags: "Earlier public P16 ChartBook figure pages"
category: "Figure, Benchmark, Relative Valuation, Text, Update"
---

# Chart: Figure 7 (update): relative valuation, text-based embeddings
RV of the holdings-based and text-based embeddings (Cohere by UMAP, OpenAI by truncation) at 4 and 10 dimensions, one cross section, 2025Q4


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T21:04:12+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T21:04:13+00:00" title="2026-12-07 21:04 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Earlier public P16 ChartBook figure pages</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text_update.html)




Reproduces Figure 7 of Gabaix, Koijen, Richmond and Yogo (Section 7.1): the
bars of Figure 5, plus the text-based embeddings of the firm names from Cohere
and OpenAI.

Every bar comes from a single cross section, not the mean over quarters of
Figure 5: 2022Q4 in the replication, as in the paper, and 2025Q4 in the update
(`PERIODS` in `src/settings.py`). The text-based embeddings are current
snapshots, so they are downloaded for those two quarters only. There is one
quarter, so there are no whiskers.

The text vectors are reduced to 4 and 10 dimensions first, as in the paper
(Appendix D.2; `src/embeddings/make_text_embeddings_k.py`):

- OpenAI (3,072 dimensions): the first K dimensions, rescaled to unit length.
  This is the same as asking the API for K dimensions. See the notebook
  `03_openai_embedding_dimensions`.
- Cohere (1,024 dimensions): UMAP. See the notebook `02_umap_cohere_embeddings`.

The diagnostic reductions by principal components are in the run's results,
not in the figure. The short dark marks are the paper's values.

Made by `doit figures:figure07_relative_valuation_text` and, for the update,
`doit figures:figure07_relative_valuation_text_update` (`src/plots/plot_figure7.py` with
`--period`). They
read `_data/benchmarks/relative_valuation/results/text_<quarter>.parquet`
(`text_2022Q4` or `text_2025Q4`) and write the PNG, a PDF and the plotted values
to their folder in `_output/figures/`.


**About this archive.** This page displays the original published figure. Its linked inventory identifies the archived HTML by file hash. The numerical source tables are not distributed in this edition.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure07_relative_valuation_text_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure07_relative_valuation_text_update/figure07_relative_valuation_text_update.html`                                                                 |
| Content                        | `sha256:974b5b96557cd5b566dd6daba2e2105a6bc496d88acc90564dd35c6262f23420` · 87,738 bytes                                                               |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure_archive_inventory`: now at `sha256:85fb11df3237…`





## Chart Specs

| Chart Name             | Figure 7 (update): relative valuation, text-based embeddings                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure07_relative_valuation_text_update                                               |
| Tags                   | Figure, Benchmark, Relative Valuation, Text, Update                                      |
| Data Frequency         | Single cross section (2025Q4)                                              |
| Observation Period     | Quarter end                                     |
| Units                  | Out-of-sample R-squared (RV, eq. 15)                                                  |
| Data Series            | Placebo, Beta, Chars, RS-Binary, RS-Ranks, RS-L-0, RS-L-Min, RS-L, Word2Vec, Cohere, OpenAI                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text_update.html)    |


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

