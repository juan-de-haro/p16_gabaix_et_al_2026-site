# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure07_relative_valuation_text_update` - Figure 7 (update): plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:10:05+00:00" title="2026-12-07 06:10 UTC">2026-12-07</time></p>
```


The values plotted in Figure 7, one row per bar: `model`, `label`, `bar`, `n_dimensions`, `rv`, `alpha` (the ridge penalty), `n_test` (test firms, the same for every bar), `first_quarter` = `last_quarter` = 2025Q4, and `paper_approx`. One cross section, so `rv_se_quarters` is empty. Written by `src/plots/plot_figure7.py --period update` from `_data/benchmarks/relative_valuation/results/text_2025Q4.parquet`.


## DataFrame Glimpse

```text
Rows: 17
Columns: 13
$ quarter        <str> '2025Q4', '2025Q4', '2025Q4', '2025Q4', '2025Q4'
$ model          <str> 'placebo', 'beta', 'chars', 'rs_binary', 'rs_binary'
$ label          <str> 'Placebo', 'Beta', 'Chars', 'RS-Binary', 'RS-Binary'
$ bar            <str> 'single', 'single', 'single', 'base', 'large'
$ n_dimensions   <i64> 4, 1, 4, 4, 10
$ rv             <f64> -0.000532731017138355, 0.00413368293352334, 0.16614284910771948, 0.28645489623373654, 0.615805972668378
$ rv_se_quarters <str> null, null, null, null, null
$ n_quarters     <i64> 1, 1, 1, 1, 1
$ first_quarter  <str> '2025Q4', '2025Q4', '2025Q4', '2025Q4', '2025Q4'
$ last_quarter   <str> '2025Q4', '2025Q4', '2025Q4', '2025Q4', '2025Q4'
$ alpha          <f64> 10000.0, 100.0, 46.41588833612773, 21.54434690031882, 4.64158883361277
$ n_test         <i64> 377, 377, 377, 377, 377
$ paper_approx   <f64> -0.0008, 0.0175, 0.1099, 0.4366, 0.6924


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure07_relative_valuation_text_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure07_relative_valuation_text_update/figure07_relative_valuation_text_update.csv`                                                                 |
| Content                        | `sha256:464f974ad3737f28cebbd4a7a480fb4dde246e79b612783d17d5a652f0e14f7e` · 1,640 bytes · 17 rows · 13 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 13 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure07_relative_valuation_text_update`



## Dataframe Manifest

| Dataframe Name                 | Figure 7 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure07_relative_valuation_text_update](../juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data, OpenAI embeddings API, Cohere embed API                                          |
| Providers                      | WRDS, OpenAI, Cohere                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/, https://platform.openai.com/docs/guides/embeddings, https://docs.cohere.com/reference/embed                                   |
| Tags                           | Figure, Benchmark, Relative Valuation, Text, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the text-based relative valuation run (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure07_relative_valuation_text_update/figure07_relative_valuation_text_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure07_relative_valuation_text_update](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure07_relative_valuation_text_update.md)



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

