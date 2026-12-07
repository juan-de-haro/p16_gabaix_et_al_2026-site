# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars` - Figure 6: plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:09:49+00:00" title="2026-12-07 06:09 UTC">2026-12-07</time></p>
```


The values plotted in Figure 6, one row per bar, with the columns of Figure 5's dataframe; `spec` is `embeddings` or `plus_chars` (the embeddings and the four characteristics in one ridge regression). Written by `src/plots/plot_figure6.py` from the dataframe `relative_valuation_results`.


## DataFrame Glimpse

```text
Rows: 13
Columns: 12
$ window         <str> 'replication', 'replication', 'replication', 'replication', 'replication'
$ model          <str> 'placebo', 'beta', 'chars', 'rs_binary', 'rs_binary'
$ label          <str> 'Placebo', 'Beta', 'Chars', 'RS-Binary', 'RS-Binary'
$ bar            <str> 'single', 'single', 'single', 'embeddings', 'plus_chars'
$ spec           <str> 'embeddings', 'embeddings', 'embeddings', 'embeddings', 'plus_chars'
$ n_dimensions   <i64> 10, 1, 4, 10, 10
$ rv             <f64> -0.000569575881804777, 0.014408012578365634, 0.1629856792102814, 0.574889490204443, 0.614503141119267
$ rv_se_quarters <f64> 0.00036264540001623464, 0.002827602188613063, 0.0071418337984648, 0.01072723643696741, 0.0096720856508798
$ n_quarters     <i64> 72, 72, 72, 72, 72
$ first_quarter  <str> '2005Q1', '2005Q1', '2005Q1', '2005Q1', '2005Q1'
$ last_quarter   <str> '2022Q4', '2022Q4', '2022Q4', '2022Q4', '2022Q4'
$ paper_approx   <f64> -0.0053, 0.0112, 0.1549, 0.6278, 0.6585


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure06_relative_valuation_emb_plus_chars/figure06_relative_valuation_emb_plus_chars.csv`                                                                 |
| Content                        | `sha256:08d9daa2a7c67096bcbd5b7fd9ae9daf1adcc1cc2cf0e938cc532601e787515a` · 1,610 bytes · 13 rows · 12 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 12 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure06_relative_valuation_emb_plus_chars`



## Dataframe Manifest

| Dataframe Name                 | Figure 6: plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure06_relative_valuation_emb_plus_chars](../juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Benchmark, Relative Valuation, Replication                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Computed from the relative valuation summary (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure06_relative_valuation_emb_plus_chars/figure06_relative_valuation_emb_plus_chars.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure06_relative_valuation_emb_plus_chars](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure06_relative_valuation_emb_plus_chars.md)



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

