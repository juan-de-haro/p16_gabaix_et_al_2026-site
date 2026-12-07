# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:s12_exceptions` - S12 ownership exceptions


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T05:22:22+00:00" title="2026-12-07 05:22 UTC">2026-12-07</time></p>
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
| `s12_exceptions` | flagged firm and quarter | Firms whose total fund ownership is implausible, with the funds behind it |



## DataFrame Glimpse

```text
Rows: 16
Columns: 7
$ quarter       <str> '2005Q2', '2008Q1', '2010Q3', '2012Q1', '2012Q2'
$ exception     <str> 'ownership_above_one', 'ownership_above_one', 'ownership_above_one', 'ownership_above_one', 'ownership_above_one'
$ source        <str> 'crspm.msenames', 'crspm.msenames', 'crspm.msenames', 'crspm.msenames', 'crspm.msenames'
$ permco        <i64> 30776, 45863, 3104, 51424, 51424
$ name          <str> 'CANWEST GLOBAL COMM CORP', 'NEW GOLD INC', 'MYLAN INC', 'SUPERMEDIA INC', 'SUPERMEDIA INC'
$ ownership_pct <f64> 273.33840144, 108.6079134, 291.59620316, 199.15565062, 200.10324866
$ funds         <i64> 44, 43, 106, 32, 39


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:s12_exceptions`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/s12_history/exceptions.csv`                                                                 |
| Content                        | `sha256:916e163465fbeab95e55b89512b2054f8cb5370572c79c24a0664818556e3465` · 1,407 bytes · 16 rows · 7 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 7 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | S12 ownership exceptions                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [s12_exceptions](../juan-de-haro--p16_gabaix_et_al_2026/s12_exceptions.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Validation, S12                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Summary of the per-quarter validation reports (doit s12)                                                   |
| Dataframe Path                 | `./_output/s12_history/exceptions.csv`                                                        |


**Linked Charts:**

- None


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

