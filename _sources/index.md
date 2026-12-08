# P16. Asset and Investor Embeddings


```{raw} html
<p class="cb-freshness">Code updated <time class="cb-relative-time" datetime="2026-12-07T18:04:50+00:00" title="2026-12-07 18:04 UTC">2026-12-07</time></p>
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


```{toctree}
:maxdepth: 1
:caption: Pipeline Dataframes 📊
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure03_rs_variance_explained.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure03_rs_variance_explained_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure09_return_comovement.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure09_return_comovement_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/frozen_valuation_quarterly.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/managed_portfolio_results.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/managed_portfolio_results_update.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/relative_valuation_results.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/return_comovement_results.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/s12_quarterly_coverage.md
cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/s12_validation_by_quarter.md
```









## Pipeline Specs
| Pipeline Name                   | P16. Asset and Investor Embeddings                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [juan-de-haro/p16_gabaix_et_al_2026](./index.md)              |
| Maintainer                      | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li               |
| Contributors                    | Juan de Haro, Shuxin Zhang, Yanne Guo, Zonglin Li |
| Repository                     | https://github.com/juan-de-haro/p16_gabaix_et_al_2026                  |
| Date of Last Code Update        | 2026-12-07 18:04:50 UTC           |
| OS Compatibility                | Windows, Linux, macOS |
| Linked Dataframes               |  [juan-de-haro/p16_gabaix_et_al_2026:figure03_rs_variance_explained](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure03_rs_variance_explained.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure03_rs_variance_explained_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure03_rs_variance_explained_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure04_variance_explained_chars_text](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure04_variance_explained_chars_text_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure04_variance_explained_chars_text_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure05_relative_valuation](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure05_relative_valuation_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure05_relative_valuation_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure06_relative_valuation_emb_plus_chars_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure06_relative_valuation_emb_plus_chars_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure07_relative_valuation_text](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure07_relative_valuation_text_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure07_relative_valuation_text_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure09_return_comovement](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure09_return_comovement.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure09_return_comovement_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure09_return_comovement_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure10_return_comovement_emb_plus_chars_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure10_return_comovement_emb_plus_chars_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure11_return_comovement_high_dim](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure11_return_comovement_high_dim_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure11_return_comovement_high_dim_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure12_managed_portfolio](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure12_managed_portfolio_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure12_managed_portfolio_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:figure13_managed_portfolio_high_dim_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/figure13_managed_portfolio_high_dim_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:frozen_valuation_quarterly](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/frozen_valuation_quarterly.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:managed_portfolio_results](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/managed_portfolio_results.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:managed_portfolio_results_update](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/managed_portfolio_results_update.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:relative_valuation_results](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/relative_valuation_results.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:return_comovement_results](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/return_comovement_results.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:s12_quarterly_coverage](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/s12_quarterly_coverage.md)<br>  [juan-de-haro/p16_gabaix_et_al_2026:s12_validation_by_quarter](cb/dataframes/juan-de-haro--p16_gabaix_et_al_2026/s12_validation_by_quarter.md)<br>  |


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

- [Figures and Tables](figures.md) shows aggregate Figures 3–7 and 9–13 for
  both periods. The research report also contains the company-level Table 2.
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

Access to the underlying WRDS data requires a subscription. The public site
shows aggregate results and documents the schemas of the private tables.
