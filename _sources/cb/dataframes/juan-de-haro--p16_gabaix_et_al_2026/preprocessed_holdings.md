# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_holdings` - Holdings, common sample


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
Rows: 67690160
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
$ portfolio_weight             <f64> 0.02425606468066569, 0.009898206700686975, 0.028684949491423042, 0.010221730797703889, 0.00557601887328061
$ ownership_share              <f64> 0.032841648191818354, 0.00542210694199846, 0.0017271717782229063, 0.00237515527525212, 0.005062758080175933
$ ownership_total_s12          <f64> 0.10112799751472105, 0.065040232649821, 0.10261179745368289, 0.136185833250634, 0.16925416730029127
$ ownership_flag              <bool> False, False, False, False, False


```

## Parts

**96 files**, 2.5 GB in all, 67,690,160 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 11.4 MB | 295,993 |
| `2002Q2.parquet` | 16.1 MB | 431,320 |
| `2002Q3.parquet` | 10.3 MB | 264,220 |
| `2002Q4.parquet` | 16.2 MB | 433,290 |
| `2003Q1.parquet` | 10.0 MB | 255,852 |
| `2003Q2.parquet` | 17.4 MB | 464,595 |
| `2003Q3.parquet` | 12.7 MB | 332,295 |
| `2003Q4.parquet` | 17.1 MB | 453,589 |
| `2004Q1.parquet` | 12.3 MB | 314,708 |
| `2004Q2.parquet` | 16.0 MB | 423,983 |
| `2004Q3.parquet` | 13.7 MB | 355,338 |
| `2004Q4.parquet` | 16.0 MB | 420,555 |
| `2005Q1.parquet` | 12.9 MB | 333,798 |
| `2005Q2.parquet` | 16.3 MB | 429,465 |
| `2005Q3.parquet` | 12.2 MB | 311,195 |
| `2005Q4.parquet` | 15.4 MB | 401,613 |
| `2006Q1.parquet` | 13.0 MB | 331,378 |
| `2006Q2.parquet` | 15.3 MB | 398,774 |
| `2006Q3.parquet` | 11.8 MB | 297,519 |
| `2006Q4.parquet` | 14.6 MB | 374,801 |
| `2007Q1.parquet` | 11.4 MB | 287,139 |
| `2007Q2.parquet` | 15.3 MB | 394,987 |
| `2007Q3.parquet` | 13.5 MB | 342,987 |
| `2007Q4.parquet` | 15.9 MB | 413,254 |
| `2008Q1.parquet` | 13.7 MB | 350,614 |
| `2008Q2.parquet` | 16.7 MB | 434,078 |
| `2008Q3.parquet` | 15.6 MB | 403,884 |
| `2008Q4.parquet` | 16.2 MB | 422,453 |
| `2009Q1.parquet` | 14.9 MB | 383,521 |
| `2009Q2.parquet` | 17.2 MB | 447,889 |
| `2009Q3.parquet` | 13.9 MB | 352,603 |
| `2009Q4.parquet` | 15.0 MB | 383,952 |
| `2010Q1.parquet` | 11.8 MB | 293,222 |
| `2010Q2.parquet` | 12.0 MB | 298,689 |
| `2010Q3.parquet` | 6.2 MB | 135,844 |
| `2010Q4.parquet` | 15.2 MB | 385,387 |
| `2011Q1.parquet` | 16.7 MB | 431,196 |
| `2011Q2.parquet` | 19.1 MB | 497,194 |
| `2011Q3.parquet` | 18.3 MB | 474,984 |
| `2011Q4.parquet` | 19.0 MB | 493,710 |
| `2012Q1.parquet` | 18.4 MB | 477,047 |
| `2012Q2.parquet` | 19.1 MB | 493,808 |
| `2012Q3.parquet` | 19.2 MB | 495,767 |
| `2012Q4.parquet` | 20.2 MB | 521,742 |
| `2013Q1.parquet` | 19.0 MB | 490,329 |
| `2013Q2.parquet` | 19.8 MB | 510,686 |
| `2013Q3.parquet` | 18.2 MB | 467,178 |
| `2013Q4.parquet` | 18.4 MB | 472,317 |
| `2014Q1.parquet` | 19.7 MB | 508,329 |
| `2014Q2.parquet` | 20.6 MB | 532,151 |

And 46 more: `assets.files("preprocessed_holdings")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_holdings`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/preprocessed/holdings/*.parquet`                                                                 |
| Content                        | `sha256:bc5e174badf7e07f9b1a54baa0ccb94f1341140dbbfea24dffc6b4d46693f38c` · 2,723,693,204 bytes · 67,690,160 rows · 14 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 13 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Holdings, common sample                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [preprocessed_holdings](../juan-de-haro--p16_gabaix_et_al_2026/preprocessed_holdings.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Holdings, Layer 3                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Built from the layer 2 tables (doit preprocess)                                                   |
| Dataframe Path                 | `./_data/preprocessed/holdings/*.parquet`                                                        |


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

