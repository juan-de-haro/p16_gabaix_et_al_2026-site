# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure09_return_comovement` - Figure 9: plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-08T04:50:32+00:00" title="2026-12-08 04:50 UTC">2026-12-08</time></p>
```


The values plotted in Figure 9, one row per bar: `model`, `label`, `size` (base, large or single), `n_dimensions`, `rc` (eq. 17), `rc_se` (bootstrap standard error across test firms), `rc_se_months`, `n_months`, `first_quarter`, `last_quarter` and `paper_approx`. Written by `src/plots/plot_figure9.py` from the dataframe `return_comovement_results`.


## DataFrame Glimpse

```text
Rows: 13
Columns: 12
$ window        <str> 'replication', 'replication', 'replication', 'replication', 'replication'
$ model         <str> 'placebo', 'beta', 'chars', 'rs_binary', 'rs_binary'
$ label         <str> 'Placebo', 'Beta', 'Chars', 'RS-Binary', 'RS-Binary'
$ size          <str> 'single', 'single', 'single', 'base', 'large'
$ n_dimensions  <i64> 6, 1, 6, 6, 10
$ rc            <f64> -7.944224261559506e-05, 0.024857683448479034, 0.056325015129032, 0.024674584864246812, 0.039530112514363364
$ rc_se         <f64> 8.461826653339626e-05, 0.001383188024894801, 0.00212807897588688, 0.0011574087804172768, 0.00149006662065307
$ rc_se_months  <f64> 8.80608558121249e-05, 0.0026750482525575727, 0.0040226712432622665, 0.00184720119176803, 0.0025400711047612375
$ n_months      <i64> 213, 213, 213, 213, 213
$ first_quarter <str> '2005Q2', '2005Q2', '2005Q2', '2005Q2', '2005Q2'
$ last_quarter  <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ paper_approx  <f64> -0.0041, 0.0204, 0.0531, 0.017, 0.0303


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure09_return_comovement`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure09_return_comovement/figure09_return_comovement.csv`                                                                 |
| Content                        | `sha256:b77264c90224f9fa75442a0935e9c9da5467550e0f7b1909bda2b1a2adecd1e9` · 1,730 bytes · 13 rows · 12 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 12 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure09_return_comovement`



## Dataframe Manifest

| Dataframe Name                 | Figure 9: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure09_return_comovement](../juan-de-haro--p16_gabaix_et_al_2026/figure09_return_comovement.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Return Comovement, Replication                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the return comovement summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure09_return_comovement/figure09_return_comovement.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure09_return_comovement](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure09_return_comovement.md)



## Pipeline Manifest

| Pipeline Name                   | P16. Asset and Investor Embeddings                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [juan-de-haro/p16_gabaix_et_al_2026](../../../index.md)              |
| Maintainer                      | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li               |
| Contributors                    | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li |
| Repository                     | https://github.com/juan-de-haro/p16_gabaix_et_al_2026                  |
| OS Compatibility                | Windows, Linux, macOS |
| Linked Dataframes               |  [juan-de-haro/p16_gabaix_et_al_2026:figure03_rs_variance_explained](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure03_rs_variance_explained.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure03_rs_variance_explained_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure03_rs_variance_explained_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure04_variance_explained_chars_text](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure04_variance_explained_chars_text_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure05_relative_valuation](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure05_relative_valuation_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure07_relative_valuation_text](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure07_relative_valuation_text_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure09_return_comovement](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure09_return_comovement.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure09_return_comovement_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure09_return_comovement_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure11_return_comovement_high_dim](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure11_return_comovement_high_dim_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure12_managed_portfolio](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure12_managed_portfolio_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:frozen_valuation_quarterly](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/frozen_valuation_quarterly.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:managed_portfolio_results](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/managed_portfolio_results.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:managed_portfolio_results_update](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/managed_portfolio_results_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:relative_valuation_results](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/relative_valuation_results.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:return_comovement_results](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/return_comovement_results.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:s12_quarterly_coverage](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/s12_quarterly_coverage.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:s12_validation_by_quarter](../../dataframes/juan-de-haro--p16_gabaix_et_al_2026/s12_validation_by_quarter.md)<br>  |


**Build Commands:**
```
doit
```

