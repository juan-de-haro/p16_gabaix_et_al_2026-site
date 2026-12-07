# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:holdings_s12` - S12 fund holdings, clean


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T04:36:46+00:00" title="2026-12-07 04:36 UTC">2026-12-07</time></p>
```


Layer 2 of the pipeline (`design/02_data_processing.md`): the clean S12 mutual
fund holdings, one folder per quarter of the sample,
`_data/clean/s12/YYYYQn/`. Built by `doit s12` (`src/holdings_pipeline/clean_s12.py`),
which validates each quarter and writes its report to
`_output/s12/YYYYQn/quality_report.html`.

Firms are CRSP `permco`s (the stocks of a firm are summed). Investors are S12
funds, `investor_id = "s12_<fundno>"`. Every file has a `quarter` column, so the
quarters read as one table.

### `holdings_s12`: one row per quarter × fund × firm

| Column | Description |
|---|---|
| `quarter` | Quarter-end date |
| `investor_id` | Fund, `s12_<fundno>` |
| `permco` | Firm (CRSP) |
| `shares` | Shares held, split-adjusted to the quarter end |
| `dollar_holding` | Value of the position at quarter-end prices, USD |
| `n_share_classes` | Stocks of the firm combined in the position |
| `rdate`, `fdate` | Report date and file date of the S12 filing |
| `me` | Market cap of the firm, USD (CRSP) |
| `log_h` | `log(dollar_holding)` |
| `portfolio_weight` | `dollar_holding` / the fund's total |
| `ownership_share` | `dollar_holding` / `me` |
| `ownership_total_s12`, `ownership_flag` | Audit: total S12 ownership of the firm, and a flag when it is implausible (above one) |

### `investors_s12`: one row per quarter × fund

`quarter`, `investor_id`, `source` (`s12`), `source_id` (`fundno`), `name`,
`country`, `ioc` (S12 investment objective code), `investor_type`, `rdate`,
`fdate`, `n_holdings` (firms held) and `aum` (total portfolio value, USD).

The S12 data are licensed through WRDS: research by subscribers only, do not
redistribute.



## DataFrame Glimpse

```text
Rows: 84944987
Columns: 14
$ quarter             <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ investor_id                  <str> 's12_1000', 's12_1000', 's12_1000', 's12_1000', 's12_1000'
$ permco                       <i64> 7, 61, 137, 606, 900
$ shares                       <f64> 11628735.0, 16665065.0, 4512200.0, 2776300.0, 865600.0
$ dollar_holding               <f64> 275252157.45, 112322538.1, 325510108.0, 115993814.0, 63275360.0
$ n_share_classes              <i64> 1, 1, 1, 1, 1
$ rdate               <datetime[ms]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ fdate               <datetime[ms]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ me                           <f64> 8381191950.0, 20715662620.0, 188464235060.0, 48836307760.0, 12498199400.0
$ log_h                        <f64> 19.433198171683486, 18.536885095030627, 19.60090407289418, 18.569047420062464, 17.963006553830088
$ portfolio_weight             <f64> 0.023594348070523786, 0.009628179065508245, 0.027902410864920863, 0.00994287727623257, 0.00542390251164114
$ ownership_share              <f64> 0.032841648191818354, 0.00542210694199846, 0.0017271717782229063, 0.00237515527525212, 0.005062758080175933
$ ownership_total_s12          <f64> 0.10112799751472105, 0.065040232649821, 0.10261179745368289, 0.136185833250634, 0.16925416730029127
$ ownership_flag              <bool> False, False, False, False, False


```

## Parts

**96 files**, 3.2 GB in all, 84,944,987 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1/holdings_s12.parquet` | 14.3 MB | 370,982 |
| `2002Q2/holdings_s12.parquet` | 20.5 MB | 545,874 |
| `2002Q3/holdings_s12.parquet` | 12.8 MB | 327,663 |
| `2002Q4/holdings_s12.parquet` | 20.7 MB | 549,463 |
| `2003Q1/holdings_s12.parquet` | 12.2 MB | 310,344 |
| `2003Q2/holdings_s12.parquet` | 21.9 MB | 579,552 |
| `2003Q3/holdings_s12.parquet` | 15.9 MB | 413,204 |
| `2003Q4/holdings_s12.parquet` | 21.7 MB | 573,514 |
| `2004Q1/holdings_s12.parquet` | 15.4 MB | 394,865 |
| `2004Q2/holdings_s12.parquet` | 21.0 MB | 555,316 |
| `2004Q3/holdings_s12.parquet` | 17.8 MB | 461,931 |
| `2004Q4/holdings_s12.parquet` | 20.8 MB | 544,783 |
| `2005Q1/holdings_s12.parquet` | 16.9 MB | 435,040 |
| `2005Q2/holdings_s12.parquet` | 21.2 MB | 555,224 |
| `2005Q3/holdings_s12.parquet` | 15.9 MB | 404,690 |
| `2005Q4/holdings_s12.parquet` | 20.1 MB | 521,469 |
| `2006Q1/holdings_s12.parquet` | 17.0 MB | 434,711 |
| `2006Q2/holdings_s12.parquet` | 20.6 MB | 533,746 |
| `2006Q3/holdings_s12.parquet` | 15.7 MB | 395,946 |
| `2006Q4/holdings_s12.parquet` | 19.8 MB | 509,896 |
| `2007Q1/holdings_s12.parquet` | 15.1 MB | 381,465 |
| `2007Q2/holdings_s12.parquet` | 20.7 MB | 535,053 |
| `2007Q3/holdings_s12.parquet` | 18.1 MB | 463,071 |
| `2007Q4/holdings_s12.parquet` | 21.2 MB | 548,866 |
| `2008Q1/holdings_s12.parquet` | 18.1 MB | 461,929 |
| `2008Q2/holdings_s12.parquet` | 22.4 MB | 582,633 |
| `2008Q3/holdings_s12.parquet` | 20.6 MB | 532,915 |
| `2008Q4/holdings_s12.parquet` | 20.7 MB | 535,481 |
| `2009Q1/holdings_s12.parquet` | 18.8 MB | 482,772 |
| `2009Q2/holdings_s12.parquet` | 22.5 MB | 581,864 |
| `2009Q3/holdings_s12.parquet` | 18.2 MB | 463,351 |
| `2009Q4/holdings_s12.parquet` | 19.3 MB | 492,335 |
| `2010Q1/holdings_s12.parquet` | 15.6 MB | 390,817 |
| `2010Q2/holdings_s12.parquet` | 15.4 MB | 391,498 |
| `2010Q3/holdings_s12.parquet` | 7.7 MB | 174,395 |
| `2010Q4/holdings_s12.parquet` | 19.1 MB | 485,755 |
| `2011Q1/holdings_s12.parquet` | 21.2 MB | 545,581 |
| `2011Q2/holdings_s12.parquet` | 24.0 MB | 623,237 |
| `2011Q3/holdings_s12.parquet` | 23.0 MB | 593,932 |
| `2011Q4/holdings_s12.parquet` | 23.9 MB | 618,480 |
| `2012Q1/holdings_s12.parquet` | 22.9 MB | 593,054 |
| `2012Q2/holdings_s12.parquet` | 24.0 MB | 619,949 |
| `2012Q3/holdings_s12.parquet` | 23.9 MB | 616,054 |
| `2012Q4/holdings_s12.parquet` | 25.4 MB | 655,445 |
| `2013Q1/holdings_s12.parquet` | 24.1 MB | 620,467 |
| `2013Q2/holdings_s12.parquet` | 25.3 MB | 653,085 |
| `2013Q3/holdings_s12.parquet` | 23.5 MB | 604,950 |
| `2013Q4/holdings_s12.parquet` | 23.6 MB | 605,795 |
| `2014Q1/holdings_s12.parquet` | 25.5 MB | 656,346 |
| `2014Q2/holdings_s12.parquet` | 26.5 MB | 689,802 |

And 46 more: `assets.files("holdings_s12")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:holdings_s12`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/clean/s12/*/holdings_s12.parquet`                                                                 |
| Content                        | `sha256:e12d32b052c73d3b004c6c9eee5eea1987014e63386c21dfbb932f46ce9cefbd` · 3,444,874,168 bytes · 84,944,987 rows · 14 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 13 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | S12 fund holdings, clean                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [holdings_s12](../juan-de-haro--p16_gabaix_et_al_2026/holdings_s12.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Holdings, S12, Layer 2                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | WRDS PostgreSQL: tfn.s12, tfn.s12type1 and CRSP (doit s12)                                                   |
| Dataframe Path                 | `./_data/clean/s12/*/holdings_s12.parquet`                                                        |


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

