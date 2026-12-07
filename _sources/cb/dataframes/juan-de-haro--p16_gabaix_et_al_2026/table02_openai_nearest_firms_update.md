# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:table02_openai_nearest_firms_update` - Table 2 (update): the ten closest firms by their OpenAI embeddings


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T06:10:13+00:00" title="2026-12-07 06:10 UTC">2026-12-07</time></p>
```


Table 2 of the paper: `target` (Apple, Citigroup, Walmart), `rank` (1 to 10), `permco`, `name`, `cosine_similarity`, and `paper_rank`, the firm's rank in the paper's table (empty if it is not there). Written by `src/embeddings/make_table2.py --period update` with the LaTeX version, `table02_openai_nearest_firms.tex`, in the same folder.


## DataFrame Glimpse

```text
Rows: 30
Columns: 6
$ target            <str> 'APPLE INC', 'APPLE INC', 'APPLE INC', 'APPLE INC', 'APPLE INC'
$ rank              <i64> 1, 2, 3, 4, 5
$ permco            <i64> 58169, 8476, 57313, 5184, 16396
$ name              <str> 'APPLOVIN CORP', 'ADOBE INC', 'UNITY SOFTWARE INC', 'INTERDIGITAL INC', 'BLACKBERRY LTD'
$ cosine_similarity <f64> 0.629220411780321, 0.542196975647308, 0.527536383351022, 0.5238216916558467, 0.5223317868701747
$ paper_rank        <i64> null, 2, null, 3, null


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:table02_openai_nearest_firms_update`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/tables/table02_openai_nearest_firms_update/table02_openai_nearest_firms_update.csv`                                                                 |
| Content                        | `sha256:006efc3bf433af85fd7518d3b9836b9bb54f17d447116c9bc5fa280f6ad49491` · 1,811 bytes · 30 rows · 6 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 6 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | Table 2 (update): the ten closest firms by their OpenAI embeddings                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [table02_openai_nearest_firms_update](../juan-de-haro--p16_gabaix_et_al_2026/table02_openai_nearest_firms_update.md)                                       |
| Sources                        | CRSP company names, OpenAI embeddings API                                          |
| Providers                      | WRDS, OpenAI                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/, https://platform.openai.com/docs/guides/embeddings                                   |
| Tags                           | Table, Text, Update                                             |
| How is data pulled?            | Computed from the OpenAI embeddings (doit tables)                                                   |
| Dataframe Path                 | `./_output/tables/table02_openai_nearest_firms_update/table02_openai_nearest_firms_update.csv`                                                        |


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

