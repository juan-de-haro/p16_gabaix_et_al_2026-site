# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure07_relative_valuation_text` - Figure 7: plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:09:50+00:00" title="2026-12-07 06:09 UTC">2026-12-07</time></p>
```


The values plotted in Figure 7, one row per bar: `model`, `label`, `bar`, `n_dimensions`, `rv`, `alpha` (the ridge penalty), `n_test` (test firms, the same for every bar), `first_quarter` = `last_quarter` = 2022Q4, and `paper_approx`. One cross section, so `rv_se_quarters` is empty. Written by `src/plots/plot_figure7.py` from `_data/benchmarks/relative_valuation/results/text_2022Q4.parquet`.


## DataFrame Glimpse

```text
Rows: 17
Columns: 13
$ quarter        <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ model          <str> 'placebo', 'beta', 'chars', 'rs_binary', 'rs_binary'
$ label          <str> 'Placebo', 'Beta', 'Chars', 'RS-Binary', 'RS-Binary'
$ bar            <str> 'single', 'single', 'single', 'base', 'large'
$ n_dimensions   <i64> 4, 1, 4, 4, 10
$ rv             <f64> 0.00039954202685632545, 0.018026776261683475, 0.12652170978874788, 0.24925362793050787, 0.4702721151684732
$ rv_se_quarters <str> null, null, null, null, null
$ n_quarters     <i64> 1, 1, 1, 1, 1
$ first_quarter  <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ last_quarter   <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ alpha          <f64> 10000.0, 46.41588833612773, 46.41588833612773, 46.41588833612773, 10.0
$ n_test         <i64> 418, 418, 418, 418, 418
$ paper_approx   <f64> -0.0008, 0.0175, 0.1099, 0.4366, 0.6924


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure07_relative_valuation_text`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure07_relative_valuation_text/figure07_relative_valuation_text.csv`                                                                 |
| Content                        | `sha256:8ced9c97d2e3baa8bb762bb5392585d9ddea962c858ca497fd68e2bafa530ef0` · 1,656 bytes · 17 rows · 13 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 13 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure07_relative_valuation_text`



## Dataframe Manifest

| Dataframe Name                 | Figure 7: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure07_relative_valuation_text](../juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data, OpenAI embeddings API, Cohere embed API                                          |
| Providers                      | WRDS, OpenAI, Cohere                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/, https://platform.openai.com/docs/guides/embeddings, https://docs.cohere.com/reference/embed                                   |
| Tags                           | Figure, Benchmark, Relative Valuation, Text, Replication                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the text-based relative valuation run (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure07_relative_valuation_text/figure07_relative_valuation_text.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure07_relative_valuation_text](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure07_relative_valuation_text.md)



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

