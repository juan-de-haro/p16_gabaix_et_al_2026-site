# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:table02_openai_nearest_firms` - Table 2: the ten closest firms by their OpenAI embeddings


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:10:12+00:00" title="2026-12-07 06:10 UTC">2026-12-07</time></p>
```


Table 2 of the paper: `target` (Apple, Citigroup, Walmart), `rank` (1 to 10), `permco`, `name`, `cosine_similarity`, and `paper_rank`, the firm's rank in the paper's table (empty if it is not there). Written by `src/embeddings/make_table2.py` with the LaTeX version, `table02_openai_nearest_firms.tex`, in the same folder.


## DataFrame Glimpse

```text
Rows: 30
Columns: 6
$ target            <str> 'APPLE INC', 'APPLE INC', 'APPLE INC', 'APPLE INC', 'APPLE INC'
$ rank              <i64> 1, 2, 3, 4, 5
$ permco            <i64> 55932, 8476, 5184, 16396, 8048
$ name              <str> 'APPIAN CORP', 'ADOBE INC', 'INTERDIGITAL INC', 'BLACKBERRY LTD', 'MICROSOFT CORP'
$ cosine_similarity <f64> 0.552227609813094, 0.542225986857555, 0.5237091418590835, 0.5223533970442215, 0.5181069227595574
$ paper_rank        <i64> 1, 2, 3, null, 4


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:table02_openai_nearest_firms`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/tables/table02_openai_nearest_firms/table02_openai_nearest_firms.csv`                                                                 |
| Content                        | `sha256:e417c780b0c6105a23f1342c73127327f266ec454c3f936d65c875d7980eb8cf` · 1,802 bytes · 30 rows · 6 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 6 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Table 2: the ten closest firms by their OpenAI embeddings                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [table02_openai_nearest_firms](../juan-de-haro--p16_gabaix_et_al_2026/table02_openai_nearest_firms.md)                                       |
| Sources                        | CRSP company names, OpenAI embeddings API                                          |
| Providers                      | WRDS, OpenAI                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/, https://platform.openai.com/docs/guides/embeddings                                   |
| Tags                           | Table, Text, Replication                                             |
| How is data pulled?            | Computed from the OpenAI embeddings (doit tables)                                                   |
| Dataframe Path                 | `./_output/tables/table02_openai_nearest_firms/table02_openai_nearest_firms.csv`                                                        |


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

