---
date: "2026-12-07 10:32:50"
tags: "Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data"
category: "Figure, Benchmark, Relative Valuation, Update"
---

# Chart: Figure 5 (update): relative valuation benchmark, base and large models
Out-of-sample R-squared of the valuation residual on each model's asset embeddings, at 4 and 10 dimensions, averaged over 2023Q1-2025Q4


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T16:32:50+00:00" title="2026-12-07 16:32 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T06:10:02+00:00" title="2026-12-07 06:10 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data</p>
```
[Full Screen Chart](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation_update.html)




Reproduces Figure 5 of Gabaix, Koijen, Richmond and Yogo (Section 7.1), the
relative valuation benchmark. The asset embeddings of quarter t explain the
valuation residual of quarter t (log market equity net of log book equity,
eq. 13) in a ridge regression fitted on 80% of the firms. The RV score (eq. 15)
is the out-of-sample R-squared on the other 20%.

Each embedding model is drawn at the base dimension (4, the number of
characteristics) and the large one (10). Placebo, Beta and Chars are single
bars, as in the paper. Scores are the mean over the quarters of the period:
2005Q1–2022Q4, the paper's sample, in the replication, and 2023Q1–2025Q4 in
the update (`PERIODS` in `src/settings.py`).

How to read it:

- The short dark marks are the paper's values, read from the coordinates of
  its bars in the PDF. The update keeps them as the reference.
- With more than one quarter, the whiskers are ±1.96 standard errors of the
  mean over quarters.
- A model with no result is left out and named in the subtitle: Word2Vec,
  which is not estimated yet.

Made by `doit figures:figure05_relative_valuation` and, for the update,
`doit figures:figure05_relative_valuation_update` (`src/plots/plot_figure5.py` with
`--period`). Both
read the dataframe `relative_valuation_results`, its `replication` or `update`
window, and write the PNG, a PDF and the plotted values to their folder in
`_output/figures/`.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure05_relative_valuation_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure05_relative_valuation_update/figure05_relative_valuation_update.html`                                                                 |
| Content                        | `sha256:c30a7ad151be7d0746e883a4905bb534e36c2ed41486e895580affe11c29c23d` · 95,868 bytes                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure05_relative_valuation_update`: now at `sha256:61393f17a594…`





## Chart Specs

| Chart Name             | Figure 5 (update): relative valuation benchmark, base and large models                                                   |
|------------------------|------------------------------------------------------------|
| Chart ID               | figure05_relative_valuation_update                                               |
| Tags                   | Figure, Benchmark, Relative Valuation, Update                                      |
| Data Frequency         | Quarterly                                              |
| Observation Period     | Quarter end, averaged over the quarters of 2023Q1-2025Q4 in the sample                                     |
| Units                  | Out-of-sample R-squared (RV, eq. 15)                                                  |
| Data Series            | Placebo, Beta, Chars, RS-Binary, RS-Ranks, RS-L-0, RS-L-Min, RS-L, Word2Vec                                            |
| HTML Chart             | [HTML](../download_chart/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation_update.html)    |


## Dataframe Manifest

| Dataframe Name                 | Figure 5 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure05_relative_valuation_update](../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Relative Valuation, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the relative valuation summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure05_relative_valuation_update/figure05_relative_valuation_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure05_relative_valuation_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure05_relative_valuation_update.md)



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
