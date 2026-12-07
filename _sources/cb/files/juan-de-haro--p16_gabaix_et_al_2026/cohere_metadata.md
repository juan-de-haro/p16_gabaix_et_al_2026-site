# Files: `juan-de-haro/p16_gabaix_et_al_2026:file/cohere_metadata` - Cohere embeddings: run metadata


```{raw} html
<p class="cb-freshness">Files updated <time class="cb-relative-time" datetime="2026-12-07T04:40:35+00:00" title="2026-12-07 04:40 UTC">2026-12-07</time></p>
```


One JSON file per quarter, written with `embeddings_cohere_asset`. `make_cohere_embeddings.py` compares it with the names and parameters of a new run, and skips the API call when nothing changed. Kept with the table for that reason.

## Files


**2 files**, 2.7 KB in all: 2 `.json`.

| File | Size |
|------|------|
| `2022Q4.json` | 1.3 KB |
| `2025Q4.json` | 1.3 KB |



## Preview

The first lines of `2022Q4.json`:

```text
{
  "model": "cohere",
  "quarter": "2022Q4",
  "created_at": "2026-12-04T01:51:29+00:00",
  "input": {
    "path": "preprocessed/firm_names/2022Q4.parquet",
    "text_column": "name",
    "file_sha256": "a66843009ee705cd3dcf5eb30351b78fe7311fbefec59d1cddd62a75ab902b9f",
    "content_sha256": "5ec29c6f08019567c000a5fed3f5e60eb9e40c3095498abaea0c23936a57fe62",
    "n_firms": 2088
  },
  "parameters": {
    "provider": "cohere",
    "provider_model": "embed-english-v3.0",
    "n_dimensions": 1024,
    "input_type": "clustering",
    "embedding_types": [
      "float"
    ],
    "truncate": "NONE"
  },
  "api": {
    "calls": 22,
    "billed_input_tokens": 8916,
    "seconds": 64.5,
    "rate_limit_wait_seconds": 54.4,
    "batch_size": 96,
    "rate_limits_per_minute": {
      "inputs": 2000
    },
    "safety": 0.8
  },
  "checks": {
    "l2_norm_min": 0.9994435793451768,
    "l2_norm_max": 1.0005724728285528
  },
  "code": {
    "script": "src/embeddings/make_cohere_embeddings.py",
    "commit": "537876c6bd6055dd1210ff41ac7deb047f5cc17c",
    "dirty": true
…
```


## Reading Them

ChartBook keeps these files as they are and does not read them. In this pipeline:

```python
from chartbook import assets

paths = assets.files("file/cohere_metadata")      # every file, sorted
table = assets.index("file/cohere_metadata")      # path, size_bytes, sha256: a LazyFrame
```

In a pipeline that depends on this one, name it `<dependency>:file/cohere_metadata`.


## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | File `juan-de-haro/p16_gabaix_et_al_2026:file/cohere_metadata`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/embeddings/cohere/metadata`                                                                 |
| Content                        | `sha256:f574207139e5e797b991341fb6639248c15736a0a0fe7095ba3cd6c4c2174e2d` · 2,748 bytes · 2 files                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |





## Files Manifest

| Name                           | Cohere embeddings: run metadata                                                                       |
|--------------------------------|--------------------------------------------------------------------------------------|
| Files ID                       | [juan-de-haro/p16_gabaix_et_al_2026:file/cohere_metadata](../../files/juan-de-haro--p16_gabaix_et_al_2026/cohere_metadata.md)                          |
| Description                    | What each Cohere download used and returned: input hashes, parameters, API usage, checks                                                       |
| Sources                        | Cohere embed API                                              |
| Providers                      | Cohere                                            |
| Tags                           | Embeddings, Text, Metadata                                                 |
| Path                           | `./_data/embeddings/cohere/metadata`                                                    |
| Get the files                  | `chartbook path file/cohere_metadata`; in Python, `assets.files("file/cohere_metadata")`   |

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

