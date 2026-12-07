---
date: "2026-12-07 10:32:50"
tags: "Thomson Reuters S12 mutual fund holdings, JKP Global Factor Data, OpenAI embeddings API, Cohere embed API"
category: "Figure, Embeddings, Update"
---

# Chart: Figure 4 (update): variance explained by holdings, characteristics and text
R-squared of holdings, JKP characteristics and text embeddings on the first K factors of each way of describing firms, 2025Q4


```{raw} html
<p class="cb-freshness">Chart updated <time class="cb-relative-time" datetime="2026-12-07T16:32:50+00:00" title="2026-12-07 16:32 UTC">2026-12-07</time> · Data updated <time class="cb-relative-time" datetime="2026-12-07T06:41:56+00:00" title="2026-12-07 06:41 UTC">2026-12-07</time></p>
```


## Chart
```{raw} html
<iframe src="../../_static/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text_update.html" height="500px" width="100%"></iframe>

<p style="text-align: center;">Sources: Thomson Reuters S12 mutual fund holdings, JKP Global Factor Data, OpenAI embeddings API, Cohere embed API</p>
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




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Chart `juan-de-haro/p16_gabaix_et_al_2026:chart/figure04_variance_explained_chars_text_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure04_variance_explained_chars_text_update/figure04_variance_explained_chars_text_update.html`                                                                 |
| Content                        | `sha256:80f4f11bbf0227bdaff5940a117b80d8265304655b7dfa9b2677aa202b7e59c4` · 360,870 bytes                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |


**Made from:**

- `juan-de-haro/p16_gabaix_et_al_2026:figure04_variance_explained_chars_text_update`: now at `sha256:cb97e47faead…`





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

| Dataframe Name                 | Figure 4 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure04_variance_explained_chars_text_update](../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, JKP Global Factor Data, OpenAI embeddings API, Cohere embed API                                          |
| Providers                      | WRDS, OpenAI, Cohere                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/, https://platform.openai.com/docs/guides/embeddings, https://docs.cohere.com/reference/embed                                   |
| Tags                           | Figure, Embeddings, Update                                             |
| How is data pulled?            | Computed from the common sample and the embeddings (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure04_variance_explained_chars_text_update/figure04_variance_explained_chars_text_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure04_variance_explained_chars_text_update](../charts/juan-de-haro--p16_gabaix_et_al_2026.figure04_variance_explained_chars_text_update.md)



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
