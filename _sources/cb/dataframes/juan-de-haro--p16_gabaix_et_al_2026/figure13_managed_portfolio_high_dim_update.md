# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim_update` - Figure 13 (update): plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:42:04+00:00" title="2026-12-07 06:42 UTC">2026-12-07</time></p>
```


The values plotted in Figure 13, one row per number of dimensions (4, 8, 16, 32, 64, 128): `model`, `label`, `n_dimensions`, `mp`, `mp_se`, `alpha`, and the paper's values `paper_approx` (RS-L-Min) and `paper_ps_bert_approx` (PS-BERT, not replicated). Written by `src/plots/plot_figure13.py --period update` from the dataframe `managed_portfolio_results_update`.


## DataFrame Glimpse

```text
Rows: 6
Columns: 9
$ quarter              <str> '2025Q4', '2025Q4', '2025Q4', '2025Q4', '2025Q4'
$ model                <str> 'rs_l_min', 'rs_l_min', 'rs_l_min', 'rs_l_min', 'rs_l_min'
$ label                <str> 'RS-L-Min', 'RS-L-Min', 'RS-L-Min', 'RS-L-Min', 'RS-L-Min'
$ n_dimensions         <i64> 4, 8, 16, 32, 64
$ mp                   <f64> 0.2175552762907048, 0.22017692216711793, 0.2214718743278371, 0.227038499576722, 0.20625001418568867
$ mp_se                <f64> 0.007780028272332783, 0.00770328779440759, 0.00718180860952173, 0.0069512693833315, 0.006364999947883084
$ alpha                <f64> 3.16227766016838, 10.0, 31.6227766016838, 31.6227766016838, 100.0
$ paper_approx         <f64> 0.1331, 0.1504, 0.1583, 0.1638, 0.1654
$ paper_ps_bert_approx <f64> 0.3497, 0.4449, 0.4998, 0.5331, 0.5826


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure13_managed_portfolio_high_dim_update/figure13_managed_portfolio_high_dim_update.csv`                                                                 |
| Content                        | `sha256:5f676f9845e1121d298a58aca19bec98fe6ccadf74cd132c3a0583e8026c37f2` · 649 bytes · 6 rows · 9 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 9 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim_update`



## Dataframe Manifest

| Dataframe Name                 | Figure 13 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure13_managed_portfolio_high_dim_update](../juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Managed Portfolio, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the managed portfolio results (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure13_managed_portfolio_high_dim_update/figure13_managed_portfolio_high_dim_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim_update](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure13_managed_portfolio_high_dim_update.md)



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

