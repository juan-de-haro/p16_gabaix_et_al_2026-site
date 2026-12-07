# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k10_investor` - RS-L (K = 10) investor embeddings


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
Rows: 555576
Columns: 12
$ quarter     <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ investor_id          <str> 's12_1000', 's12_1002', 's12_1008', 's12_101', 's12_1018'
$ emb_0                <f64> -0.01996316780245886, -0.044996011253181666, -0.06003695278728496, 0.0250565359431292, -0.109340687762989
$ emb_1                <f64> -0.023140444872656256, -0.04112438516346127, -0.016505027894513954, 0.017985301074456176, 0.0716376370623061
$ emb_2                <f64> -0.0567563870364766, -0.05712798930111664, 0.015483411316471308, 0.04039830616965027, 0.0205484959313336
$ emb_3                <f64> 0.005608902317159353, 0.0643698860179459, 0.00931891964894905, -0.011291815113900821, 0.01415262018738141
$ emb_4                <f64> 0.096990989209535, -0.029287584499237188, -0.02373387505212301, -0.0290266152617238, 0.05781444515001812
$ emb_5                <f64> -0.0821167913979164, 0.03327324416987705, -0.0444059656690245, 0.010491938637305076, -0.02090859507145009
$ emb_6                <f64> -0.0227107560847688, 0.0027390544425755013, 0.035852796161447854, -0.05316824723896393, 0.0156346782919974
$ emb_7                <f64> 0.01191219742919563, 0.01921060666478307, 0.01355074411573564, -0.01191682678135432, 0.03925325105603348
$ emb_8                <f64> -0.08653961361307755, -0.034576764990298436, -0.011340747303187116, 0.00849736798825419, -0.010827565164514079
$ emb_9                <f64> -0.07225106181570376, 0.02338424298746687, -0.005834212483203414, -0.004437949274136846, 0.011882420341349495


```

## Parts

**96 files**, 55.3 MB in all, 555,576 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 310.1 KB | 3,068 |
| `2002Q2.parquet` | 469.7 KB | 4,638 |
| `2002Q3.parquet` | 308.6 KB | 3,050 |
| `2002Q4.parquet` | 478.5 KB | 4,708 |
| `2003Q1.parquet` | 302.3 KB | 2,984 |
| `2003Q2.parquet` | 496.9 KB | 4,892 |
| `2003Q3.parquet` | 345.1 KB | 3,420 |
| `2003Q4.parquet` | 509.8 KB | 5,022 |
| `2004Q1.parquet` | 315.9 KB | 3,120 |
| `2004Q2.parquet` | 461.8 KB | 4,539 |
| `2004Q3.parquet` | 377.2 KB | 3,743 |
| `2004Q4.parquet` | 474.7 KB | 4,679 |
| `2005Q1.parquet` | 352.4 KB | 3,491 |
| `2005Q2.parquet` | 453.1 KB | 4,453 |
| `2005Q3.parquet` | 336.2 KB | 3,322 |
| `2005Q4.parquet` | 438.4 KB | 4,304 |
| `2006Q1.parquet` | 341.8 KB | 3,382 |
| `2006Q2.parquet` | 421.2 KB | 4,127 |
| `2006Q3.parquet` | 308.5 KB | 3,041 |
| `2006Q4.parquet` | 389.0 KB | 3,860 |
| `2007Q1.parquet` | 295.9 KB | 2,913 |
| `2007Q2.parquet` | 388.2 KB | 3,850 |
| `2007Q3.parquet` | 321.1 KB | 3,169 |
| `2007Q4.parquet` | 409.9 KB | 4,070 |
| `2008Q1.parquet` | 320.3 KB | 3,161 |
| `2008Q2.parquet` | 409.7 KB | 4,072 |
| `2008Q3.parquet` | 358.8 KB | 3,550 |
| `2008Q4.parquet` | 392.7 KB | 3,895 |
| `2009Q1.parquet` | 331.3 KB | 3,276 |
| `2009Q2.parquet` | 389.8 KB | 3,865 |
| `2009Q3.parquet` | 302.7 KB | 2,984 |
| `2009Q4.parquet` | 362.3 KB | 3,587 |
| `2010Q1.parquet` | 264.6 KB | 2,597 |
| `2010Q2.parquet` | 272.2 KB | 2,673 |
| `2010Q3.parquet` | 127.3 KB | 1,226 |
| `2010Q4.parquet` | 336.8 KB | 3,329 |
| `2011Q1.parquet` | 402.2 KB | 3,992 |
| `2011Q2.parquet` | 479.3 KB | 4,712 |
| `2011Q3.parquet` | 441.7 KB | 4,329 |
| `2011Q4.parquet` | 460.8 KB | 4,523 |
| `2012Q1.parquet` | 436.3 KB | 4,277 |
| `2012Q2.parquet` | 479.3 KB | 4,710 |
| `2012Q3.parquet` | 455.0 KB | 4,460 |
| `2012Q4.parquet` | 491.8 KB | 4,836 |
| `2013Q1.parquet` | 455.4 KB | 4,468 |
| `2013Q2.parquet` | 477.7 KB | 4,692 |
| `2013Q3.parquet` | 436.6 KB | 4,275 |
| `2013Q4.parquet` | 467.7 KB | 4,589 |
| `2014Q1.parquet` | 467.6 KB | 4,587 |
| `2014Q2.parquet` | 490.1 KB | 4,813 |

And 46 more: `assets.files("embeddings_rs_l_k10_investor")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k10_investor`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/embeddings/rs_l_k10/investor/*.parquet`                                                                 |
| Content                        | `sha256:b31e23b139acce2839d93c1555958ce80aa8e1d271012b45a7e20d48edc3c884` · 57,997,322 bytes · 555,576 rows · 12 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 11 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | RS-L (K = 10) investor embeddings                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [embeddings_rs_l_k10_investor](../juan-de-haro--p16_gabaix_et_al_2026/embeddings_rs_l_k10_investor.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Embeddings, Recommender System, Layer 4                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Low-rank model of the common-sample log holdings (doit rs_l_embeddings)                                                   |
| Dataframe Path                 | `./_data/embeddings/rs_l_k10/investor/*.parquet`                                                        |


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

