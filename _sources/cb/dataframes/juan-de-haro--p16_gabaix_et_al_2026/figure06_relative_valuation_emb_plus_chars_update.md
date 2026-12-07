# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars_update` - Figure 6 (update): plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:10:03+00:00" title="2026-12-07 06:10 UTC">2026-12-07</time></p>
```


The values plotted in Figure 6, one row per bar, with the columns of Figure 5's dataframe; `spec` is `embeddings` or `plus_chars` (the embeddings and the four characteristics in one ridge regression). Written by `src/plots/plot_figure6.py --period update` from the dataframe `relative_valuation_results`.


## DataFrame Glimpse

```text
Rows: 13
Columns: 12
$ window         <str> 'update', 'update', 'update', 'update', 'update'
$ model          <str> 'placebo', 'beta', 'chars', 'rs_binary', 'rs_binary'
$ label          <str> 'Placebo', 'Beta', 'Chars', 'RS-Binary', 'RS-Binary'
$ bar            <str> 'single', 'single', 'single', 'embeddings', 'plus_chars'
$ spec           <str> 'embeddings', 'embeddings', 'embeddings', 'embeddings', 'plus_chars'
$ n_dimensions   <i64> 10, 1, 4, 10, 10
$ rv             <f64> -0.00018062828723047764, 0.004112410789426563, 0.1296201216997502, 0.588042138438356, 0.632800110204666
$ rv_se_quarters <f64> 0.00088704617710488, 0.0019635719873042673, 0.00902468318622954, 0.013232825788079033, 0.013270256279274934
$ n_quarters     <i64> 12, 12, 12, 12, 12
$ first_quarter  <str> '2023Q1', '2023Q1', '2023Q1', '2023Q1', '2023Q1'
$ last_quarter   <str> '2025Q4', '2025Q4', '2025Q4', '2025Q4', '2025Q4'
$ paper_approx   <f64> -0.0053, 0.0112, 0.1549, 0.6278, 0.6585


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure06_relative_valuation_emb_plus_chars_update/figure06_relative_valuation_emb_plus_chars_update.csv`                                                                 |
| Content                        | `sha256:a1b797577c7653a00afb4ed2f794664f0b0799b5e7aa5a699f78a8bb1c0d99d5` · 1,545 bytes · 13 rows · 12 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 12 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure06_relative_valuation_emb_plus_chars_update`



## Dataframe Manifest

| Dataframe Name                 | Figure 6 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure06_relative_valuation_emb_plus_chars_update](../juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Relative Valuation, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the relative valuation summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure06_relative_valuation_emb_plus_chars_update/figure06_relative_valuation_emb_plus_chars_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure06_relative_valuation_emb_plus_chars_update](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure06_relative_valuation_emb_plus_chars_update.md)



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

