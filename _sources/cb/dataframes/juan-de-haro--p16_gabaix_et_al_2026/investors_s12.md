# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:investors_s12` - S12 funds, clean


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
Rows: 1010405
Columns: 12
$ quarter       <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ investor_id            <str> 's12_1000', 's12_1002', 's12_1008', 's12_101', 's12_10132'
$ n_holdings             <i64> 84, 57, 81, 33, 2
$ aum                    <f64> 11666020888.87, 4980472.5, 177878510.0, 425167419.62, 408809.25
$ source_id              <i64> 1000, 1002, 1008, 101, 10132
$ name                   <str> 'LORD ABBETT AFFILIATED F', 'FMI WINSLOW GROWTH FUND', 'FRANKLIN STRAT BLUE CHIP', 'INVESCO ADV GBL HEALTH S', 'NATIONAL BK EUROPEAN EQU'
$ country                <str> 'UNITED STATES', 'UNITED STATES', 'UNITED STATES', 'UNITED STATES', 'CANADA'
$ ioc                    <f64> 4.0, 3.0, 3.0, 3.0, null
$ rdate         <datetime[ms]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ fdate         <datetime[ms]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-09-30 00:00:00
$ source                 <str> 's12', 's12', 's12', 's12', 's12'
$ investor_type          <str> 'mutual_fund', 'mutual_fund', 'mutual_fund', 'mutual_fund', 'mutual_fund'


```

## Parts

**96 files**, 38.2 MB in all, 1,010,405 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1/investors_s12.parquet` | 166.3 KB | 4,322 |
| `2002Q2/investors_s12.parquet` | 267.6 KB | 7,076 |
| `2002Q3/investors_s12.parquet` | 170.6 KB | 4,422 |
| `2002Q4/investors_s12.parquet` | 314.6 KB | 8,266 |
| `2003Q1/investors_s12.parquet` | 155.0 KB | 4,068 |
| `2003Q2/investors_s12.parquet` | 278.4 KB | 7,389 |
| `2003Q3/investors_s12.parquet` | 183.9 KB | 4,813 |
| `2003Q4/investors_s12.parquet` | 324.3 KB | 8,510 |
| `2004Q1/investors_s12.parquet` | 164.8 KB | 4,292 |
| `2004Q2/investors_s12.parquet` | 295.6 KB | 7,849 |
| `2004Q3/investors_s12.parquet` | 246.5 KB | 6,505 |
| `2004Q4/investors_s12.parquet` | 328.3 KB | 8,554 |
| `2005Q1/investors_s12.parquet` | 224.3 KB | 5,840 |
| `2005Q2/investors_s12.parquet` | 290.5 KB | 7,642 |
| `2005Q3/investors_s12.parquet` | 223.2 KB | 5,789 |
| `2005Q4/investors_s12.parquet` | 311.3 KB | 8,186 |
| `2006Q1/investors_s12.parquet` | 260.5 KB | 6,840 |
| `2006Q2/investors_s12.parquet` | 339.9 KB | 8,887 |
| `2006Q3/investors_s12.parquet` | 257.3 KB | 6,731 |
| `2006Q4/investors_s12.parquet` | 341.0 KB | 8,845 |
| `2007Q1/investors_s12.parquet` | 255.0 KB | 6,685 |
| `2007Q2/investors_s12.parquet` | 350.7 KB | 9,120 |
| `2007Q3/investors_s12.parquet` | 260.0 KB | 6,793 |
| `2007Q4/investors_s12.parquet` | 348.9 KB | 8,985 |
| `2008Q1/investors_s12.parquet` | 233.8 KB | 6,049 |
| `2008Q2/investors_s12.parquet` | 333.7 KB | 8,619 |
| `2008Q3/investors_s12.parquet` | 248.0 KB | 6,435 |
| `2008Q4/investors_s12.parquet` | 283.2 KB | 7,384 |
| `2009Q1/investors_s12.parquet` | 187.5 KB | 4,878 |
| `2009Q2/investors_s12.parquet` | 284.1 KB | 7,404 |
| `2009Q3/investors_s12.parquet` | 180.4 KB | 4,661 |
| `2009Q4/investors_s12.parquet` | 273.6 KB | 7,100 |
| `2010Q1/investors_s12.parquet` | 200.0 KB | 5,130 |
| `2010Q2/investors_s12.parquet` | 208.5 KB | 5,341 |
| `2010Q3/investors_s12.parquet` | 80.3 KB | 1,974 |
| `2010Q4/investors_s12.parquet` | 212.6 KB | 5,512 |
| `2011Q1/investors_s12.parquet` | 298.8 KB | 7,833 |
| `2011Q2/investors_s12.parquet` | 360.5 KB | 9,345 |
| `2011Q3/investors_s12.parquet` | 323.3 KB | 8,377 |
| `2011Q4/investors_s12.parquet` | 341.5 KB | 8,803 |
| `2012Q1/investors_s12.parquet` | 274.4 KB | 7,158 |
| `2012Q2/investors_s12.parquet` | 308.2 KB | 8,027 |
| `2012Q3/investors_s12.parquet` | 282.0 KB | 7,333 |
| `2012Q4/investors_s12.parquet` | 349.7 KB | 8,903 |
| `2013Q1/investors_s12.parquet` | 324.2 KB | 8,332 |
| `2013Q2/investors_s12.parquet` | 343.5 KB | 8,810 |
| `2013Q3/investors_s12.parquet` | 311.3 KB | 8,050 |
| `2013Q4/investors_s12.parquet` | 352.4 KB | 9,013 |
| `2014Q1/investors_s12.parquet` | 342.2 KB | 8,732 |
| `2014Q2/investors_s12.parquet` | 361.5 KB | 9,269 |

And 46 more: `assets.files("investors_s12")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:investors_s12`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/clean/s12/*/investors_s12.parquet`                                                                 |
| Content                        | `sha256:a6c7f166d5de4766b0969783cc1d291926045aa4551540debb394aad07f4c50f` · 40,023,256 bytes · 1,010,405 rows · 12 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 11 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | S12 funds, clean                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [investors_s12](../juan-de-haro--p16_gabaix_et_al_2026/investors_s12.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Investors, S12, Layer 2                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | WRDS PostgreSQL: tfn.s12, tfn.s12type1 and CRSP (doit s12)                                                   |
| Dataframe Path                 | `./_data/clean/s12/*/investors_s12.parquet`                                                        |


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

