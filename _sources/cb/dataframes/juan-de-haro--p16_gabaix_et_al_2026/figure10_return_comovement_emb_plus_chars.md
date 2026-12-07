# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars` - Figure 10: plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:09:53+00:00" title="2026-12-07 06:09 UTC">2026-12-07</time></p>
```


The values plotted in Figure 10, one row per bar, with the columns of Figure 9's dataframe plus `bar`, `spec` (`embeddings` or `plus_chars`) and `drawn`: the placebo plus the characteristics is in the table, as a check, but not drawn. Written by `src/plots/plot_figure10.py` from the dataframe `return_comovement_results`.


## DataFrame Glimpse

```text
Rows: 14
Columns: 14
$ window         <str> 'replication', 'replication', 'replication', 'replication', 'replication'
$ model          <str> 'placebo', 'placebo', 'beta', 'chars', 'rs_binary'
$ label          <str> 'Placebo', 'Placebo', 'Beta', 'Chars', 'RS-Binary'
$ bar            <str> 'single', 'plus_chars', 'single', 'single', 'embeddings'
$ spec           <str> 'embeddings', 'plus_chars', 'embeddings', 'embeddings', 'embeddings'
$ n_dimensions   <i64> 10, 10, 1, 6, 10
$ drawn         <bool> True, False, True, True, True
$ rc             <f64> -0.00011197509887525144, 0.05192774094386387, 0.024857683448479034, 0.056325015129032, 0.039530112514363364
$ rc_se          <f64> 0.00010106725411217932, 0.0020541029300252, 0.001383188024894801, 0.00212807897588688, 0.00149006662065307
$ rc_se_months   <f64> 0.00011905978497789829, 0.003979840538298036, 0.0026750482525575727, 0.0040226712432622665, 0.0025400711047612375
$ n_months       <i64> 213, 213, 213, 213, 213
$ first_quarter  <str> '2005Q2', '2005Q2', '2005Q2', '2005Q2', '2005Q2'
$ last_quarter   <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ paper_approx   <f64> -0.0041, null, 0.0204, 0.0531, 0.0303


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure10_return_comovement_emb_plus_chars/figure10_return_comovement_emb_plus_chars.csv`                                                                 |
| Content                        | `sha256:5732a2c174ae003231f9273d5ee0ca9c68c6902a7ac5e8ab89162104b3c9f13a` · 2,147 bytes · 14 rows · 14 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 14 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars`



## Dataframe Manifest

| Dataframe Name                 | Figure 10: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure10_return_comovement_emb_plus_chars](../juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Return Comovement, Replication                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the return comovement summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure10_return_comovement_emb_plus_chars/figure10_return_comovement_emb_plus_chars.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure10_return_comovement_emb_plus_chars](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure10_return_comovement_emb_plus_chars.md)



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

