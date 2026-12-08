# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:frozen_valuation_quarterly` - Quarterly valuation scores with fixed 2022Q4 embeddings


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T21:40:12+00:00" title="2026-12-07 21:40 UTC">2026-12-07</time></p>
```


Each row summarizes one evaluation quarter. Coverage is the number of eligible
firms with a saved 2022Q4 embedding divided by all eligible firms that quarter.
Score columns are fractions of held-out valuation variance explained under
equation (15). All specifications use the same firms and train/test split
within each quarter. The table contains only quarterly aggregates.



## DataFrame Glimpse

```text
Rows: 12
Columns: 18
$ quarter              <str> '2023Q1', '2023Q2', '2023Q3', '2023Q4', '2024Q1'
$ eligible_firms       <i64> 2000, 1926, 1915, 1919, 1893
$ matched_firms        <i64> 1957, 1847, 1803, 1762, 1688
$ excluded_firms       <i64> 43, 79, 112, 157, 205
$ coverage             <f64> 0.9785, 0.958982346832814, 0.941514360313316, 0.918186555497655, 0.891706286318014
$ n_train              <i64> 1565, 1477, 1442, 1409, 1350
$ n_test               <i64> 392, 370, 361, 353, 338
$ placebo              <f64> -0.000455688585241587, -0.0025125926645621632, 0.00014780546569259645, -0.000615636574008205, -0.00026166961615725626
$ beta                 <f64> 0.007233340879168493, -0.002465777937324276, 0.016035590964955215, 0.003905482906621849, 0.00217276381337883
$ characteristics      <f64> 0.1637698061292262, 0.03815308102423376, 0.10397227236247786, 0.07338082963404546, 0.1688665821062062
$ rs_binary            <f64> 0.22521222342550262, 0.22171736292362665, 0.26060742827773953, 0.2570578463995514, 0.24698401948254156
$ rs_binary_plus_chars <f64> 0.37041049266184245, 0.2706365164165355, 0.3193255531720447, 0.343034012752661, 0.370031761101933
$ rs_ranks             <f64> 0.28590643529571447, 0.239553730373464, 0.3047943863297883, 0.327983300745601, 0.35622065149895343
$ rs_ranks_plus_chars  <f64> 0.392478250903508, 0.2622265139244805, 0.35167804384399726, 0.382629193169289, 0.4432938899067317
$ rs_l_0               <f64> 0.28449700454234783, 0.25465320648384027, 0.3104259729494724, 0.321222071151847, 0.32599962327576115
$ rs_l_0_plus_chars    <f64> 0.4096549294151217, 0.2890212014564322, 0.3745404149285714, 0.3943808661658046, 0.4433685639875542
$ rs_l_min             <f64> 0.2989885848759466, 0.32580313712940534, 0.3248397011544186, 0.344815335571501, 0.3089128113454318
$ rs_l_min_plus_chars  <f64> 0.4460471690423925, 0.364027144860144, 0.383923018317386, 0.42765799357216683, 0.43376982376994333


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:frozen_valuation_quarterly`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `design/frozen_valuation_update/quarterly_results.csv`                                                                 |
| Content                        | `sha256:9da7c4b803ee6771185259ad9552d97fa4c8add5a6a81c0795ea5b4c1782473e` · 3,433 bytes · 12 rows · 18 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 18 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/frozen_valuation_update`



## Dataframe Manifest

| Dataframe Name                 | Quarterly valuation scores with fixed 2022Q4 embeddings                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [frozen_valuation_quarterly](../juan-de-haro--p16_gabaix_et_al_2026/frozen_valuation_quarterly.md)                                       |
| Sources                        | WRDS Thomson Reuters S12 mutual fund holdings, CRSP, JKP characteristics                                          |
| Tags                           | Relative Valuation, Holdings Embeddings, Post-2022 Update                                             |
| Dataframe Path                 | `design/frozen_valuation_update/quarterly_results.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/frozen_valuation_update](../../charts/juan-de-haro--p16_gabaix_et_al_2026.frozen_valuation_update.md)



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

