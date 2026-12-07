# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:figure03_rs_variance_explained_update` - Figure 3 (update): plotted values


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:41:50+00:00" title="2026-12-07 06:41 UTC">2026-12-07</time></p>
```


The values plotted in Figure 3: one row per number of dimensions (`dimension`), one column per RS model (`RS-Binary`, `RS-Ranks`, `RS-L-0`, `RS-L-Min`). Written by `src/plots/plot_figure3.py --period update`.


## DataFrame Glimpse

```text
Rows: 125
Columns: 9
$ dimension       <i64> 4, 5, 6, 7, 8
$ RS-Binary       <f64> 0.4722773249349785, 0.4934313545799856, 0.508585389787099, 0.518787041024583, 0.527815628926962
$ RS-Ranks        <f64> 0.4842522835608842, 0.504409259284933, 0.520886035665587, 0.5321947146919794, 0.5427591533293824
$ RS-L-0          <f64> 0.270140909396141, 0.28773285128763176, 0.30303700040650383, 0.31747790082682276, 0.3303035205150833
$ RS-L-Min        <f64> 0.671655843822189, 0.684092533634713, 0.6932643866054596, 0.7007684392538477, 0.7067563296625217
$ Paper RS-Binary <f64> 0.4298, 0.4496, 0.4605, 0.4703, 0.4792
$ Paper RS-Ranks  <f64> 0.4316, 0.4526, 0.4649, 0.476, 0.4854
$ Paper RS-L-0    <f64> 0.2315, 0.2466, 0.2595, 0.2707, 0.2805
$ Paper RS-L-Min  <f64> 0.6353, 0.6454, 0.6534, 0.6605, 0.6667


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:figure03_rs_variance_explained_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/figures/figure03_rs_variance_explained_update/figure03_rs_variance_explained_update.csv`                                                                 |
| Content                        | `sha256:fad54116cf3ac04a04e9e276e6fa08fa62ecc2be980391b4fe1fa989d6c3ea86` · 16,084 bytes · 125 rows · 9 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 5 columns documented                                             |



**Used by:** `juan-de-haro/p16_gabaix_et_al_2026:chart/figure03_rs_variance_explained_update`



## Dataframe Manifest

| Dataframe Name                 | Figure 3 (update): plotted values                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [figure03_rs_variance_explained_update](../juan-de-haro--p16_gabaix_et_al_2026/figure03_rs_variance_explained_update.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Figure, Recommender System, Update                                             |
| How is data pulled?            | Computed from the RS components tables (doit figures)                                                   |
| Dataframe Path                 | `./_output/figures/figure03_rs_variance_explained_update/figure03_rs_variance_explained_update.csv`                                                        |


**Linked Charts:**


- [juan-de-haro/p16_gabaix_et_al_2026:chart/figure03_rs_variance_explained_update](../../charts/juan-de-haro--p16_gabaix_et_al_2026.figure03_rs_variance_explained_update.md)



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

