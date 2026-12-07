# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k4_investor` - RS-L (K = 4) investor embeddings


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T03:15:58+00:00" title="2026-12-07 03:15 UTC">2026-12-07</time></p>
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
Rows: 555576
Columns: 6
$ quarter     <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ investor_id          <str> 's12_1000', 's12_1002', 's12_1008', 's12_101', 's12_1018'
$ emb_0                <f64> -0.0711682523324602, -0.0978131573933314, -0.08685005316993884, 0.04309661886272482, -0.18546899245033188
$ emb_1                <f64> 0.06012264492549252, 0.0018520771905139784, -0.00572015074441864, -0.003127667330173351, 0.12005804394765739
$ emb_2                <f64> -0.08622341196632644, -0.0761570455962189, 0.019278111815655474, 0.0652445641346129, 0.0270033888401154
$ emb_3                <f64> -0.017666243549697855, 0.027499216900967613, 0.029548560891637418, 0.04983920753236486, 0.006912014369816765


```

## Parts

**96 files**, 24.3 MB in all, 555,576 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 136.6 KB | 3,068 |
| `2002Q2.parquet` | 206.2 KB | 4,638 |
| `2002Q3.parquet` | 136.0 KB | 3,050 |
| `2002Q4.parquet` | 210.1 KB | 4,708 |
| `2003Q1.parquet` | 133.2 KB | 2,984 |
| `2003Q2.parquet` | 218.1 KB | 4,892 |
| `2003Q3.parquet` | 151.9 KB | 3,420 |
| `2003Q4.parquet` | 223.8 KB | 5,022 |
| `2004Q1.parquet` | 139.2 KB | 3,120 |
| `2004Q2.parquet` | 202.9 KB | 4,539 |
| `2004Q3.parquet` | 166.0 KB | 3,743 |
| `2004Q4.parquet` | 208.6 KB | 4,679 |
| `2005Q1.parquet` | 155.1 KB | 3,491 |
| `2005Q2.parquet` | 199.1 KB | 4,453 |
| `2005Q3.parquet` | 148.0 KB | 3,322 |
| `2005Q4.parquet` | 192.7 KB | 4,304 |
| `2006Q1.parquet` | 150.5 KB | 3,382 |
| `2006Q2.parquet` | 185.2 KB | 4,127 |
| `2006Q3.parquet` | 136.0 KB | 3,041 |
| `2006Q4.parquet` | 171.1 KB | 3,860 |
| `2007Q1.parquet` | 130.6 KB | 2,913 |
| `2007Q2.parquet` | 170.8 KB | 3,850 |
| `2007Q3.parquet` | 141.5 KB | 3,169 |
| `2007Q4.parquet` | 180.3 KB | 4,070 |
| `2008Q1.parquet` | 141.2 KB | 3,161 |
| `2008Q2.parquet` | 180.2 KB | 4,072 |
| `2008Q3.parquet` | 158.0 KB | 3,550 |
| `2008Q4.parquet` | 172.7 KB | 3,895 |
| `2009Q1.parquet` | 145.9 KB | 3,276 |
| `2009Q2.parquet` | 171.5 KB | 3,865 |
| `2009Q3.parquet` | 133.5 KB | 2,984 |
| `2009Q4.parquet` | 159.5 KB | 3,587 |
| `2010Q1.parquet` | 116.9 KB | 2,597 |
| `2010Q2.parquet` | 120.2 KB | 2,673 |
| `2010Q3.parquet` | 56.7 KB | 1,226 |
| `2010Q4.parquet` | 148.4 KB | 3,329 |
| `2011Q1.parquet` | 177.1 KB | 3,992 |
| `2011Q2.parquet` | 210.8 KB | 4,712 |
| `2011Q3.parquet` | 194.4 KB | 4,329 |
| `2011Q4.parquet` | 202.8 KB | 4,523 |
| `2012Q1.parquet` | 192.1 KB | 4,277 |
| `2012Q2.parquet` | 210.9 KB | 4,710 |
| `2012Q3.parquet` | 200.3 KB | 4,460 |
| `2012Q4.parquet` | 216.4 KB | 4,836 |
| `2013Q1.parquet` | 200.5 KB | 4,468 |
| `2013Q2.parquet` | 210.3 KB | 4,692 |
| `2013Q3.parquet` | 192.3 KB | 4,275 |
| `2013Q4.parquet` | 206.0 KB | 4,589 |
| `2014Q1.parquet` | 205.9 KB | 4,587 |
| `2014Q2.parquet` | 215.9 KB | 4,813 |

And 46 more: `assets.files("embeddings_rs_l_k4_investor")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k4_investor`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/embeddings/rs_l_k4/investor/*.parquet`                                                                 |
| Content                        | `sha256:33b022822c191a123d44711ce5d8b99190aa9cf904ed04467db164eb9a14507d` · 25,532,706 bytes · 555,576 rows · 6 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 5 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | RS-L (K = 4) investor embeddings                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [embeddings_rs_l_k4_investor](../juan-de-haro--p16_gabaix_et_al_2026/embeddings_rs_l_k4_investor.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Embeddings, Recommender System, Layer 4                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Low-rank model of the common-sample log holdings (doit rs_l_embeddings)                                                   |
| Dataframe Path                 | `./_data/embeddings/rs_l_k4/investor/*.parquet`                                                        |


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

