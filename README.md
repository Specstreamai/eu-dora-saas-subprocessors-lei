# EU DORA SaaS subprocessors with GLEIF LEI

[![SpecStream Authority](https://api.specstream.ai/v1/badge/authority?domain=specstream.ai)](https://specstream.ai/tools/backlink-checker?domain=specstream.ai)

SpecStream, the live web data engine.

10,000 live pairs of a software company and a subprocessor it names on its own public subprocessor page, each subprocessor matched to its legal entity in the GLEIF register: Level 1 LEI, legal name, country, registration status, and the Level 2 ultimate parent LEI where GLEIF records one. Every row links to the page it was read from.

Financial entities under DORA, Regulation (EU) 2022/2554, file a Register of Information that names each ICT provider and the subcontractors behind it by LEI (ITS Regulation (EU) 2024/2956, templates B_05.01 and B_05.02). This sample is that fourth party layer, ready to join on LEI.

## In numbers

| | |
|---|---|
| Pairs | 10,000 |
| Software companies | 4,724 |
| Distinct subprocessor LEIs | 894 |
| Pairs with an ultimate parent LEI | 3,242 |
| Pages read | November 11 to December 2, 2026 |

## Columns

| Column | What it holds |
|---|---|
| company, company_domain | Software company that publishes the subprocessor list |
| company_lei, company_legal_name | The company's own LEI and legal name, where GLEIF holds one |
| subprocessor, subprocessor_as_printed | Subprocessor under one name across all companies, and as the page prints it |
| service | What the subprocessor does for the company, as the page says |
| processing_location, processing_countries | Where it processes data, as printed and as country codes |
| subprocessor_lei, subprocessor_legal_name | GLEIF Level 1 LEI and legal name of the subprocessor |
| subprocessor_lei_country, subprocessor_lei_status | Legal jurisdiction and LEI registration status |
| subprocessor_ultimate_parent_lei | GLEIF Level 2 ultimate parent LEI |
| first_seen, last_seen | First and latest date SpecStream read the pair on the page |
| source_url | The company's subprocessor page |

## Live lookup, API and monitor

* Free check for any vendor: https://specstream.ai/tools/dora-subprocessor-check
* API: `GET https://api.specstream.ai/v1/data/dora/subprocessors` returns a company's subprocessors with LEI and parent LEI as JSON or as ESA B_05.01 and B_05.02 CSV rows, $0.05 per lookup. Every account starts with $2 of credit: https://specstream.ai/signup
* Subprocessor Monitor: a weekly add and drop diff for a vendor, from $299 a month: https://specstream.ai/subprocessor-monitor
* The full directory: https://specstream.ai/data/subprocessors

## EU compliance: DORA, NIS2 and the EU AI Act

* NIS2 supplier monitoring: [specstream.ai/nis2-vendor-monitoring](https://specstream.ai/nis2-vendor-monitoring)
* EU AI Act vendor inventory: [specstream.ai/eu-ai-act-vendor-inventory](https://specstream.ai/eu-ai-act-vendor-inventory)
* DORA Register of Information API, $0.05 a lookup: [specstream.ai/dora-api](https://specstream.ai/dora-api)
* Sample EU vendor register, 25 rows as CSV: [eu-vendor-register-sample-25.csv](https://specstream.ai/downloads/eu-vendor-register-sample-25.csv)
* Open datasets with a DOI on Zenodo: [SaaS AI subprocessors and trust center graph 2026](https://zenodo.org/records/24808877), [SaaS tech churn and vendor switching signals 2026](https://zenodo.org/records/24810779)

## Sources and license

Subprocessor pages published by each company, read by SpecStream; legal entity data from the GLEIF Golden Copy (Level 1 and Level 2), CC0. This sample is released under CC BY 4.0: credit SpecStream (https://specstream.ai).
