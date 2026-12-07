# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_firm_quarterly` - Firm characteristics, common sample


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
Columns: 13
$ quarter   <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ permco             <i64> 7, 25, 29, 33, 61
$ me                 <f64> 8381.19195, 8069.58334, 45898.7814, 2352.0042, 20715.66262
$ log_me             <f64> 9.03374542083151, 8.99585712919998, 10.7341938466766, 7.76302309473121, 9.93864534144862
$ be                 <f64> 4186.0, 2970.662, 5668.4, 1046.951, 61217.0
$ log_be             <f64> 8.339500903005945, 7.996540102582102, 8.64266216995072, 6.95363740939332, 11.022180207705091
$ log_be_me          <f64> -0.6942445178255614, -0.999317026617877, -2.09153167672588, -0.8093856853378885, 1.0835348662564677
$ at_gr1             <f64> -0.1149492870792298, -0.02870607633051125, 0.0631561189199965, 0.03163756120014027, -0.07264773307438954
$ gp_at              <f64> 0.2220561368543431, 0.04943385965249268, 0.41378937270543764, 0.605868143978317, 0.15752427112284986
$ ret_12_1           <f64> -0.0167641850880239, 0.3038560678577438, 0.1252555627685206, -0.06080520653624277, -0.58130677905735
$ div_at             <f64> 0.0, 0.00789041436175046, 0.04358676601054507, 0.01726310146093017, 0.0
$ beta_60m           <f64> 1.581503759642298, 0.4367854809200923, -0.014642443306267851, 0.03714827339808044, 1.4246769054921709
$ size_grp           <str> 'mega', 'mega', 'mega', 'large', 'mega'


```

## Parts

**96 files**, 15.7 MB in all, 167,417 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 182.9 KB | 1,923 |
| `2002Q2.parquet` | 178.0 KB | 1,865 |
| `2002Q3.parquet` | 172.2 KB | 1,805 |
| `2002Q4.parquet` | 178.9 KB | 1,875 |
| `2003Q1.parquet` | 166.7 KB | 1,747 |
| `2003Q2.parquet` | 179.3 KB | 1,884 |
| `2003Q3.parquet` | 179.4 KB | 1,889 |
| `2003Q4.parquet` | 177.4 KB | 1,867 |
| `2004Q1.parquet` | 175.0 KB | 1,839 |
| `2004Q2.parquet` | 172.4 KB | 1,805 |
| `2004Q3.parquet` | 169.0 KB | 1,764 |
| `2004Q4.parquet` | 168.9 KB | 1,764 |
| `2005Q1.parquet` | 165.0 KB | 1,718 |
| `2005Q2.parquet` | 164.5 KB | 1,711 |
| `2005Q3.parquet` | 168.2 KB | 1,751 |
| `2005Q4.parquet` | 169.0 KB | 1,758 |
| `2006Q1.parquet` | 165.5 KB | 1,720 |
| `2006Q2.parquet` | 163.7 KB | 1,697 |
| `2006Q3.parquet` | 163.4 KB | 1,695 |
| `2006Q4.parquet` | 161.1 KB | 1,672 |
| `2007Q1.parquet` | 159.1 KB | 1,649 |
| `2007Q2.parquet` | 158.4 KB | 1,642 |
| `2007Q3.parquet` | 159.6 KB | 1,657 |
| `2007Q4.parquet` | 161.3 KB | 1,676 |
| `2008Q1.parquet` | 161.1 KB | 1,673 |
| `2008Q2.parquet` | 162.7 KB | 1,694 |
| `2008Q3.parquet` | 163.4 KB | 1,698 |
| `2008Q4.parquet` | 170.8 KB | 1,778 |
| `2009Q1.parquet` | 171.1 KB | 1,788 |
| `2009Q2.parquet` | 163.5 KB | 1,704 |
| `2009Q3.parquet` | 157.8 KB | 1,643 |
| `2009Q4.parquet` | 160.6 KB | 1,673 |
| `2010Q1.parquet` | 158.8 KB | 1,654 |
| `2010Q2.parquet` | 162.4 KB | 1,695 |
| `2010Q3.parquet` | 155.1 KB | 1,614 |
| `2010Q4.parquet` | 164.8 KB | 1,722 |
| `2011Q1.parquet` | 147.0 KB | 1,523 |
| `2011Q2.parquet` | 145.7 KB | 1,507 |
| `2011Q3.parquet` | 147.8 KB | 1,529 |
| `2011Q4.parquet` | 148.1 KB | 1,532 |
| `2012Q1.parquet` | 146.0 KB | 1,508 |
| `2012Q2.parquet` | 147.6 KB | 1,524 |
| `2012Q3.parquet` | 147.6 KB | 1,524 |
| `2012Q4.parquet` | 146.3 KB | 1,509 |
| `2013Q1.parquet` | 149.1 KB | 1,537 |
| `2013Q2.parquet` | 150.1 KB | 1,546 |
| `2013Q3.parquet` | 150.8 KB | 1,556 |
| `2013Q4.parquet` | 152.3 KB | 1,570 |
| `2014Q1.parquet` | 150.4 KB | 1,549 |
| `2014Q2.parquet` | 152.1 KB | 1,569 |

And 46 more: `assets.files("preprocessed_firm_quarterly")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:preprocessed_firm_quarterly`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/preprocessed/firm_quarterly/*.parquet`                                                                 |
| Content                        | `sha256:b54f4c2875829b77e24d455c494729aec4e5988299615e446332f8d2a1f955da` · 16,492,504 bytes · 167,417 rows · 13 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 12 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Firm characteristics, common sample                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [preprocessed_firm_quarterly](../juan-de-haro--p16_gabaix_et_al_2026/preprocessed_firm_quarterly.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP, JKP Global Factor Data                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Firm Characteristics, Layer 3                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Built from the layer 2 tables (doit preprocess)                                                   |
| Dataframe Path                 | `./_data/preprocessed/firm_quarterly/*.parquet`                                                        |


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

