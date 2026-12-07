# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_firm_names` - Firm names, common sample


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
Rows: 167417
Columns: 5
$ permco           <i64> 7, 25, 29, 33, 61
$ name             <str> 'APPLE COMPUTER INC', 'AMSOUTH BANCORPORATION', 'ANHEUSER BUSCH COS INC', 'COORS ADOLPH CO', 'WORLDCOM INC GA NEW'
$ me               <f64> 8381191950.0, 8069583340.0, 45898781400.0, 2352004200.0, 20715662620.0
$ quarter <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ permnos    <list[i64]> [14593], [62770], [59184], [59248], [11042, 89027]


```

## Parts

**96 files**, 5.8 MB in all, 167,417 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 67.6 KB | 1,923 |
| `2002Q2.parquet` | 65.8 KB | 1,865 |
| `2002Q3.parquet` | 63.8 KB | 1,805 |
| `2002Q4.parquet` | 65.8 KB | 1,875 |
| `2003Q1.parquet` | 61.8 KB | 1,747 |
| `2003Q2.parquet` | 66.2 KB | 1,884 |
| `2003Q3.parquet` | 66.3 KB | 1,889 |
| `2003Q4.parquet` | 65.7 KB | 1,867 |
| `2004Q1.parquet` | 64.7 KB | 1,839 |
| `2004Q2.parquet` | 63.7 KB | 1,805 |
| `2004Q3.parquet` | 62.5 KB | 1,764 |
| `2004Q4.parquet` | 62.6 KB | 1,764 |
| `2005Q1.parquet` | 61.1 KB | 1,718 |
| `2005Q2.parquet` | 60.8 KB | 1,711 |
| `2005Q3.parquet` | 62.1 KB | 1,751 |
| `2005Q4.parquet` | 62.5 KB | 1,758 |
| `2006Q1.parquet` | 61.3 KB | 1,720 |
| `2006Q2.parquet` | 60.6 KB | 1,697 |
| `2006Q3.parquet` | 60.4 KB | 1,695 |
| `2006Q4.parquet` | 59.8 KB | 1,672 |
| `2007Q1.parquet` | 59.0 KB | 1,649 |
| `2007Q2.parquet` | 58.8 KB | 1,642 |
| `2007Q3.parquet` | 59.3 KB | 1,657 |
| `2007Q4.parquet` | 59.8 KB | 1,676 |
| `2008Q1.parquet` | 59.9 KB | 1,673 |
| `2008Q2.parquet` | 60.4 KB | 1,694 |
| `2008Q3.parquet` | 60.5 KB | 1,698 |
| `2008Q4.parquet` | 62.9 KB | 1,778 |
| `2009Q1.parquet` | 63.3 KB | 1,788 |
| `2009Q2.parquet` | 60.7 KB | 1,704 |
| `2009Q3.parquet` | 58.8 KB | 1,643 |
| `2009Q4.parquet` | 59.8 KB | 1,673 |
| `2010Q1.parquet` | 59.2 KB | 1,654 |
| `2010Q2.parquet` | 60.4 KB | 1,695 |
| `2010Q3.parquet` | 57.8 KB | 1,614 |
| `2010Q4.parquet` | 61.4 KB | 1,722 |
| `2011Q1.parquet` | 55.0 KB | 1,523 |
| `2011Q2.parquet` | 54.5 KB | 1,507 |
| `2011Q3.parquet` | 55.1 KB | 1,529 |
| `2011Q4.parquet` | 55.1 KB | 1,532 |
| `2012Q1.parquet` | 54.4 KB | 1,508 |
| `2012Q2.parquet` | 54.9 KB | 1,524 |
| `2012Q3.parquet` | 55.0 KB | 1,524 |
| `2012Q4.parquet` | 54.6 KB | 1,509 |
| `2013Q1.parquet` | 55.5 KB | 1,537 |
| `2013Q2.parquet` | 55.7 KB | 1,546 |
| `2013Q3.parquet` | 56.1 KB | 1,556 |
| `2013Q4.parquet` | 56.7 KB | 1,570 |
| `2014Q1.parquet` | 56.0 KB | 1,549 |
| `2014Q2.parquet` | 56.6 KB | 1,569 |

And 46 more: `assets.files("preprocessed_firm_names")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_firm_names`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/preprocessed/firm_names/*.parquet`                                                                 |
| Content                        | `sha256:5870bd086b505ba635672993a6d7f1543b1be10bd77049e9b23325767c27bb09` · 6,116,209 bytes · 167,417 rows · 5 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 4 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Firm names, common sample                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [preprocessed_firm_names](../juan-de-haro--p16_gabaix_et_al_2026/preprocessed_firm_names.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Firm Names, Layer 3                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Built from the layer 2 tables (doit preprocess)                                                   |
| Dataframe Path                 | `./_data/preprocessed/firm_names/*.parquet`                                                        |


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

