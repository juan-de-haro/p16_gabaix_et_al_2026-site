# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_investors` - Investors, common sample


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T05:24:52+00:00" title="2026-12-07 05:24 UTC">2026-12-07</time></p>
```


Layer 3 of the pipeline (`design/03_preprocessing.md`): the common sample that
**every** model and benchmark of the paper reads. Built by `doit preprocess`
(`src/holdings_pipeline/preprocess.py`) one quarter at a time, as
`_data/preprocessed/<table>/YYYYQn.parquet`. Every file has a `quarter` column
(quarter-end date), so the quarters read as one table.

Within a quarter, all six tables have exactly the same firms (`permco`) and
investors (`investor_id`). The filters follow Appendix D.1.2 and D.1.3 of
Gabaix, Koijen, Richmond and Yogo, in this order (the `step` of `filter_log`):

| Step | Filter |
|---|---|
| `1a_firms_all` | All JKP firms of the quarter |
| `1b_firms_drop_micro_nano` | Keep firms with a stock that is small cap or larger |
| `1c_firms_drop_nonpositive_or_missing_be` | Keep firms with positive book equity |
| `1d_firms_drop_missing_chars` | Keep firms with none of the eight characteristics missing |
| `2a_holdings_clean` | The clean holdings |
| `2b_holdings_in_firm_universe` | Keep holdings in the firms of step 1 |
| `2c_holdings_drop_concentrated` | Drop investors whose largest position is more than 75% of their portfolio |
| `2d_holdings_min_degree` | Keep investors with at least 20 firms and firms with at least 20 investors, until nothing changes |

Then `portfolio_weight` is recomputed on the remaining portfolio, so it sums to
one for each investor.

| Table | One row per | Columns |
|---|---|---|
| `holdings` | investor × firm | As `holdings_s12`, with `portfolio_weight` recomputed |
| `investors` | investor | As `investors_s12`, with `n_holdings` and `aum` recomputed |
| `firm_quarterly` | firm | As `firm_quarterly_jkp`, not winsorized |
| `firm_quarterly_jkp_full` | firm | As `firm_quarterly_jkp_full`, not winsorized |
| `firm_names` | firm | `permco`, `name` (CRSP company name), `me` (CRSP market cap, USD), `quarter`, `permnos` |
| `filter_log` | filter step | `quarter`, `step`, `n_obs`, `n_investors`, `n_firms` |

Derived from S12, CRSP and JKP data licensed through WRDS: research by
subscribers only, do not redistribute.



## DataFrame Glimpse

```text
Rows: 555576
Columns: 12
$ quarter       <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ investor_id            <str> 's12_1000', 's12_1002', 's12_1008', 's12_101', 's12_1018'
$ n_holdings             <i64> 82, 53, 75, 27, 91
$ aum                    <f64> 11347766468.87, 4796522.5, 167049340.0, 394972186.56, 179214208.73
$ source_id              <i64> 1000, 1002, 1008, 101, 1018
$ name                   <str> 'LORD ABBETT AFFILIATED F', 'FMI WINSLOW GROWTH FUND', 'FRANKLIN STRAT BLUE CHIP', 'INVESCO ADV GBL HEALTH S', 'STRONG ADVR US VALUE FUN'
$ country                <str> 'UNITED STATES', 'UNITED STATES', 'UNITED STATES', 'UNITED STATES', 'UNITED STATES'
$ ioc                    <f64> 4.0, 3.0, 3.0, 3.0, 4.0
$ rdate         <datetime[ms]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ fdate         <datetime[ms]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ source                 <str> 's12', 's12', 's12', 's12', 's12'
$ investor_type          <str> 'mutual_fund', 'mutual_fund', 'mutual_fund', 'mutual_fund', 'mutual_fund'


```

## Parts

**96 files**, 21.0 MB in all, 555,576 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 118.8 KB | 3,068 |
| `2002Q2.parquet` | 177.7 KB | 4,638 |
| `2002Q3.parquet` | 119.3 KB | 3,050 |
| `2002Q4.parquet` | 181.6 KB | 4,708 |
| `2003Q1.parquet` | 115.6 KB | 2,984 |
| `2003Q2.parquet` | 185.7 KB | 4,892 |
| `2003Q3.parquet` | 131.5 KB | 3,420 |
| `2003Q4.parquet` | 192.3 KB | 5,022 |
| `2004Q1.parquet` | 120.7 KB | 3,120 |
| `2004Q2.parquet` | 174.7 KB | 4,539 |
| `2004Q3.parquet` | 144.3 KB | 3,743 |
| `2004Q4.parquet` | 181.2 KB | 4,679 |
| `2005Q1.parquet` | 135.5 KB | 3,491 |
| `2005Q2.parquet` | 171.8 KB | 4,453 |
| `2005Q3.parquet` | 130.0 KB | 3,322 |
| `2005Q4.parquet` | 167.0 KB | 4,304 |
| `2006Q1.parquet` | 132.2 KB | 3,382 |
| `2006Q2.parquet` | 160.8 KB | 4,127 |
| `2006Q3.parquet` | 120.2 KB | 3,041 |
| `2006Q4.parquet` | 150.4 KB | 3,860 |
| `2007Q1.parquet` | 115.3 KB | 2,913 |
| `2007Q2.parquet` | 149.9 KB | 3,850 |
| `2007Q3.parquet` | 124.5 KB | 3,169 |
| `2007Q4.parquet` | 158.6 KB | 4,070 |
| `2008Q1.parquet` | 123.6 KB | 3,161 |
| `2008Q2.parquet` | 156.3 KB | 4,072 |
| `2008Q3.parquet` | 137.2 KB | 3,550 |
| `2008Q4.parquet` | 149.6 KB | 3,895 |
| `2009Q1.parquet` | 126.8 KB | 3,276 |
| `2009Q2.parquet` | 148.1 KB | 3,865 |
| `2009Q3.parquet` | 116.8 KB | 2,984 |
| `2009Q4.parquet` | 139.9 KB | 3,587 |
| `2010Q1.parquet` | 104.0 KB | 2,597 |
| `2010Q2.parquet` | 105.9 KB | 2,673 |
| `2010Q3.parquet` | 52.6 KB | 1,226 |
| `2010Q4.parquet` | 129.1 KB | 3,329 |
| `2011Q1.parquet` | 152.3 KB | 3,992 |
| `2011Q2.parquet` | 180.6 KB | 4,712 |
| `2011Q3.parquet` | 165.5 KB | 4,329 |
| `2011Q4.parquet` | 174.0 KB | 4,523 |
| `2012Q1.parquet` | 164.4 KB | 4,277 |
| `2012Q2.parquet` | 181.6 KB | 4,710 |
| `2012Q3.parquet` | 172.7 KB | 4,460 |
| `2012Q4.parquet` | 188.8 KB | 4,836 |
| `2013Q1.parquet` | 173.0 KB | 4,468 |
| `2013Q2.parquet` | 181.7 KB | 4,692 |
| `2013Q3.parquet` | 167.6 KB | 4,275 |
| `2013Q4.parquet` | 179.5 KB | 4,589 |
| `2014Q1.parquet` | 179.0 KB | 4,587 |
| `2014Q2.parquet` | 186.6 KB | 4,813 |

And 46 more: `assets.files("preprocessed_investors")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_investors`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/preprocessed/investors/*.parquet`                                                                 |
| Content                        | `sha256:228fbc8e2f850cae1c6bb7410af90bd0d6c6e8941a1ab6ae5811d5a0fd81c136` · 22,040,015 bytes · 555,576 rows · 12 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 11 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Investors, common sample                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [preprocessed_investors](../juan-de-haro--p16_gabaix_et_al_2026/preprocessed_investors.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Investors, Layer 3                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Built from the layer 2 tables (doit preprocess)                                                   |
| Dataframe Path                 | `./_data/preprocessed/investors/*.parquet`                                                        |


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

