# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:return_comovement_results` - Return comovement benchmark results


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-08T04:42:45+00:00" title="2026-12-08 04:42 UTC">2026-12-08</time></p>
```


One row per model, dimension and window of the return comovement benchmark
(Gabaix, Koijen, Richmond and Yogo, Section 4.2): the asset embeddings of
quarter t - 1 explain the cross section of monthly returns in quarter t, with a
ridge regression fitted on 80% of the firms and scored on the other 20%.

- `rc`: the out-of-sample R2 of eq. (17), averaged over every month of the
  window; `rc_se` its bootstrap standard error across test firms,
  `rc_se_months` the SD of the monthly R2 over the square root of `n_months`.
- `window`: `replication` (return quarters 2005Q2-2022Q4, Figure 9) or
  `update` (return quarters 2023Q2-2025Q4, its update); `first_quarter`,
  `last_quarter`.
- `spec`: `embeddings`, or `plus_chars` (a large model plus the six
  characteristics, Figure 10); `size`: `base` (6), `large` (10), `high_dim`
  (RS-L-Min, Figure 11) or `plus_chars`. A model without saved embeddings
  (RS-L and Word2Vec, until they are estimated) has no rows.
- `rc_sse`: a diagnostic with sums of squares instead of variances.

Every model is scored on the same firms and bootstrap draws. The paired
standard error of a difference between two models is in
`_data/benchmarks/return_comovement/summary/differences.parquet`.

Written by `src/benchmarks/return_comovement.py --summary`; method in
`design/04_models_and_benchmarks.md`, "Return comovement benchmark".



## DataFrame Glimpse

```text
Rows: 52
Columns: 17
$ model         <str> 'placebo', 'placebo', 'beta', 'chars', 'rs_binary'
$ label         <str> 'Placebo', 'Placebo', 'Beta', 'Chars', 'RS-Binary'
$ spec          <str> 'embeddings', 'embeddings', 'embeddings', 'embeddings', 'embeddings'
$ size          <str> 'base', 'large', 'base', 'base', 'base'
$ n_dimensions  <i64> 6, 10, 1, 6, 6
$ rc            <f64> -7.944224261559506e-05, -0.00011197509887525144, 0.024857683448479034, 0.056325015129032, 0.024674584864246812
$ rc_sse        <f64> -0.003207268906476663, -0.0032451560955195683, 0.021886130604396276, 0.053426476012991844, 0.0216182288923697
$ n_months      <i64> 213, 213, 213, 213, 213
$ rc_month_sd   <f64> 0.001285205879038647, 0.0017376203558267436, 0.039041043937091534, 0.058708953979624244, 0.02695901384938154
$ n_test_firms  <f64> 338.1267605633803, 338.1267605633803, 338.1267605633803, 338.1267605633803, 338.1267605633803
$ rc_se_months  <f64> 8.80608558121249e-05, 0.00011905978497789829, 0.0026750482525575727, 0.0040226712432622665, 0.00184720119176803
$ rc_se         <f64> 8.461826653339626e-05, 0.00010106725411217932, 0.001383188024894801, 0.00212807897588688, 0.0011574087804172768
$ alpha_median  <f64> 1000000.0, 1000000.0, 100.0, 100.0, 31.6227766016838
$ first_quarter <str> '2005Q2', '2005Q2', '2005Q2', '2005Q2', '2005Q2'
$ last_quarter  <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ n_quarters    <i64> 71, 71, 71, 71, 71
$ window        <str> 'replication', 'replication', 'replication', 'replication', 'replication'


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:return_comovement_results`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `_data/benchmarks/return_comovement/summary/results.parquet`                                                                 |
| Content                        | `sha256:c0eeb81c5da0eb9bb9a8d3bf35fcc886b25014aa790655f3a8aae26c9f008401` · 12,470 bytes · 52 rows · 17 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 17 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Return comovement benchmark results                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [return_comovement_results](../juan-de-haro--p16_gabaix_et_al_2026/return_comovement_results.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Benchmark, Return Comovement, Embeddings, Figure 9, Figure 10, Figure 11                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Built from firm_monthly, the preprocessed tables and the saved embeddings by src/benchmarks/return_comovement.py                                                   |
| Dataframe Path                 | `_data/benchmarks/return_comovement/summary/results.parquet`                                                        |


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

