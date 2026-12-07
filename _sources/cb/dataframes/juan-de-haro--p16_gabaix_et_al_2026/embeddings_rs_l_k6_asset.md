# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k6_asset` - RS-L (K = 6) asset embeddings


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T03:16:33+00:00" title="2026-12-07 03:16 UTC">2026-12-07</time></p>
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
Columns: 8
$ quarter <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ permco           <i64> 7, 25, 29, 33, 61
$ emb_0            <f64> 0.45603619030171466, 0.4278270618861296, 3.036140872821067, -1.232097231140902, 3.0339027137151455
$ emb_1            <f64> -1.636420266349565, -1.2407324318816586, -0.39141650988690135, -0.87824212872649, 0.65853648176266
$ emb_2            <f64> 0.07348229698933856, 0.8319561740220587, -0.424484819130482, 2.4282469156999276, 1.3455696295232384
$ emb_3            <f64> -0.9093734540747723, -1.6964838539454137, -0.4061563778413904, 0.5347786519567823, -1.5432696183491292
$ emb_4            <f64> 0.321988668687476, -1.4276971654677422, -1.2509028687373407, 0.517934374565554, 3.232998777076622
$ emb_5            <f64> 0.8854674840744543, -0.582365334442231, -0.023942677037896133, 0.397158270025109, 1.2525464423209622


```

## Parts

**96 files**, 10.3 MB in all, 167,417 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 120.8 KB | 1,923 |
| `2002Q2.parquet` | 117.3 KB | 1,865 |
| `2002Q3.parquet` | 113.7 KB | 1,805 |
| `2002Q4.parquet` | 117.9 KB | 1,875 |
| `2003Q1.parquet` | 110.2 KB | 1,747 |
| `2003Q2.parquet` | 118.4 KB | 1,884 |
| `2003Q3.parquet` | 118.8 KB | 1,889 |
| `2003Q4.parquet` | 117.4 KB | 1,867 |
| `2004Q1.parquet` | 115.7 KB | 1,839 |
| `2004Q2.parquet` | 113.7 KB | 1,805 |
| `2004Q3.parquet` | 111.2 KB | 1,764 |
| `2004Q4.parquet` | 111.2 KB | 1,764 |
| `2005Q1.parquet` | 108.4 KB | 1,718 |
| `2005Q2.parquet` | 108.0 KB | 1,711 |
| `2005Q3.parquet` | 110.4 KB | 1,751 |
| `2005Q4.parquet` | 110.9 KB | 1,758 |
| `2006Q1.parquet` | 108.6 KB | 1,720 |
| `2006Q2.parquet` | 107.2 KB | 1,697 |
| `2006Q3.parquet` | 107.1 KB | 1,695 |
| `2006Q4.parquet` | 105.7 KB | 1,672 |
| `2007Q1.parquet` | 104.3 KB | 1,649 |
| `2007Q2.parquet` | 103.9 KB | 1,642 |
| `2007Q3.parquet` | 104.8 KB | 1,657 |
| `2007Q4.parquet` | 106.0 KB | 1,676 |
| `2008Q1.parquet` | 105.8 KB | 1,673 |
| `2008Q2.parquet` | 107.0 KB | 1,694 |
| `2008Q3.parquet` | 107.3 KB | 1,698 |
| `2008Q4.parquet` | 112.1 KB | 1,778 |
| `2009Q1.parquet` | 112.7 KB | 1,788 |
| `2009Q2.parquet` | 107.6 KB | 1,704 |
| `2009Q3.parquet` | 104.0 KB | 1,643 |
| `2009Q4.parquet` | 105.8 KB | 1,673 |
| `2010Q1.parquet` | 104.6 KB | 1,654 |
| `2010Q2.parquet` | 107.1 KB | 1,695 |
| `2010Q3.parquet` | 102.2 KB | 1,614 |
| `2010Q4.parquet` | 108.8 KB | 1,722 |
| `2011Q1.parquet` | 96.8 KB | 1,523 |
| `2011Q2.parquet` | 95.8 KB | 1,507 |
| `2011Q3.parquet` | 97.1 KB | 1,529 |
| `2011Q4.parquet` | 97.3 KB | 1,532 |
| `2012Q1.parquet` | 95.9 KB | 1,508 |
| `2012Q2.parquet` | 96.8 KB | 1,524 |
| `2012Q3.parquet` | 96.8 KB | 1,524 |
| `2012Q4.parquet` | 95.9 KB | 1,509 |
| `2013Q1.parquet` | 97.6 KB | 1,537 |
| `2013Q2.parquet` | 98.2 KB | 1,546 |
| `2013Q3.parquet` | 98.7 KB | 1,556 |
| `2013Q4.parquet` | 99.6 KB | 1,570 |
| `2014Q1.parquet` | 98.3 KB | 1,549 |
| `2014Q2.parquet` | 99.6 KB | 1,569 |

And 46 more: `assets.files("embeddings_rs_l_k6_asset")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k6_asset`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/embeddings/rs_l_k6/asset/*.parquet`                                                                 |
| Content                        | `sha256:654e7c2afa80e3a308c3c3ae411a1dc49b365e22e2b08fe545715d24e46a91a4` · 10,826,983 bytes · 167,417 rows · 8 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 7 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | RS-L (K = 6) asset embeddings                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [embeddings_rs_l_k6_asset](../juan-de-haro--p16_gabaix_et_al_2026/embeddings_rs_l_k6_asset.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Embeddings, Recommender System, Layer 4                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Low-rank model of the common-sample log holdings (doit rs_l_embeddings)                                                   |
| Dataframe Path                 | `./_data/embeddings/rs_l_k6/asset/*.parquet`                                                        |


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

