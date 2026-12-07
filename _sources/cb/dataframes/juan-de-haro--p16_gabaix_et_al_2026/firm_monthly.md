# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:firm_monthly` - CRSP firm returns and market cap, monthly


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T05:49:58+00:00" title="2026-12-07 05:49 UTC">2026-12-07</time></p>
```


One row per month and firm (`permco`): `ret`, the market-cap-weighted monthly
return of the firm's common shares; `me`, its market capitalization; and
`n_securities`, `n_return_securities`, the share classes behind them. Every
month of the sample years. Built by `doit firm_monthly`
(`src/holdings_pipeline/clean_firm_monthly.py`) from the raw CRSP monthly
files; the return comovement benchmark reads it.



## DataFrame Glimpse

```text
Rows: 1149671
Columns: 6
$ month               <datetime[ns]> 2005-01-31 00:00:00, 2005-01-31 00:00:00, 2005-01-31 00:00:00, 2005-01-31 00:00:00, 2005-01-31 00:00:00
$ permco                       <i64> 5, 7, 25, 29, 33
$ ret                          <f64> -0.019355, 0.194099, -0.037066, -0.030554, -0.01414
$ me                           <f64> 64.48752, 31420.2634, 8856.26882, 38855.54424, 2697.9836
$ n_securities                 <i64> 1, 1, 1, 1, 1
$ n_return_securities          <i64> 1, 1, 1, 1, 1


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:firm_monthly`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/clean/crsp/firm_monthly.parquet`                                                                 |
| Content                        | `sha256:d45497d39d46a21d71dfc4bf12852ee2b916b43fc804c4965c3ee1aa7fef27f3` · 20,786,203 bytes · 1,149,671 rows · 6 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 5 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | CRSP firm returns and market cap, monthly                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [firm_monthly](../juan-de-haro--p16_gabaix_et_al_2026/firm_monthly.md)                                       |
| Sources                        | CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Returns, Crsp, Layer 2                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | WRDS PostgreSQL: crsp.msf_v2 (doit crsp), cleaned by doit firm_monthly                                                   |
| Data available up to (min)     | 2025-12-31 00:00:00                                                             |
| Data available up to (max)     | 2025-12-31 00:00:00                                                             |
| Dataframe Path                 | `./_data/clean/crsp/firm_monthly.parquet`                                                        |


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

