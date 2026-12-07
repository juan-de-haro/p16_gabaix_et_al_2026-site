# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k6_investor` - RS-L (K = 6) investor embeddings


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
Rows: 555576
Columns: 8
$ quarter     <datetime[ns]> 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00, 2002-03-31 00:00:00
$ investor_id          <str> 's12_1000', 's12_1002', 's12_1008', 's12_101', 's12_1018'
$ emb_0                <f64> -0.02176688509579034, -0.05860662872247247, -0.0574526868347884, 0.022558737816217457, -0.0827114302636644
$ emb_1                <f64> 0.019585921994821755, -0.01722428738351487, -0.004497944955476098, -0.000906806377563531, 0.064864180798934
$ emb_2                <f64> 0.055678123421175466, 0.043882665162540066, -0.014082899921945242, -0.025157376808862687, -0.006777160586241324
$ emb_3                <f64> 0.010990604983610945, 0.030990461109029525, 0.015940430335409133, 0.00483658377995503, 0.0128990811566772
$ emb_4                <f64> 0.011078178156000335, -0.003705174987220097, 0.00289818110008829, -0.00402929518220013, 0.04353452050997074
$ emb_5                <f64> 0.03169643662466256, -0.02871929356031596, -0.0017279688468224209, 0.0179925002815303, 0.0118227241295298


```

## Parts

**96 files**, 34.7 MB in all, 555,576 rows.

| File | Size | Rows |
|------|------|------|
| `2002Q1.parquet` | 194.4 KB | 3,068 |
| `2002Q2.parquet` | 294.1 KB | 4,638 |
| `2002Q3.parquet` | 193.5 KB | 3,050 |
| `2002Q4.parquet` | 299.6 KB | 4,708 |
| `2003Q1.parquet` | 189.6 KB | 2,984 |
| `2003Q2.parquet` | 311.0 KB | 4,892 |
| `2003Q3.parquet` | 216.3 KB | 3,420 |
| `2003Q4.parquet` | 319.1 KB | 5,022 |
| `2004Q1.parquet` | 198.1 KB | 3,120 |
| `2004Q2.parquet` | 289.2 KB | 4,539 |
| `2004Q3.parquet` | 236.4 KB | 3,743 |
| `2004Q4.parquet` | 297.3 KB | 4,679 |
| `2005Q1.parquet` | 220.9 KB | 3,491 |
| `2005Q2.parquet` | 283.8 KB | 4,453 |
| `2005Q3.parquet` | 210.8 KB | 3,322 |
| `2005Q4.parquet` | 274.6 KB | 4,304 |
| `2006Q1.parquet` | 214.2 KB | 3,382 |
| `2006Q2.parquet` | 263.9 KB | 4,127 |
| `2006Q3.parquet` | 193.5 KB | 3,041 |
| `2006Q4.parquet` | 243.8 KB | 3,860 |
| `2007Q1.parquet` | 185.7 KB | 2,913 |
| `2007Q2.parquet` | 243.3 KB | 3,850 |
| `2007Q3.parquet` | 201.4 KB | 3,169 |
| `2007Q4.parquet` | 256.8 KB | 4,070 |
| `2008Q1.parquet` | 200.9 KB | 3,161 |
| `2008Q2.parquet` | 256.7 KB | 4,072 |
| `2008Q3.parquet` | 224.9 KB | 3,550 |
| `2008Q4.parquet` | 246.1 KB | 3,895 |
| `2009Q1.parquet` | 207.8 KB | 3,276 |
| `2009Q2.parquet` | 244.3 KB | 3,865 |
| `2009Q3.parquet` | 189.9 KB | 2,984 |
| `2009Q4.parquet` | 227.1 KB | 3,587 |
| `2010Q1.parquet` | 166.2 KB | 2,597 |
| `2010Q2.parquet` | 170.9 KB | 2,673 |
| `2010Q3.parquet` | 80.2 KB | 1,226 |
| `2010Q4.parquet` | 211.2 KB | 3,329 |
| `2011Q1.parquet` | 252.2 KB | 3,992 |
| `2011Q2.parquet` | 300.3 KB | 4,712 |
| `2011Q3.parquet` | 276.8 KB | 4,329 |
| `2011Q4.parquet` | 288.8 KB | 4,523 |
| `2012Q1.parquet` | 273.5 KB | 4,277 |
| `2012Q2.parquet` | 300.3 KB | 4,710 |
| `2012Q3.parquet` | 285.2 KB | 4,460 |
| `2012Q4.parquet` | 308.2 KB | 4,836 |
| `2013Q1.parquet` | 285.5 KB | 4,468 |
| `2013Q2.parquet` | 299.5 KB | 4,692 |
| `2013Q3.parquet` | 273.7 KB | 4,275 |
| `2013Q4.parquet` | 293.2 KB | 4,589 |
| `2014Q1.parquet` | 293.2 KB | 4,587 |
| `2014Q2.parquet` | 307.3 KB | 4,813 |

And 46 more: `assets.files("embeddings_rs_l_k6_investor")` gives every file.




## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:embeddings_rs_l_k6_investor`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/embeddings/rs_l_k6/investor/*.parquet`                                                                 |
| Content                        | `sha256:9ec03bd63975a72a020f7114a6257285ebffa1454d288016754c107d441a58a0` · 36,354,954 bytes · 555,576 rows · 8 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 7 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | RS-L (K = 6) investor embeddings                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [embeddings_rs_l_k6_investor](../juan-de-haro--p16_gabaix_et_al_2026/embeddings_rs_l_k6_investor.md)                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Embeddings, Recommender System, Layer 4                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | Low-rank model of the common-sample log holdings (doit rs_l_embeddings)                                                   |
| Dataframe Path                 | `./_data/embeddings/rs_l_k6/investor/*.parquet`                                                        |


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

