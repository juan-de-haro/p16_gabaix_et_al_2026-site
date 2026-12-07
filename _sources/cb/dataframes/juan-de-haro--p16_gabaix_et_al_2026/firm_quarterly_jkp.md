# Dataframe: `juan-de-haro/p16_gabaix_et_al_2026:firm_quarterly_jkp` - JKP firm characteristics


```{raw} html
<p class="cb-freshness">Data updated <time class="cb-relative-time" datetime="2026-12-07T05:17:17+00:00" title="2026-12-07 05:17 UTC">2026-12-07</time></p>
```


Layer 2 of the pipeline (`design/02_data_processing.md`): the firm
characteristics of Jensen, Kelly and Pedersen (JKP, *Is There a Replication
Crisis in Finance?*), US stocks from CRSP, aggregated from stocks to firms
(`permco`) at each quarter end of the sample. One file holds every quarter.
Built by `doit jkp` (`src/holdings_pipeline/pull_jkp.py`, then `clean_jkp.py`),
from `contrib_global_factor.global_factor` on WRDS.

The tables keep **every** JKP firm, micro and nano caps, firms with missing or
non-positive book equity and firms with missing characteristics included.
Values are **not winsorized**: the sample filters are applied by layer 3
(the `preprocessed_*` dataframes) and each benchmark winsorizes.

### `firm_quarterly_jkp`: the characteristics of the paper

| Column | Description |
|---|---|
| `quarter`, `permco` | Key |
| `me`, `log_me` | Market equity, millions of USD |
| `be`, `log_be` | Book equity, millions of USD |
| `log_be_me` | Log book-to-market |
| `at_gr1` | Asset growth |
| `gp_at` | Profitability |
| `ret_12_1` | Momentum |
| `div_at` | Dividends to assets |
| `beta_60m` | Market beta |
| `size_grp` | Largest JKP size group of the firm's stocks |

### `firm_quarterly_jkp_full`: all 153 main characteristics

`quarter`, `permco` and the 153 main JKP characteristics listed in
`data_manual/jkp_153_characteristics.csv`. Same firms as `firm_quarterly_jkp`;
used by Figure 4, Panel B.



## DataFrame Glimpse

```text
Rows: 383033
Columns: 13
$ quarter   <datetime[ns]> 2005-03-31 00:00:00, 2005-03-31 00:00:00, 2005-03-31 00:00:00, 2005-03-31 00:00:00, 2005-03-31 00:00:00
$ permco             <i64> 5, 7, 25, 29, 33
$ me                 <f64> 64.56021, 34300.11879, 9163.80135, 36820.08701, 6588.65515
$ log_me             <f64> 4.167598276744507, 10.44290409641334, 9.12301636612324, 10.513798817902147, 8.79310453231546
$ be                 <f64> 86.109, 5076.0, 3450.558, 4460.6, 1714.786
$ log_be             <f64> 4.45561393558757, 8.53227882883428, 8.14629123607748, 8.40303856511386, 7.4470435704730935
$ log_be_me          <f64> 0.28801565884306246, -1.9106252675790625, -0.9767251300457644, -2.11076025278829, -1.3460609618423707
$ at_gr1             <f64> 0.04867770165250085, 0.1812179016874542, 0.1205421212632998, 0.12351664204517879, 0.04413358632182797
$ gp_at              <f64> 0.02211220689865935, 0.299192546583851, 0.04433356379874023, 0.4231875648180156, 0.396419273945558
$ ret_12_1           <f64> -0.00331107124663066, 2.3180452771424584, 0.09382325088617494, -0.05186636257110233, 0.01495954525686116
$ div_at             <f64> 0.003041357044946252, 0.0, 0.00711284291950134, 0.04497752975455577, 0.006769371809265623
$ beta_60m           <f64> 0.8902689063954976, 1.86478159904266, 0.2535988123976234, -0.130587144559623, 0.279295826296907
$ size_grp           <str> 'nano', 'mega', 'mega', 'mega', 'large'


```



## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | Dataframe `juan-de-haro/p16_gabaix_et_al_2026:firm_quarterly_jkp`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_data/clean/jkp/firm_quarterly_jkp.parquet`                                                                 |
| Content                        | `sha256:681ed84ac15b1a8bdf815b82867b06bd5e01a8327bd477cad801a83274bff5b0` · 30,161,064 bytes · 383,033 rows · 13 columns                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |
| Series                         | 12 columns documented                                             |





## Dataframe Manifest

| Dataframe Name                 | JKP firm characteristics                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [firm_quarterly_jkp](../juan-de-haro--p16_gabaix_et_al_2026/firm_quarterly_jkp.md)                                       |
| Sources                        | JKP Global Factor Data, CRSP                                          |
| Providers                      | WRDS                                        |
| Provider Links                 | https://wrds-www.wharton.upenn.edu/                                   |
| Tags                           | Firm Characteristics, Jkp, Layer 2                                             |
| Access Types                   | WRDS subscription                                      |
| How is data pulled?            | WRDS PostgreSQL: contrib_global_factor.global_factor (doit jkp)                                                   |
| Data available up to (min)     | 2025-12-31 00:00:00                                                             |
| Data available up to (max)     | 2025-12-31 00:00:00                                                             |
| Dataframe Path                 | `./_data/clean/jkp/firm_quarterly_jkp.parquet`                                                        |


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

