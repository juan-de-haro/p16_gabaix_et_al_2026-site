# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:managed_portfolio_results_update` - Managed portfolio benchmark results, 2025Q4


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-08T04:48:23+00:00" title="2026-12-08 04:48 UTC">2026-12-08</time></p>
```


The managed portfolio benchmark of `managed_portfolio_results`, with the same
columns, in 2025Q4, the single cross section of the update period (2023Q1-2025Q4)
instead of 2022Q4. The held-out funds are those of 2025Q4. The paired standard
errors of the differences between models are in
`_data/benchmarks/managed_portfolio/differences/2025Q4.parquet`.



## DataFrame Glimpse

```text
Rows: 21
Columns: 22
$ quarter            <datetime[ns]> 2025-12-31 00:00:00, 2025-12-31 00:00:00, 2025-12-31 00:00:00, 2025-12-31 00:00:00, 2025-12-31 00:00:00
$ model                       <str> 'placebo', 'placebo', 'beta', 'chars', 'rs_binary'
$ label                       <str> 'Placebo', 'Placebo', 'Beta', 'Chars', 'RS-Binary'
$ n_dimensions                <i64> 6, 10, 1, 6, 6
$ size                        <str> 'base', 'large', 'base', 'base', 'base'
$ alpha                       <f64> 100000.0, 3162.27766016838, 100.0, 3.16227766016838, 3.16227766016838
$ alpha_on_grid_edge         <bool> True, False, False, False, False
$ mp                          <f64> -3.6154267326615752e-06, 0.00013269596804244, -4.75545617302231e-05, 0.213606763715463, 0.19800693036138384
$ mp_se                       <f64> 1.0310365036180847e-06, 3.9048153999597765e-05, 0.0002213728851383401, 0.00788535089399362, 0.0071598239056756335
$ n_cases                     <i64> 1005, 1005, 1005, 1005, 1005
$ sum_log_p                   <f64> -7495.042565339514, -7494.020909327256, -7495.371889835957, -5894.02946961599, -6010.950461897736
$ sum_log_uniform             <f64> -7495.01546766023, -7495.01546766023, -7495.01546766023, -7495.01546766023, -7495.01546766023
$ mean_log_p                  <f64> -7.457753796357726, -7.4567372232112, -7.458081482423838, -5.86470593991641, -5.98104523571914
$ mean_log_uniform            <f64> -7.457726833492766, -7.457726833492766, -7.457726833492766, -7.457726833492766, -7.457726833492766
$ mp_eq19_printed             <f64> 0.764132406111894, 0.7638919356324523, 0.764209920283593, 0.387296776406908, 0.41481684845998
$ tau_oracle                  <f64> 148.412505216094, 0.12374416858755764, 2.5018586249151085, 0.422669558557936, 0.2659373239452775
$ mp_tau_oracle               <f64> -2.4323082659094553e-08, 0.000571588004634749, 3.5606473524074644e-05, 0.2927943823835727, 0.3509858666273886
$ mp_ols                      <f64> -0.006609874757305123, -0.00934251176140699, -0.0017029901049456786, 0.2094402727555229, 0.168729951681182
$ mp_delta_colmean            <f64> null, null, null, null, 0.2350286971236828
$ status                      <str> 'estimated', 'estimated', 'estimated', 'estimated', 'estimated'
$ embedding_sample            <str> 'none', 'none', 'none', 'none', 'train'
$ cases_sha256                <str> 'd07b98dcb9165e013533057e49a4dee3439d3a5b85b5003e40dcffca8e4da5d5', 'd07b98dcb9165e013533057e49a4dee3439d3a5b85b5003e40dcffca8e4da5d5', 'd07b98dcb9165e013533057e49a4dee3439d3a5b85b5003e40dcffca8e4da5d5', 'd07b98dcb9165e013533057e49a4dee3439d3a5b85b5003e40dcffca8e4da5d5', 'd07b98dcb9165e013533057e49a4dee3439d3a5b85b5003e40dcffca8e4da5d5'


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:managed_portfolio_results_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `_data/benchmarks/managed_portfolio/results/2025Q4.parquet`                                                                 |
| Content                        | `sha256:601def96f92da4409598fcb1c82dc20fe5956119e2e459238cf29c75a2e0ac2c` · 14,877 bytes · 21 rows · 22 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 22 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Managed portfolio benchmark results, 2025Q4                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [managed_portfolio_results_update](../juan-de-haro--p16_gabaix_et_al_2026/managed_portfolio_results_update.md)                                       |
| Sources                        | WRDS Thomson Reuters S12 mutual fund holdings, CRSP, JKP characteristics                                          |
| Providers                      | WRDS, WRDS, jkpfactors.com                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/, https://wrds-www.wharton.upenn.edu/, https://jkpfactors.com/                                   |
| Tags                           | Benchmark, Managed Portfolio, Embeddings, Figure 12, Figure 13, Update                                             |
| How is data pulled?            | Built from the preprocessed tables by src/benchmarks/managed_portfolio.py                                                   |
| Dataframe Path                 | `_data/benchmarks/managed_portfolio/results/2025Q4.parquet`                                                        |


**Linked Charts:**

- None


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

