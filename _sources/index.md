# P16. Asset and Investor Embeddings


```{raw} html
<p class="cb-freshness">Code updated <time class="cb-relative-time" datetime="2026-12-07T16:32:09+00:00" title="2026-12-07 16:32 UTC">2026-12-07</time></p>
```


Last updated: {sub-ref}`today`



A replication and update of Gabaix, Koijen, Richmond and Yogo, *Asset
Embeddings*, on S12 mutual fund holdings: the replication covers the paper's
sample, 2005Q1–2022Q4, and the update 2023Q1–2025Q4. The diagram shows
its five steps, and the [Overview](overview.md) explains each.
[About this project](#about-this-project), at the end of this page, says more.

```{image} img/pipeline_overview.png
:alt: The five steps of the pipeline: input data, preprocessing, models, embeddings and benchmarks.
:width: 100%
:target: overview.html
```

```{toctree}
:maxdepth: 1
:caption: Start here

overview
figures
benchmarks
data
```

```{toctree}
:maxdepth: 1
:caption: Project Notes

project_overview
data_validation
```



## Table of Contents

```{toctree}
:maxdepth: 1
:caption: Notebooks 📖
Example Notebook Interactive <cb/notebooks/juan-de-haro--p16_gabaix_et_al_2026/01_example_notebook_interactive>
Reducing the Cohere embeddings with UMAP (Figure 7) <cb/notebooks/juan-de-haro--p16_gabaix_et_al_2026/02_umap_cohere_embeddings>
Smaller OpenAI embeddings: truncation, the API and PCA (Figure 7) <cb/notebooks/juan-de-haro--p16_gabaix_et_al_2026/03_openai_embedding_dimensions>
Data validation: CRSP <cb/notebooks/juan-de-haro--p16_gabaix_et_al_2026/04_validate_crsp>
Data validation: JKP <cb/notebooks/juan-de-haro--p16_gabaix_et_al_2026/05_validate_jkp>
Data validation: S12 <cb/notebooks/juan-de-haro--p16_gabaix_et_al_2026/06_validate_s12>
Data validation: S34 <cb/notebooks/juan-de-haro--p16_gabaix_et_al_2026/07_validate_s34>
The data-comparison extension: S12 and S34 <cb/notebooks/juan-de-haro--p16_gabaix_et_al_2026/08_data_comparison>
```



```{toctree}
:maxdepth: 1
:caption: Pipeline Charts 📈
cb/charts.md
```

```{postlist}
:format: "{title}"
```










## Pipeline Specs
| Pipeline Name                   | P16. Asset and Investor Embeddings                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [juan-de-haro/p16_gabaix_et_al_2026](./index.md)              |
| Maintainer                      | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li               |
| Contributors                    | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li |
| Repository                     | https://github.com/juan-de-haro/p16_gabaix_et_al_2026                  |
| Pipeline Web Page               | <a href="file:///Users/juandeharo/repos/uchicago-data-pipelines-qf/p16_chartbook_outputs/docs/index.html">Pipeline Web Page</a> |
| Date of Last Code Update        | 2026-12-07 16:32:09 UTC           |
| OS Compatibility                | Windows, Linux, macOS |


**Build Commands:**
```
doit
```


## About this project

This project replicates and updates Gabaix, Koijen, Richmond and Yogo, *Asset
Embeddings*. The paper describes each firm by an **asset embedding**: a short
vector learned from which investors hold the firm. It then asks whether these
embeddings explain how firms are valued, how their returns move together, and
which firms a fund holds, compared with firm characteristics, text descriptions
and random vectors.

We rebuild the paper's figures and tables from raw data. The paper uses FactSet
holdings; we use the Thomson Reuters **S12** mutual fund holdings from WRDS,
with CRSP for prices and returns and JKP for firm characteristics. The text
embeddings come from the OpenAI and Cohere APIs, applied to firm names.

### Two periods

Every figure and table is made twice:

| | Quarters | Single cross sections | Compared with |
|---|---|---|---|
| **Replication** | 2005Q1–2022Q4, the paper's sample | 2022Q4 | the paper's values |
| **Update** | 2023Q1–2025Q4, after the paper | 2025Q4 | the paper's values |

The update's pages and files have `update` in their name.

### Where to look

- **[Figures and Tables](figures.md):** Figures 3–7 and 9–13 and Table 2,
  for both periods, each with the paper's values next to ours.
- **[Benchmarks](benchmarks.md):** the three benchmarks (relative
  valuation, return comovement, managed portfolio): what each asks, how it is
  scored, and its figures.
- **[Data](data.md):** the tables of each layer of the pipeline, from the
  clean holdings to the embeddings.
- **[Project Overview](project_overview.md):** goals, data sources and
  methodology.
- **[Data Validation](data_validation.md):** how we check each dataset
  against something we know independently.
- **Notebooks:** how Figure 7 reduces the text embeddings, and one validation
  notebook per dataset.

The written report, `reports/report.pdf`, is built with the rest of the
pipeline (see below); its LaTeX sources are in `reports/` in the
[repository](https://github.com/juan-de-haro/p16_gabaix_et_al_2026).

### Rebuilding it

`uv run doit` builds everything: the data, the embeddings, the benchmarks, the
figures, the report, this site and the tests. It needs a WRDS account and, for
the text embeddings, OpenAI and Cohere API keys. The
[README](https://github.com/juan-de-haro/p16_gabaix_et_al_2026#readme) explains
the setup and each step.

The WRDS data may be used for research by subscribers only, so this site
publishes no row-level data.
