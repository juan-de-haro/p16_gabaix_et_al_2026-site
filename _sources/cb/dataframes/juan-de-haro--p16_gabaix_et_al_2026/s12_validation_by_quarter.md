# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:s12_validation_by_quarter` - S12 validation checks by quarter


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T22:46:11+00:00" title="2026-12-07 22:46 UTC">2026-12-07</time></p>
```


The validation of the clean S12 sample, across quarters. Written by `doit s12`
(`summarize` in `src/holdings_pipeline/s12_history.py`) from the validation
report of each quarter (`_output/s12/YYYYQn/validation.json`) and the clean
holdings, to `_output/s12_history/`. `doit s12` fails if a quarter does not
reconcile.

| Dataframe | One row per | What it says |
|---|---|---|
| `s12_quarterly_coverage` | quarter | Funds, firms and positions kept, dollar holdings, the share of candidate rows matched to CRSP, checks passed, and ownership flags |
| `s12_validation_by_quarter` | check | Whether each validation check passed, one column per quarter |
| `s12_exceptions` | flagged firm and quarter | Company identifier, total ownership and count of funds for each exception. This table stays in the internal catalog |



## DataFrame Glimpse

```text
Rows: 15
Columns: 85
$ check  <str> 'nonempty', 'unique_fund_firm', 'unique_fund_security', 'positive_finite_values', 'portfolio_weights_sum_to_one'
$ 2005Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2005Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2005Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2005Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2006Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2006Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2006Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2006Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2007Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2007Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2007Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2007Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2008Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2008Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2008Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2008Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2009Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2009Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2009Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2009Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2010Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2010Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2010Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2010Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2011Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2011Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2011Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2011Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2012Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2012Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2012Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2012Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2013Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2013Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2013Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2013Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2014Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2014Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2014Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2014Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2015Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2015Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2015Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2015Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2016Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2016Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2016Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2016Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2017Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2017Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2017Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2017Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2018Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2018Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2018Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2018Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2019Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2019Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2019Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2019Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2020Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2020Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2020Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2020Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2021Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2021Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2021Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2021Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2022Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2022Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2022Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2022Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2023Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2023Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2023Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2023Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2024Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2024Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2024Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2024Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2025Q1 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2025Q2 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2025Q3 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'
$ 2025Q4 <str> 'Pass', 'Pass', 'Pass', 'Pass', 'Pass'


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:s12_validation_by_quarter`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/s12_history/validation_by_quarter.csv`                                                                 |
| Content                        | `sha256:82e80515995976a205f71f57fef17ebd6b7a4136247d9ad7580c26852ec85909` · 7,266 bytes · 15 rows · 85 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 85 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | S12 validation checks by quarter                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [s12_validation_by_quarter](../juan-de-haro--p16_gabaix_et_al_2026/s12_validation_by_quarter.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Validation, S12                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Summary of the per-quarter validation reports (doit s12)                                                   |
| Dataframe Path                 | `./_output/s12_history/validation_by_quarter.csv`                                                        |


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

