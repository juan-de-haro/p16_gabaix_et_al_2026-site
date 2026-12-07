# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim` - Figure 13: plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:42:03+00:00" title="2026-12-07 06:42 UTC">2026-12-07</time></p>
```


The values plotted in Figure 13, one row per number of dimensions (4, 8, 16, 32, 64, 128): `model`, `label`, `n_dimensions`, `mp`, `mp_se`, `alpha`, and the paper's values `paper_approx` (RS-L-Min) and `paper_ps_bert_approx` (PS-BERT, not replicated). Written by `src/plots/plot_figure13.py` from the dataframe `managed_portfolio_results`.


## DataFrame Glimpse

```text
Rows: 6
Columns: 9
$ quarter              <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ model                <str> 'rs_l_min', 'rs_l_min', 'rs_l_min', 'rs_l_min', 'rs_l_min'
$ label                <str> 'RS-L-Min', 'RS-L-Min', 'RS-L-Min', 'RS-L-Min', 'RS-L-Min'
$ n_dimensions         <i64> 4, 8, 16, 32, 64
$ mp                   <f64> 0.15570636246218272, 0.17807680595761533, 0.1733986848217749, 0.18099849672762, 0.16739636185602635
$ mp_se                <f64> 0.005477709331080448, 0.00614396073200469, 0.00588028712516443, 0.005875539492698774, 0.00553455063065543
$ alpha                <f64> 10.0, 10.0, 31.6227766016838, 31.6227766016838, 100.0
$ paper_approx         <f64> 0.1331, 0.1504, 0.1583, 0.1638, 0.1654
$ paper_ps_bert_approx <f64> 0.3497, 0.4449, 0.4998, 0.5331, 0.5826


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure13_managed_portfolio_high_dim/figure13_managed_portfolio_high_dim.csv`                                                                 |
| Content                        | `sha256:50f9171d7a7d484f5ecc91e3e9a7fdd4085c190e3fab5c105ef34364f8dfee6c` · 638 bytes · 6 rows · 9 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 9 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim`



## Dataframe Manifest

| Dataframe Name                 | Figure 13: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure13_managed_portfolio_high_dim](../juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Managed Portfolio, Replication                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the managed portfolio results (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure13_managed_portfolio_high_dim/figure13_managed_portfolio_high_dim.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure13_managed_portfolio_high_dim](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure13_managed_portfolio_high_dim.md)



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

