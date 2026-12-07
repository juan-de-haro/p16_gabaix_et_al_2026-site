# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_filter_log` - Filter log, common sample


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
Rows: 768
Columns: 5
$ quarter     <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ step                 <str> '1a_firms_all', '1b_firms_drop_micro_nano', '1c_firms_drop_nonpositive_or_missing_be', '1d_firms_drop_missing_chars', '2a_holdings_clean'
$ n_obs                <i64> 5930, 2371, 2314, 1987, 370982
$ n_investors          <f64> null, null, null, null, 4322.0
$ n_firms              <i64> 5930, 2371, 2314, 1987, 5253


```

## Parts

**96 files**, 341.2 KB in all, 768 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 3.6 KB | 8 |
| `2002Q2.parquet` | 3.6 KB | 8 |
| `2002Q3.parquet` | 3.6 KB | 8 |
| `2002Q4.parquet` | 3.6 KB | 8 |
| `2003Q1.parquet` | 3.6 KB | 8 |
| `2003Q2.parquet` | 3.6 KB | 8 |
| `2003Q3.parquet` | 3.6 KB | 8 |
| `2003Q4.parquet` | 3.6 KB | 8 |
| `2004Q1.parquet` | 3.6 KB | 8 |
| `2004Q2.parquet` | 3.6 KB | 8 |
| `2004Q3.parquet` | 3.6 KB | 8 |
| `2004Q4.parquet` | 3.6 KB | 8 |
| `2005Q1.parquet` | 3.6 KB | 8 |
| `2005Q2.parquet` | 3.6 KB | 8 |
| `2005Q3.parquet` | 3.6 KB | 8 |
| `2005Q4.parquet` | 3.6 KB | 8 |
| `2006Q1.parquet` | 3.6 KB | 8 |
| `2006Q2.parquet` | 3.6 KB | 8 |
| `2006Q3.parquet` | 3.6 KB | 8 |
| `2006Q4.parquet` | 3.6 KB | 8 |
| `2007Q1.parquet` | 3.6 KB | 8 |
| `2007Q2.parquet` | 3.6 KB | 8 |
| `2007Q3.parquet` | 3.6 KB | 8 |
| `2007Q4.parquet` | 3.6 KB | 8 |
| `2008Q1.parquet` | 3.6 KB | 8 |
| `2008Q2.parquet` | 3.6 KB | 8 |
| `2008Q3.parquet` | 3.5 KB | 8 |
| `2008Q4.parquet` | 3.6 KB | 8 |
| `2009Q1.parquet` | 3.6 KB | 8 |
| `2009Q2.parquet` | 3.6 KB | 8 |
| `2009Q3.parquet` | 3.6 KB | 8 |
| `2009Q4.parquet` | 3.6 KB | 8 |
| `2010Q1.parquet` | 3.6 KB | 8 |
| `2010Q2.parquet` | 3.6 KB | 8 |
| `2010Q3.parquet` | 3.6 KB | 8 |
| `2010Q4.parquet` | 3.6 KB | 8 |
| `2011Q1.parquet` | 3.6 KB | 8 |
| `2011Q2.parquet` | 3.6 KB | 8 |
| `2011Q3.parquet` | 3.6 KB | 8 |
| `2011Q4.parquet` | 3.6 KB | 8 |
| `2012Q1.parquet` | 3.6 KB | 8 |
| `2012Q2.parquet` | 3.6 KB | 8 |
| `2012Q3.parquet` | 3.6 KB | 8 |
| `2012Q4.parquet` | 3.6 KB | 8 |
| `2013Q1.parquet` | 3.6 KB | 8 |
| `2013Q2.parquet` | 3.6 KB | 8 |
| `2013Q3.parquet` | 3.6 KB | 8 |
| `2013Q4.parquet` | 3.6 KB | 8 |
| `2014Q1.parquet` | 3.6 KB | 8 |
| `2014Q2.parquet` | 3.6 KB | 8 |

And 46 more: `assets.files("preprocessed_filter_log")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_filter_log`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/preprocessed/filter_log/*.parquet`                                                                 |
| Content                        | `sha256:8c353504da832b7d912e6a21227df04b1cde7c828e16144fd3af62ee328f1d61` · 349,430 bytes · 768 rows · 5 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 4 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Filter log, common sample                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [preprocessed_filter_log](../juan-de-haro--p16_gabaix_et_al_2026/preprocessed_filter_log.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Validation, Layer 3                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Built from the layer 2 tables (doit preprocess)                                                   |
| Dataframe Path                 | `./_data/preprocessed/filter_log/*.parquet`                                                        |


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

