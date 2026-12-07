# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k10_asset` - RS-L (K = 10) asset embeddings


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T03:17:48+00:00" title="2026-12-07 03:17 UTC">2026-12-07</time></p>
```


The recommender system (RS) embeddings of Section 3.2 (equation 7) of Gabaix,
Koijen, Richmond and Yogo: a principal component analysis of the investor ×
firm holdings matrix of each quarter, with 128 dimensions. Built by
`doit rs_embeddings` (`src/embeddings/make_rs_embeddings.py`) from the
preprocessed holdings, one file per model, table and quarter:
`_data/embeddings/{model}/{asset,investor,components}/YYYYQn.parquet`, with the
run metadata in `metadata/YYYYQn.json`. See `design/04_models_and_benchmarks.md`.

The four models differ in the matrix they decompose:

| Model | Entry of the matrix |
|---|---|
| `rs_binary` | 1 if the investor holds the firm, else 0 |
| `rs_ranks` | Percentile rank of the holding within the investor, 0 if not held |
| `rs_l_0` | Centered log holding, 0 if not held |
| `rs_l_min` | Centered log holding, the investor's smallest one if not held |

Each model has three tables:

| Table | One row per | Columns |
|---|---|---|
| `asset` | firm | `quarter`, `permco`, `emb_0` … `emb_127` |
| `investor` | investor | `quarter`, `investor_id`, `emb_0` … `emb_127` |
| `components` | dimension | `quarter`, `k`, `singular_value`, `explained_variance_ratio`, `cumulative_explained_variance` |

The `components` tables are what Figure 3 averages. The embeddings are derived
from S12 data licensed through WRDS: research by subscribers only, do not
redistribute.

## RS-L (K = 4, 6 and 10)

RS-L is not a PCA: it fits a low-rank model of the centered log holdings by
alternating least squares, using held positions only. It is not nested in K,
so each K is its own model, `rs_l_k4`, `rs_l_k6` and `rs_l_k10`, with an
`asset` and an `investor` table (`emb_0` … `emb_{K-1}`) and no `components`.
Built by `doit rs_l_embeddings` (`src/embeddings/make_rs_l_embeddings.py`);
see "RS-L embeddings" in `design/04_models_and_benchmarks.md`.



## DataFrame Glimpse

```text
Rows: 167417
Columns: 12
$ quarter <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ permco           <i64> 7, 25, 29, 33, 61
$ emb_0            <f64> 0.5165755555124243, 0.788407356897001, 3.0031399339903153, -1.0632835892836459, 2.6572164302514882
$ emb_1            <f64> -1.2164008641756288, -0.951033376062865, -0.02521065418446892, -0.7201058282296227, 1.2999053164280094
$ emb_2            <f64> -0.754763207513101, -0.8062858415253247, -0.6218321230971293, -1.9903643343522621, -0.16067118957613252
$ emb_3            <f64> -2.02780887147772, 0.44169592556688636, -0.325573185424193, 1.66772614249654, -2.32628194948294
$ emb_4            <f64> -0.5615355606315466, -2.00354464907483, 0.6580041116785463, -0.21086312072839225, 2.1732034332327057
$ emb_5            <f64> -1.31504194358358, 0.419139364311514, -1.3179532850256046, 0.779745657441531, 3.0823724123337737
$ emb_6            <f64> -0.057188922969168346, 1.3680833667857937, -0.7337264640257746, -0.9803430566226516, 1.3175230968287648
$ emb_7            <f64> 1.1351637081786239, 1.5160826777268381, -1.156301393219571, 1.1900767452306238, 2.52826687077138
$ emb_8            <f64> 0.0646642320869977, -0.1570657839563036, -0.6887460735584565, 0.1506230919368282, -0.35367099806114577
$ emb_9            <f64> -1.0374925945204585, 0.8840916682854253, -2.14302603055233, -1.6489473689112, -2.2003838108885776


```

## Parts

**96 files**, 16.5 MB in all, 167,417 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 193.4 KB | 1,923 |
| `2002Q2.parquet` | 187.8 KB | 1,865 |
| `2002Q3.parquet` | 181.9 KB | 1,805 |
| `2002Q4.parquet` | 188.7 KB | 1,875 |
| `2003Q1.parquet` | 176.3 KB | 1,747 |
| `2003Q2.parquet` | 189.6 KB | 1,884 |
| `2003Q3.parquet` | 190.1 KB | 1,889 |
| `2003Q4.parquet` | 188.0 KB | 1,867 |
| `2004Q1.parquet` | 185.2 KB | 1,839 |
| `2004Q2.parquet` | 181.9 KB | 1,805 |
| `2004Q3.parquet` | 178.0 KB | 1,764 |
| `2004Q4.parquet` | 178.0 KB | 1,764 |
| `2005Q1.parquet` | 173.5 KB | 1,718 |
| `2005Q2.parquet` | 172.8 KB | 1,711 |
| `2005Q3.parquet` | 176.7 KB | 1,751 |
| `2005Q4.parquet` | 177.4 KB | 1,758 |
| `2006Q1.parquet` | 173.7 KB | 1,720 |
| `2006Q2.parquet` | 171.5 KB | 1,697 |
| `2006Q3.parquet` | 171.3 KB | 1,695 |
| `2006Q4.parquet` | 169.0 KB | 1,672 |
| `2007Q1.parquet` | 166.9 KB | 1,649 |
| `2007Q2.parquet` | 166.2 KB | 1,642 |
| `2007Q3.parquet` | 167.7 KB | 1,657 |
| `2007Q4.parquet` | 169.5 KB | 1,676 |
| `2008Q1.parquet` | 169.2 KB | 1,673 |
| `2008Q2.parquet` | 171.2 KB | 1,694 |
| `2008Q3.parquet` | 171.6 KB | 1,698 |
| `2008Q4.parquet` | 179.4 KB | 1,778 |
| `2009Q1.parquet` | 180.3 KB | 1,788 |
| `2009Q2.parquet` | 172.1 KB | 1,704 |
| `2009Q3.parquet` | 166.3 KB | 1,643 |
| `2009Q4.parquet` | 169.2 KB | 1,673 |
| `2010Q1.parquet` | 167.3 KB | 1,654 |
| `2010Q2.parquet` | 171.3 KB | 1,695 |
| `2010Q3.parquet` | 163.5 KB | 1,614 |
| `2010Q4.parquet` | 174.0 KB | 1,722 |
| `2011Q1.parquet` | 154.7 KB | 1,523 |
| `2011Q2.parquet` | 153.1 KB | 1,507 |
| `2011Q3.parquet` | 155.3 KB | 1,529 |
| `2011Q4.parquet` | 155.6 KB | 1,532 |
| `2012Q1.parquet` | 153.2 KB | 1,508 |
| `2012Q2.parquet` | 154.8 KB | 1,524 |
| `2012Q3.parquet` | 154.8 KB | 1,524 |
| `2012Q4.parquet` | 153.3 KB | 1,509 |
| `2013Q1.parquet` | 156.1 KB | 1,537 |
| `2013Q2.parquet` | 156.9 KB | 1,546 |
| `2013Q3.parquet` | 157.9 KB | 1,556 |
| `2013Q4.parquet` | 159.3 KB | 1,570 |
| `2014Q1.parquet` | 157.2 KB | 1,549 |
| `2014Q2.parquet` | 159.2 KB | 1,569 |

And 46 more: `assets.files("embeddings_rs_l_k10_asset")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k10_asset`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/embeddings/rs_l_k10/asset/*.parquet`                                                                 |
| Content                        | `sha256:e586ea385b0adfd83faf0153a977970ba0b20cff6091faa8b6e071ad16f7dc4d` · 17,321,459 bytes · 167,417 rows · 12 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 11 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | RS-L (K = 10) asset embeddings                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [embeddings_rs_l_k10_asset](../juan-de-haro--p16_gabaix_et_al_2026/embeddings_rs_l_k10_asset.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Embeddings, Recommender System, Layer 4                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Low-rank model of the common-sample log holdings (doit rs_l_embeddings)                                                   |
| Dataframe Path                 | `./_data/embeddings/rs_l_k10/asset/*.parquet`                                                        |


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

