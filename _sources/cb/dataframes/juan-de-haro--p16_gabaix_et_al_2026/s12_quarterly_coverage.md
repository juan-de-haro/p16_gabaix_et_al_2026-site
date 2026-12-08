# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:s12_quarterly_coverage` - S12 coverage by quarter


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
Rows: 84
Columns: 15
$ quarter                 <str> '2005Q1', '2005Q2', '2005Q3', '2005Q4', '2006Q1'
$ name_source             <str> 'crspm.msenames', 'crspm.msenames', 'crspm.msenames', 'crspm.msenames', 'crspm.msenames'
$ selected_candidate_rows <i64> 461761, 600925, 440491, 568101, 470890
$ funds                   <i64> 5840, 7642, 5789, 8186, 6840
$ firms                   <i64> 4782, 4739, 4759, 4763, 4765
$ fund_firm_positions     <i64> 435040, 555224, 404690, 521469, 434711
$ holdings_usd            <f64> 2048632225108.31, 2197954957591.96, 1842757616784.76, 2574559083045.5, 2637266585981.83
$ candidate_match_pct     <f64> 99.49, 99.15, 99.08, 98.78, 99.35
$ checks_passed           <i64> 15, 14, 15, 15, 15
$ checks_run              <i64> 15, 15, 15, 15, 15
$ ownership_flags         <i64> 0, 1, 0, 0, 0
$ max_ownership_pct       <f64> 44.75, 273.34, 50.28, 57.29, 44.46
$ off_quarter_end_funds   <i64> 3, 4, 4, 22, 6
$ later_vintage_funds     <i64> 3389, 5164, 3815, 6086, 4376
$ status                  <str> 'passed', 'passed_with_warnings', 'passed', 'passed', 'passed'


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:s12_quarterly_coverage`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/s12_history/quarterly_coverage.csv`                                                                 |
| Content                        | `sha256:c3606b342a81fca4eeb49421ea1b18d7c25ae7fc72907bad4278b266aa4800b9` · 8,565 bytes · 84 rows · 15 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 15 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | S12 coverage by quarter                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [s12_quarterly_coverage](../juan-de-haro--p16_gabaix_et_al_2026/s12_quarterly_coverage.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Validation, S12                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Summary of the per-quarter validation reports (doit s12)                                                   |
| Dataframe Path                 | `./_output/s12_history/quarterly_coverage.csv`                                                        |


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

