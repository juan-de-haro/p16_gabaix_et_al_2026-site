# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure12_managed_portfolio_update` - Figure 12 (update): plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:42:02+00:00" title="2026-12-07 06:42 UTC">2026-12-07</time></p>
```


The values plotted in Figure 12, one row per bar: `quarter`, `model`, `label`, `size` (base, large or single), `n_dimensions`, `mp` (eq. 19), `mp_se` (bootstrap standard error across test funds), `alpha` (ridge penalty of the investor fold-in), `n_cases` and `paper_approx`. Written by `src/plots/plot_figure12.py --period update` from the dataframe `managed_portfolio_results_update`.


## DataFrame Glimpse

```text
Rows: 13
Columns: 10
$ quarter      <str> '2025Q4', '2025Q4', '2025Q4', '2025Q4', '2025Q4'
$ model        <str> 'placebo', 'beta', 'chars', 'rs_binary', 'rs_binary'
$ label        <str> 'Placebo', 'Beta', 'Chars', 'RS-Binary', 'RS-Binary'
$ size         <str> 'single', 'single', 'single', 'base', 'large'
$ n_dimensions <i64> 6, 1, 6, 6, 10
$ mp           <f64> -3.6154267326615752e-06, -4.75545617302231e-05, 0.213606763715463, 0.19800693036138384, 0.20576434646870045
$ mp_se        <f64> 1.0310365036180847e-06, 0.0002213728851383401, 0.00788535089399362, 0.0071598239056756335, 0.00707577557939048
$ alpha        <f64> 100000.0, 100.0, 3.16227766016838, 3.16227766016838, 10.0
$ n_cases      <i64> 1005, 1005, 1005, 1005, 1005
$ paper_approx <f64> -0.0012, 0.0042, 0.1806, 0.1473, 0.1434


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure12_managed_portfolio_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure12_managed_portfolio_update/figure12_managed_portfolio_update.csv`                                                                 |
| Content                        | `sha256:f5d8aa4487ecc5bb951583a203fb940f279067cc100992b8f9a8a3c3e2a99b0c` · 1,281 bytes · 13 rows · 10 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 10 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure12_managed_portfolio_update`



## Dataframe Manifest

| Dataframe Name                 | Figure 12 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure12_managed_portfolio_update](../juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Managed Portfolio, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the managed portfolio results (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure12_managed_portfolio_update/figure12_managed_portfolio_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure12_managed_portfolio_update](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure12_managed_portfolio_update.md)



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

