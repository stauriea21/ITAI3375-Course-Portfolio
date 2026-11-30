# Curating Tech Job Postings for Early-Career Applicants

Sha’Rise Griggs · ITAI‑3375 Final Project

I curated 500 postings to help early-career applicants compare what listings disclose about pay, work arrangements, and location. I kept all 500 and used flags to show which details needed follow-up. A test that required salary, employment type, and country would have excluded 391 postings.

| File | What it covers |
| --- | --- |
| [Short write-up](short-write-up.md) | Project purpose, findings, and next steps |
| [Data sheet](data-sheet.md) | Source, field definitions, and limitations |
| [Validation record](validation-record.md) | Missing fields, duplicates, manual review, and filter impact |
| [Governance plan](governance-plan.md) | Access, review responsibilities, and incident response |
| [Supporting notebook](supporting-notebook.ipynb) | Loads the upstream data, samples it, and creates the curated CSV and audit summary |
| [Audit summary](audit-summary.json) | Machine-readable counts from the project export |

To recreate the CSV, open the supporting notebook in Google Colab and run it from top to bottom. The notebook loads configuration S from DataForge and samples 500 records with seed 42. An upstream file change may produce a different sample. The documented export used postings collected on August 1, 2026. The public portfolio contains the aggregate audit, project documentation, and source-to-export workflow. The row-level course export is in the separate Canvas project package while upstream redistribution terms remain unresolved.

Source credit: [DataForge](https://data.zalize.com) · [Dataset card](https://huggingface.co/datasets/zalizedata/tech-job-postings-salary-dataset)
