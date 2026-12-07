# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure05_relative_valuation_update` - Figure 5 (update): plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:10:02+00:00" title="2026-12-07 06:10 UTC">2026-12-07</time></p>
```


The values plotted in Figure 5, one row per bar: `model`, `label`, `bar` (base, large or single), `spec`, `n_dimensions`, `rv` (eq. 15), `rv_se_quarters` (the SD of the quarterly RV over the square root of `n_quarters`), `first_quarter`, `last_quarter` and `paper_approx`, the paper's value read from its PDF. Written by `src/plots/plot_figure5.py --period update` from the dataframe `relative_valuation_results`.


## DataFrame Glimpse

```text
Rows: 13
Columns: 12
$ window         <str> 'update', 'update', 'update', 'update', 'update'
$ model          <str> 'placebo', 'beta', 'chars', 'rs_binary', 'rs_binary'
$ label          <str> 'Placebo', 'Beta', 'Chars', 'RS-Binary', 'RS-Binary'
$ bar            <str> 'single', 'single', 'single', 'base', 'large'
$ spec           <str> 'embeddings', 'embeddings', 'embeddings', 'embeddings', 'embeddings'
$ n_dimensions   <i64> 4, 1, 4, 4, 10
$ rv             <f64> 0.0002973388781353688, 0.004112410789426563, 0.1296201216997502, 0.3340815142124462, 0.588042138438356
$ rv_se_quarters <f64> 0.000607779114605939, 0.0019635719873042673, 0.00902468318622954, 0.020538884626342537, 0.013232825788079033
$ n_quarters     <i64> 12, 12, 12, 12, 12
$ first_quarter  <str> '2023Q1', '2023Q1', '2023Q1', '2023Q1', '2023Q1'
$ last_quarter   <str> '2025Q4', '2025Q4', '2025Q4', '2025Q4', '2025Q4'
$ paper_approx   <f64> -0.0053, 0.0112, 0.1549, 0.3004, 0.6278


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure05_relative_valuation_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure05_relative_valuation_update/figure05_relative_valuation_update.csv`                                                                 |
| Content                        | `sha256:61393f17a594dfa408369d3bc52766d9dc6e48325fc2417638645b93aaf3d9b2` · 1,484 bytes · 13 rows · 12 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 12 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure05_relative_valuation_update`



## Dataframe Manifest

| Dataframe Name                 | Figure 5 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure05_relative_valuation_update](../juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Relative Valuation, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the relative valuation summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure05_relative_valuation_update/figure05_relative_valuation_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure05_relative_valuation_update](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure05_relative_valuation_update.md)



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

