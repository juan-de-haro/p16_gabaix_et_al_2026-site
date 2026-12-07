# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure12_managed_portfolio` - Figure 12: plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:42:00+00:00" title="2026-12-07 06:42 UTC">2026-12-07</time></p>
```


The values plotted in Figure 12, one row per bar: `quarter`, `model`, `label`, `size` (base, large or single), `n_dimensions`, `mp` (eq. 19), `mp_se` (bootstrap standard error across test funds), `alpha` (ridge penalty of the investor fold-in), `n_cases` and `paper_approx`. Written by `src/plots/plot_figure12.py` from the dataframe `managed_portfolio_results`.


## DataFrame Glimpse

```text
Rows: 13
Columns: 10
$ quarter      <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ model        <str> 'placebo', 'beta', 'chars', 'rs_binary', 'rs_binary'
$ label        <str> 'Placebo', 'Beta', 'Chars', 'RS-Binary', 'RS-Binary'
$ size         <str> 'single', 'single', 'single', 'base', 'large'
$ n_dimensions <i64> 6, 1, 6, 6, 10
$ mp           <f64> -4.06874502600907e-06, 0.00466975083690524, 0.17854796260708838, 0.163937945701715, 0.15958915222711367
$ mp_se        <f64> 1.06100359106488e-06, 0.0003788039720092683, 0.006828016142059584, 0.00604122032732466, 0.0057334567625033
$ alpha        <f64> 100000.0, 31.6227766016838, 3.16227766016838, 3.16227766016838, 10.0
$ n_cases      <i64> 1067, 1067, 1067, 1067, 1067
$ paper_approx <f64> -0.0012, 0.0042, 0.1806, 0.1473, 0.1434


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure12_managed_portfolio`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure12_managed_portfolio/figure12_managed_portfolio.csv`                                                                 |
| Content                        | `sha256:875f6c95de89e4d5075056f2ed1053e0a32f8af822af8e6cdd866b6e44f66da6` · 1,287 bytes · 13 rows · 10 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 10 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure12_managed_portfolio`



## Dataframe Manifest

| Dataframe Name                 | Figure 12: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure12_managed_portfolio](../juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Managed Portfolio, Replication                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the managed portfolio results (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure12_managed_portfolio/figure12_managed_portfolio.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure12_managed_portfolio](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure12_managed_portfolio.md)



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

