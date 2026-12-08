# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:managed_portfolio_results` - Managed portfolio benchmark results, 2022Q4


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-08T04:45:37+00:00" title="2026-12-08 04:45 UTC">2026-12-08</time></p>
```


One row per model and dimension of the managed portfolio benchmark (Gabaix,
Koijen, Richmond and Yogo, Section 4.3): each model predicts the second largest
position of 1,067 held-out S12 funds from their other positions.

- `mp`: the score, 1 - sum ln p / sum ln(1 / C), 0 for a uniform guess and 1
  for a perfect one; `mp_se` its bootstrap standard error across test funds.
- `size`: `base` (6 dimensions), `large` (10) or `high_dim` (Figure 13);
  `status`: `estimated` or `diagnostic`. A model that could not be estimated
  (RS-L and Word2Vec, until their estimators are on this branch) has no
  rows.
- `alpha`: ridge penalty of the investor fold-in, chosen by cross-validation.
- `mp_ols`, `mp_delta_colmean`, `mp_tau_oracle`, `mp_eq19_printed`: diagnostics,
  not the paper's specification. `mp_eq19_printed` is eq. (19) as printed in
  the 2026 paper, with |A_i(k)| read as the number of context holdings: a
  convention pending clarification with the authors, so it is not the paper's
  score. `mp` uses the candidate-normalized form of the 2024 draft.

Every model is scored on the same cases and bootstrap draws. The paired standard
error of a difference between two models (much smaller than `mp_se`) is in
`_data/benchmarks/managed_portfolio/differences/2022Q4.parquet`.

Written by `src/benchmarks/managed_portfolio.py`; method in
`design/04_models_and_benchmarks.md`, "Managed portfolio benchmark".



## DataFrame Glimpse

```text
Rows: 21
Columns: 22
$ quarter            <datetime[ns]> 2022-12-31 00:00:00, 2022-12-31 00:00:00, 2022-12-31 00:00:00, 2022-12-31 00:00:00, 2022-12-31 00:00:00
$ model                       <str> 'placebo', 'placebo', 'beta', 'chars', 'rs_binary'
$ label                       <str> 'Placebo', 'Placebo', 'Beta', 'Chars', 'RS-Binary'
$ n_dimensions                <i64> 6, 10, 1, 6, 6
$ size                        <str> 'base', 'large', 'base', 'base', 'base'
$ alpha                       <f64> 100000.0, 100000.0, 31.6227766016838, 3.16227766016838, 3.16227766016838
$ alpha_on_grid_edge         <bool> True, True, False, False, False
$ mp                          <f64> -4.06874502600907e-06, -4.73739509154747e-06, 0.00466975083690524, 0.17854796260708838, 0.163937945701715
$ mp_se                       <f64> 1.06100359106488e-06, 1.357817755368207e-06, 0.0003788039720092683, 0.006828016142059584, 0.00604122032732466
$ n_cases                     <i64> 1067, 1067, 1067, 1067, 1067
$ sum_log_p                   <f64> -8078.33575860866, -8078.3411601664175, -8040.579228372354, -6635.93836771187, -6753.962509502284
$ sum_log_uniform             <f64> -8078.3028900539575, -8078.3028900539575, -8078.3028900539575, -8078.3028900539575, -8078.3028900539575
$ mean_log_p                  <f64> -7.571073813129017, -7.57107887550742, -7.535688124060313, -6.21924870450972, -6.329861770855
$ mean_log_uniform            <f64> -7.571043008485433, -7.571043008485433, -7.571043008485433, -7.571043008485433, -7.571043008485433
$ mp_eq19_printed             <f64> 0.797704951079019, 0.797706153109662, 0.7893028366621924, 0.47672238628832075, 0.5029867791513407
$ tau_oracle                  <f64> 148.4125053946299, 148.41250503558524, 0.354029401969557, 0.397087731856622, 0.29114248889807737
$ mp_tau_oracle               <f64> -2.7380298028845118e-08, -3.1862409377581e-08, 0.00788423155993334, 0.256028648904318, 0.284839181012347
$ mp_ols                      <f64> -0.00555448117036561, -0.013094162162331058, 0.00786501345888357, 0.18058020081497816, 0.1533285262405507
$ mp_delta_colmean            <f64> null, null, null, null, 0.19394341969529616
$ status                      <str> 'estimated', 'estimated', 'estimated', 'estimated', 'estimated'
$ embedding_sample            <str> 'none', 'none', 'none', 'none', 'train'
$ cases_sha256                <str> 'fcffd2cedfa211bf919612f49bd48a830083480531d70974ecaaddb481ef1ef8', 'fcffd2cedfa211bf919612f49bd48a830083480531d70974ecaaddb481ef1ef8', 'fcffd2cedfa211bf919612f49bd48a830083480531d70974ecaaddb481ef1ef8', 'fcffd2cedfa211bf919612f49bd48a830083480531d70974ecaaddb481ef1ef8', 'fcffd2cedfa211bf919612f49bd48a830083480531d70974ecaaddb481ef1ef8'


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:managed_portfolio_results`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `_data/benchmarks/managed_portfolio/results/2022Q4.parquet`                                                                 |
| Content                        | `sha256:7b0e52592dc611a94532b6756503cac1567d54bdba63208ab3a6691f8bfc74fc` · 14,872 bytes · 21 rows · 22 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 22 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Managed portfolio benchmark results, 2022Q4                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [managed_portfolio_results](../juan-de-haro--p16_gabaix_et_al_2026/managed_portfolio_results.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Benchmark, Managed Portfolio, Embeddings, Figure 12, Figure 13                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Built from the preprocessed tables by src/benchmarks/managed_portfolio.py                                                   |
| Dataframe Path                 | `_data/benchmarks/managed_portfolio/results/2022Q4.parquet`                                                        |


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

