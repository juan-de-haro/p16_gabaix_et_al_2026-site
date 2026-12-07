# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure04_variance_explained_chars_text` - Figure 4: plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:41:53+00:00" title="2026-12-07 06:41 UTC">2026-12-07</time></p>
```


The values plotted in Figure 4, long format: `quarter`, `panel` (A to D), `target`, `method` (Holdings-based, JKP, Cohere, OpenAI, Placebo), `dimension` (K) and `r2`. Written by `src/plots/plot_figure4.py`.


## DataFrame Glimpse

```text
Rows: 2560
Columns: 7
$ quarter   <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ panel     <str> 'A', 'A', 'A', 'A', 'A'
$ target    <str> 'holdings', 'holdings', 'holdings', 'holdings', 'holdings'
$ method    <str> 'holdings', 'holdings', 'holdings', 'holdings', 'holdings'
$ dimension <i64> 1, 2, 3, 4, 5
$ r2        <f64> 0.3346947251924103, 0.37903943075754026, 0.41772611374662716, 0.4463212750926694, 0.465445345255321
$ paper_r2  <f64> 0.327, 0.368, null, 0.446, null


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure04_variance_explained_chars_text`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure04_variance_explained_chars_text/figure04_variance_explained_chars_text.csv`                                                                 |
| Content                        | `sha256:6c017fecd647246f2c714573fb45bcb38dc9ee40ecb0a1143ee6970181c8c89a` · 120,243 bytes · 2,560 rows · 7 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 7 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure04_variance_explained_chars_text`



## Dataframe Manifest

| Dataframe Name                 | Figure 4: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure04_variance_explained_chars_text](../juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, JKP Global Factor Data, OpenAI embeddings API, Cohere embed API                                          |
| Providers                      | WRDS, OpenAI, Cohere                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/, https://platform.openai.com/docs/guides/embeddings, https://docs.cohere.com/reference/embed                                   |
| Tags                           | Figure, Embeddings, Replication                                             |
| How is data pulled?            | Computed from the common sample and the embeddings (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure04_variance_explained_chars_text/figure04_variance_explained_chars_text.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure04_variance_explained_chars_text](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure04_variance_explained_chars_text.md)



## Pipeline Manifest

| Pipeline Name                   | P16. Asset and Investor Embeddings                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [juan-de-haro/p16_gabaix_et_al_2026](../../../index.md)              |
| Maintainer                      | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li               |
| Contributors                    | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li |
| Repository                     | https://github.com/juan-de-haro/p16_gabaix_et_al_2026                  |
| Pipeline Web Page               | <a href="file:///Users/juandeharo/repos/uchicago-data-pipelines-qf/p16_chartbook_outputs/docs/index.html">Pipeline Web Page</a> |
| OS Compatibility                | Windows, Linux, macOS |


**Build Commands:**
```
doit
```

