# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars_update` - Figure 10 (update): plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:10:08+00:00" title="2026-12-07 06:10 UTC">2026-12-07</time></p>
```


The values plotted in Figure 10, one row per bar, with the columns of Figure 9's dataframe plus `bar`, `spec` (`embeddings` or `plus_chars`) and `drawn`: the placebo plus the characteristics is in the table, as a check, but not drawn. Written by `src/plots/plot_figure10.py --period update` from the dataframe `return_comovement_results`.


## DataFrame Glimpse

```text
Rows: 14
Columns: 14
$ window         <str> 'update', 'update', 'update', 'update', 'update'
$ model          <str> 'placebo', 'placebo', 'beta', 'chars', 'rs_binary'
$ label          <str> 'Placebo', 'Placebo', 'Beta', 'Chars', 'RS-Binary'
$ bar            <str> 'single', 'plus_chars', 'single', 'single', 'embeddings'
$ spec           <str> 'embeddings', 'plus_chars', 'embeddings', 'embeddings', 'embeddings'
$ n_dimensions   <i64> 10, 10, 1, 6, 10
$ drawn         <bool> True, False, True, True, True
$ rc             <f64> 0.00019333995194454955, 0.04969543209986658, 0.01806175436849314, 0.0510643063249668, 0.034109505157052564
$ rc_se          <f64> 0.00031184861833547, 0.00484605495776667, 0.003426175828243892, 0.0051977329308840045, 0.003378526096623576
$ rc_se_months   <f64> 0.0003469916794887103, 0.00648482199056376, 0.005448001001536564, 0.007171643341104644, 0.005287337855942045
$ n_months       <i64> 33, 33, 33, 33, 33
$ first_quarter  <str> '2023Q2', '2023Q2', '2023Q2', '2023Q2', '2023Q2'
$ last_quarter   <str> '2025Q4', '2025Q4', '2025Q4', '2025Q4', '2025Q4'
$ paper_approx   <f64> -0.0041, null, 0.0204, 0.0531, 0.0303


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure10_return_comovement_emb_plus_chars_update/figure10_return_comovement_emb_plus_chars_update.csv`                                                                 |
| Content                        | `sha256:838f25cfc731a1b2ee83e3977651d430ccdc64fa1b3855c24f508a7fbc4cc1f2` · 2,049 bytes · 14 rows · 14 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 14 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars_update`



## Dataframe Manifest

| Dataframe Name                 | Figure 10 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure10_return_comovement_emb_plus_chars_update](../juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Return Comovement, Update                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the return comovement summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure10_return_comovement_emb_plus_chars_update/figure10_return_comovement_emb_plus_chars_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars_update](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure10_return_comovement_emb_plus_chars_update.md)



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

