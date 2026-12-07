# Files: `juan-de-haro/p16_gabaix_et_al_2026:file/s12_quality_reports` - S12 quality reports


```{raw} html
<p class="cb-freshness">Files updated <time class="cb-relative-time" datetime="2026-12-07T02:31:25+00:00" title="2026-12-07 02:31 UTC">2026-12-07</time></p>
```


The quality report of each quarter of the clean S12 sample, one HTML page per
quarter, `_output/s12/YYYYQn/quality_report.html`. Written by `doit s12`
(`src/holdings_pipeline/clean_s12.py`) with the clean tables of the quarter.
Each report lists the validation checks, the rows dropped at each cleaning
step and the exceptions (unmatched CUSIPs, ownership above one, …). Open one
in a browser.


## Files


**96 files**, 1.1 MB in all: 96 `.html`.

| File | Size |
|------|------|
| `2002Q1/quality_report.html` | 15.8 KB |
| `2002Q2/quality_report.html` | 11.7 KB |
| `2002Q3/quality_report.html` | 13.2 KB |
| `2002Q4/quality_report.html` | 11.7 KB |
| `2003Q1/quality_report.html` | 11.7 KB |
| `2003Q2/quality_report.html` | 11.7 KB |
| `2003Q3/quality_report.html` | 11.7 KB |
| `2003Q4/quality_report.html` | 11.7 KB |
| `2004Q1/quality_report.html` | 13.2 KB |
| `2004Q2/quality_report.html` | 13.2 KB |
| `2004Q3/quality_report.html` | 11.7 KB |
| `2004Q4/quality_report.html` | 13.2 KB |
| `2005Q1/quality_report.html` | 11.7 KB |
| `2005Q2/quality_report.html` | 13.2 KB |
| `2005Q3/quality_report.html` | 11.7 KB |
| `2005Q4/quality_report.html` | 11.7 KB |
| `2006Q1/quality_report.html` | 11.7 KB |
| `2006Q2/quality_report.html` | 11.7 KB |
| `2006Q3/quality_report.html` | 11.7 KB |
| `2006Q4/quality_report.html` | 11.7 KB |
| `2007Q1/quality_report.html` | 11.7 KB |
| `2007Q2/quality_report.html` | 11.7 KB |
| `2007Q3/quality_report.html` | 11.7 KB |
| `2007Q4/quality_report.html` | 11.7 KB |
| `2008Q1/quality_report.html` | 13.2 KB |
| `2008Q2/quality_report.html` | 11.7 KB |
| `2008Q3/quality_report.html` | 11.7 KB |
| `2008Q4/quality_report.html` | 11.7 KB |
| `2009Q1/quality_report.html` | 11.7 KB |
| `2009Q2/quality_report.html` | 11.7 KB |
| `2009Q3/quality_report.html` | 11.7 KB |
| `2009Q4/quality_report.html` | 11.7 KB |
| `2010Q1/quality_report.html` | 11.7 KB |
| `2010Q2/quality_report.html` | 11.7 KB |
| `2010Q3/quality_report.html` | 13.2 KB |
| `2010Q4/quality_report.html` | 11.7 KB |
| `2011Q1/quality_report.html` | 11.7 KB |
| `2011Q2/quality_report.html` | 11.7 KB |
| `2011Q3/quality_report.html` | 11.7 KB |
| `2011Q4/quality_report.html` | 11.7 KB |
| `2012Q1/quality_report.html` | 13.2 KB |
| `2012Q2/quality_report.html` | 13.2 KB |
| `2012Q3/quality_report.html` | 11.7 KB |
| `2012Q4/quality_report.html` | 11.7 KB |
| `2013Q1/quality_report.html` | 11.7 KB |
| `2013Q2/quality_report.html` | 13.2 KB |
| `2013Q3/quality_report.html` | 11.7 KB |
| `2013Q4/quality_report.html` | 11.7 KB |
| `2014Q1/quality_report.html` | 11.7 KB |
| `2014Q2/quality_report.html` | 13.2 KB |

And 46 more: `assets.index("file/s12_quality_reports")` lists every one.



## Preview

The first lines of `2002Q1/quality_report.html`:

```text
<!doctype html><html lang="en"><meta charset="utf-8">
    <title>S12 2002Q1 quality report</title>
    <style>body{font:16px system-ui;max-width:1150px;margin:40px auto;
    padding:0 24px;color:#172337}h1,h2{color:#123f63}
    table{border-collapse:collapse;width:100%;margin:20px 0;font-size:14px}
    th,td{border:1px solid #dbe2ea;padding:8px;text-align:left}
    th{background:#edf4f8}.note{background:#fff5dc;padding:16px;
    border-left:4px solid #d08b00}li{margin:10px 0}</style>
    <h1>S12 2002Q1 — processing and validation</h1>
    <p class="note">S12-only contribution before the combined S12/S34
    and JKP universe filters. Status: passed_with_warnings.
    Any failed ownership check remains an unresolved data-quality exception.</p>
    
    <h2>Summary</h2><table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>metric</th>
      <th>value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>funds_with_reports_in_quarter</td>
      <td>6507</td>
    </tr>
    <tr>
      <td>selected_report_positions</td>
      <td>395732</td>
    </tr>
    <tr>
      <td>selected_fund_reports</td>
      <td>5261</td>
    </tr>
    <tr>
      <td>conflicting_source_keys</td>
      <td>0</td>
    </tr>
    <tr>
      <td>unmatched_cusip_positions</td>
      <td>4765</td>
…
```


## Reading Them

ChartBook keeps these files as they are and does not read them. In this pipeline:

```python
from chartbook import assets

paths = assets.files("file/s12_quality_reports")      # every file, sorted
table = assets.index("file/s12_quality_reports")      # path, size_bytes, sha256: a LazyFrame
```

In a pipeline that depends on this one, name it `<dependency>:file/s12_quality_reports`.


## Provenance



What this is, where it is, what made it and from what, as `index.json` records it.

| | |
|--------------------------------|--------------------------------------------------------------------------------------|
| What                           | File `juan-de-haro/p16_gabaix_et_al_2026:file/s12_quality_reports`, of pipeline `juan-de-haro/p16_gabaix_et_al_2026`     |
| Where                          | `./_output/s12/*/quality_report.html`                                                                 |
| Content                        | `sha256:c7e19866cbeaadb1e93fe72723c62c2decbc50efb8537e296a6888af1683c701` · 1,186,125 bytes · 96 files                                                               |
| Built by                       | `doit` in `juan-de-haro/p16_gabaix_et_al_2026`                                 |





## Files Manifest

| Name                           | S12 quality reports                                                                       |
|--------------------------------|--------------------------------------------------------------------------------------|
| Files ID                       | [juan-de-haro/p16_gabaix_et_al_2026:file/s12_quality_reports](../../files/juan-de-haro--p16_gabaix_et_al_2026/s12_quality_reports.md)                          |
| Description                    | The quality report of each quarter of the clean S12 sample, one HTML page per quarter                                                       |
| Sources                        | Thomson Reuters S12 mutual fund holdings, CRSP                                              |
| Providers                      | WRDS                                            |
| License                        | WRDS subscription                                                           |
| Restrictions                   | Licensed through WRDS: research by subscribers only; do not redistribute.                                                      |
| Tags                           | Validation, S12                                                 |
| Path                           | `./_output/s12/*/quality_report.html`                                                    |
| Get the files                  | `chartbook path file/s12_quality_reports`; in Python, `assets.files("file/s12_quality_reports")`   |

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

