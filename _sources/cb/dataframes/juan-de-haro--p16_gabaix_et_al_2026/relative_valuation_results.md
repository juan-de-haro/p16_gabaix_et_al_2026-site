# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:relative_valuation_results` - Relative valuation benchmark results


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-08T04:29:20+00:00" title="2026-12-08 04:29 UTC">2026-12-08</time></p>
```


One row per model, dimension and window of the relative valuation benchmark
(Gabaix, Koijen, Richmond and Yogo, Section 4.1): the asset embeddings of
quarter t explain the valuation residual of quarter t (log market equity net
of log book equity, eq. 13), with a ridge regression fitted on 80% of the
firms and scored on the other 20%.

- `rv`: the out-of-sample R2 of eq. (15), the mean over the quarters of the
  window; `rv_se_quarters` the SD of the quarterly RV over the square root of
  `n_quarters`.
- `window`: `replication` (quarters 2005Q1-2022Q4, Figures 5 and 6) or
  `update` (quarters 2023Q1-2025Q4, their update); `first_quarter`,
  `last_quarter`.
- `spec`: `embeddings`, or `plus_chars` (the embeddings plus the four
  characteristics, Figure 6); `n_dimensions`: 4 (base), 10 (large) or 128.
- `r2_sse`: a diagnostic with sums of squares instead of variances.

Every model is scored on the same firms and split in each quarter. The scores
of each quarter are in `_data/benchmarks/relative_valuation/results/`.

The text-based embeddings of Figure 7 (Cohere and OpenAI, reduced to 4 and 10
dimensions) are scored in the single cross section of each period, 2022Q4 and
2025Q4, with the RS variants on the same split, in
`_data/benchmarks/relative_valuation/results/text_<quarter>.parquet`
(`--text`); they are not in this summary.

Written by `src/benchmarks/relative_valuation/run_relative_valuation.py
--summary`; see `design/relative_valuation_2022_handoff.md`.



## DataFrame Glimpse

```text
Rows: 66
Columns: 14
$ model          <str> 'placebo', 'placebo', 'placebo', 'beta', 'chars'
$ label          <str> 'Placebo', 'Placebo', 'Placebo', 'Beta', 'Chars'
$ spec           <str> 'embeddings', 'embeddings', 'embeddings', 'embeddings', 'embeddings'
$ n_dimensions   <i64> 4, 10, 128, 1, 4
$ rv             <f64> -0.0013165501737659273, -0.000569575881804777, -0.0012461609652811413, 0.014408012578365634, 0.1629856792102814
$ rv_quarter_sd  <f64> 0.0037055344438793, 0.003077148258211051, 0.0036896760839727114, 0.02399300018479464, 0.06060046930802086
$ n_quarters     <i64> 72, 72, 72, 72, 72
$ r2_sse         <f64> -0.00509656184394373, -0.004343587401181305, -0.00499404959821599, 0.0106643633962368, 0.15965813461057687
$ alpha_median   <f64> 10000.0, 10000.0, 10000.0, 100.0, 46.41588833612773
$ n_test_firms   <f64> 340.6666666666667, 340.6666666666667, 340.6666666666667, 340.6666666666667, 340.6666666666667
$ rv_se_quarters <f64> 0.000436701422197896, 0.00036264540001623464, 0.00043483249655982165, 0.002827602188613063, 0.0071418337984648
$ first_quarter  <str> '2005Q1', '2005Q1', '2005Q1', '2005Q1', '2005Q1'
$ last_quarter   <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ window         <str> 'replication', 'replication', 'replication', 'replication', 'replication'


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:relative_valuation_results`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `_data/benchmarks/relative_valuation/summary/results.parquet`                                                                 |
| Content                        | `sha256:b7e5804d913182445eeaed8def045fda568d73ffdf2f8958c1c80de19fe9130b` · 11,063 bytes · 66 rows · 14 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 14 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Relative valuation benchmark results                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [relative_valuation_results](../juan-de-haro--p16_gabaix_et_al_2026/relative_valuation_results.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Benchmark, Relative Valuation, Embeddings, Figure 5, Figure 6                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Built from the preprocessed tables and the saved embeddings by src/benchmarks/relative_valuation/run_relative_valuation.py                                                   |
| Dataframe Path                 | `_data/benchmarks/relative_valuation/summary/results.parquet`                                                        |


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

