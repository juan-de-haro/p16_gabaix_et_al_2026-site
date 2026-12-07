# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_binary_components` - RS-Binary explained variance


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T02:39:11+00:00" title="2026-12-07 02:39 UTC">2026-12-07</time></p>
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
Rows: 12288
Columns: 5
$ quarter                       <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ k                                      <i64> 1, 2, 3, 4, 5
$ singular_value                         <f64> 223.01179349863253, 167.07459996165252, 102.9702909727066, 90.120307905855, 79.0666124626703
$ explained_variance_ratio               <f64> 0.19016276434544252, 0.10673102521215151, 0.040540929446367, 0.03105382883946704, 0.023903202225525427
$ cumulative_explained_variance          <f64> 0.19016276434544252, 0.296893789557594, 0.337434719003961, 0.368488547843428, 0.39239175006895355


```

## Parts

**96 files**, 727.6 KB in all, 12,288 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 7.6 KB | 128 |
| `2002Q2.parquet` | 7.6 KB | 128 |
| `2002Q3.parquet` | 7.6 KB | 128 |
| `2002Q4.parquet` | 7.6 KB | 128 |
| `2003Q1.parquet` | 7.6 KB | 128 |
| `2003Q2.parquet` | 7.6 KB | 128 |
| `2003Q3.parquet` | 7.6 KB | 128 |
| `2003Q4.parquet` | 7.6 KB | 128 |
| `2004Q1.parquet` | 7.6 KB | 128 |
| `2004Q2.parquet` | 7.6 KB | 128 |
| `2004Q3.parquet` | 7.6 KB | 128 |
| `2004Q4.parquet` | 7.6 KB | 128 |
| `2005Q1.parquet` | 7.6 KB | 128 |
| `2005Q2.parquet` | 7.6 KB | 128 |
| `2005Q3.parquet` | 7.6 KB | 128 |
| `2005Q4.parquet` | 7.6 KB | 128 |
| `2006Q1.parquet` | 7.6 KB | 128 |
| `2006Q2.parquet` | 7.6 KB | 128 |
| `2006Q3.parquet` | 7.6 KB | 128 |
| `2006Q4.parquet` | 7.6 KB | 128 |
| `2007Q1.parquet` | 7.6 KB | 128 |
| `2007Q2.parquet` | 7.6 KB | 128 |
| `2007Q3.parquet` | 7.6 KB | 128 |
| `2007Q4.parquet` | 7.6 KB | 128 |
| `2008Q1.parquet` | 7.6 KB | 128 |
| `2008Q2.parquet` | 7.6 KB | 128 |
| `2008Q3.parquet` | 7.6 KB | 128 |
| `2008Q4.parquet` | 7.6 KB | 128 |
| `2009Q1.parquet` | 7.6 KB | 128 |
| `2009Q2.parquet` | 7.6 KB | 128 |
| `2009Q3.parquet` | 7.6 KB | 128 |
| `2009Q4.parquet` | 7.6 KB | 128 |
| `2010Q1.parquet` | 7.6 KB | 128 |
| `2010Q2.parquet` | 7.6 KB | 128 |
| `2010Q3.parquet` | 7.6 KB | 128 |
| `2010Q4.parquet` | 7.6 KB | 128 |
| `2011Q1.parquet` | 7.6 KB | 128 |
| `2011Q2.parquet` | 7.6 KB | 128 |
| `2011Q3.parquet` | 7.6 KB | 128 |
| `2011Q4.parquet` | 7.6 KB | 128 |
| `2012Q1.parquet` | 7.6 KB | 128 |
| `2012Q2.parquet` | 7.6 KB | 128 |
| `2012Q3.parquet` | 7.6 KB | 128 |
| `2012Q4.parquet` | 7.6 KB | 128 |
| `2013Q1.parquet` | 7.6 KB | 128 |
| `2013Q2.parquet` | 7.6 KB | 128 |
| `2013Q3.parquet` | 7.6 KB | 128 |
| `2013Q4.parquet` | 7.6 KB | 128 |
| `2014Q1.parquet` | 7.6 KB | 128 |
| `2014Q2.parquet` | 7.6 KB | 128 |

And 46 more: `assets.files("embeddings_rs_binary_components")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_binary_components`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/embeddings/rs_binary/components/*.parquet`                                                                 |
| Content                        | `sha256:6a3ce183039c944a3fe48c6d4a4d614f952979cf1dcbdc7a31d4ab0371ad5614` · 745,056 bytes · 12,288 rows · 5 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 4 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | RS-Binary explained variance                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [embeddings_rs_binary_components](../juan-de-haro--p16_gabaix_et_al_2026/embeddings_rs_binary_components.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Embeddings, Recommender System, Layer 4                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | PCA of the common-sample holdings (doit rs_embeddings)                                                   |
| Dataframe Path                 | `./_data/embeddings/rs_binary/components/*.parquet`                                                        |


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

