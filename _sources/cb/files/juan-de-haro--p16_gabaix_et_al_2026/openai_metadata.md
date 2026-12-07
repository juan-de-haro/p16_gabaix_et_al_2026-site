# Files: `juan-de-haro/p16_gabaix_et_al_2026:file/openai_metadata` - OpenAI embeddings: run metadata


```{raw} html
<p class="cb-freshness">Files updated <time class="cb-relative-time" datetime="2026-12-07T05:49:04+00:00" title="2026-12-07 05:49 UTC">2026-12-07</time></p>
```


One JSON file per quarter, written with `embeddings_openai_asset`. `make_openai_embeddings.py` compares it with the names and parameters of a new run, and skips the API call when nothing changed. Kept with the table for that reason.

## Files


**2 files**, 2.6 KB in all: 2 `.json`.

| File | Size |
|------|------|
| `2022Q4.json` | 1.3 KB |
| `2025Q4.json` | 1.3 KB |



## Preview

The first lines of `2022Q4.json`:

```text
{
  "model": "openai",
  "quarter": "2022Q4",
  "created_at": "2026-12-04T01:50:23+00:00",
  "input": {
    "path": "preprocessed/firm_names/2022Q4.parquet",
    "text_column": "name",
    "file_sha256": "a66843009ee705cd3dcf5eb30351b78fe7311fbefec59d1cddd62a75ab902b9f",
    "content_sha256": "5ec29c6f08019567c000a5fed3f5e60eb9e40c3095498abaea0c23936a57fe62",
    "n_firms": 2088
  },
  "parameters": {
    "provider": "openai",
    "provider_model": "text-embedding-3-large",
    "n_dimensions": 3072,
    "encoding_format": "float"
  },
  "api": {
    "requests": 5,
    "total_tokens": 13204,
    "seconds": 67.6,
    "rate_limit_wait_seconds": 41.0,
    "batch_size": 512,
    "rate_limits_per_minute": {
      "requests": 100,
      "tokens": 40000
    },
    "safety": 0.8
  },
  "checks": {
    "l2_norm_min": 0.9993830269932097,
    "l2_norm_max": 1.000651173214813
  },
  "code": {
    "script": "src/embeddings/make_openai_embeddings.py",
    "commit": "537876c6bd6055dd1210ff41ac7deb047f5cc17c",
    "dirty": true
  },
  "versions": {
    "python": "3.12.14",
…
```


## Reading Them

ChartBook keeps these files as they are and does not read them. In this pipeline:

```python
from chartbook import assets

paths = assets.files("file/openai_metadata")      # every file, sorted
table = assets.index("file/openai_metadata")      # path, size_bytes, sha256: a LazyFrame
```

In a pipeline that depends on this one, name it `<dependency>:file/openai_metadata`.


## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | File `juan-de-haro/p16_gabaix_et_al_2026:file/openai_metadata`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/embeddings/openai/metadata`                                                                 |
| Content                        | `sha256:b0162e8e3329d1a4d31c8488e677915e997528b577d96b5cd849defc46c0616f` · 2,660 bytes · 2 files                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |





## Files Manifest

| Name                           | OpenAI embeddings: run metadata                                                                       |
|--------------------------------|--------------------------------------------------------------------------------------|
| Files ID                       | [juan-de-haro/p16_gabaix_et_al_2026:file/openai_metadata](../../files/juan-de-haro--p16_gabaix_et_al_2026/openai_metadata.md)                          |
| Description                    | What each OpenAI download used and returned: input hashes, parameters, API usage, checks                                                       |
| Sources                        | OpenAI embeddings API                                              |
| Providers                      | OpenAI                                            |
| Tags                           | Embeddings, Text, Metadata                                                 |
| Path                           | `./_data/embeddings/openai/metadata`                                                    |
| Get the files                  | `chartbook path file/openai_metadata`; in Python, `assets.files("file/openai_metadata")`   |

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

