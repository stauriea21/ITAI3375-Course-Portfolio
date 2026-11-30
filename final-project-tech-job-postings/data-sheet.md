# Data Sheet

## Motivation

The 500-record export helps early-career applicants see which job postings provide enough information to compare. DataForge compiled and presented the upstream dataset. Funding details for this source were unavailable in the project materials.

## Composition

Each row represents one job posting. The export includes 22 source fields plus seven curation fields.

| Fields | Meaning |
| --- | --- |
| `job_id`, `url`, `ats`, `ats_token` | Posting ID, source URL, applicant tracking system, and source board identifier |
| `company_name`, `company_domain`, `company_industry`, `department` | Organization, website domain, industry, and department |
| `title`, `skills`, `employment_type` | Job title, skill tags, and work type |
| `location_raw`, `city`, `country`, `is_remote` | Source location text, parsed city and country, and remote flag |
| `salary_min`, `salary_max`, `salary_currency`, `salary_period`, `salary_from_text` | Structured pay bounds, currency, pay interval, and text-extraction flag |
| `posted_at`, `scraped_at` | Reported posting date and collection timestamp |
| `has_salary`, `has_employment_type`, `has_country` | Presence of both structured salary bounds, employment type, and country |
| `passes_completeness_filter` | Whether all three presence checks pass |
| `completeness_score`, `completeness_level`, `curation_flags` | Score from zero to five, grouped score, and list of missing information |

## Collection

DataForge collected records from public applicant tracking system boards. The notebook sampled 500 records from the S configuration with seed 42. All 500 exported rows contained a posting ID, source URL, and collection timestamp. Available timestamps show collection on August 1, 2026. Individual posting status, consent details, and upstream redistribution permissions were unverified.

## Processing

I excluded rows outside the 500-record sample to keep the audit manageable and retained every sampled record in the export. I checked duplicates and missing fields and simulated a strict filter. Blank values stayed blank. The score gives one point each for a populated salary minimum, employment type, country, company industry, and company domain. Scores of four or five are high, two or three are medium, and zero or one are low. The strict filter and salary flag require both salary bounds, while the score uses the minimum alone. A user who needs both bounds should use the flag.

## Uses

The data supports comparison of reporting completeness inside this sample. Market-wide salary estimates, employer rankings, live vacancy checks, and verification of remote eligibility fall outside scope. A completeness score describes the available fields and cannot measure the quality of an opportunity.

## Distribution and maintenance

DataForge applies CC BY-NC 4.0 to its curated layer and requires attribution and a backlink. Its dataset card also says upstream terms apply to underlying data. The course export is a fixed snapshot. The public portfolio shares the workflow, documentation, and aggregate findings. Log any changes and rerun validation before replacing the course export.

[DataForge](https://data.zalize.com) · [Dataset card](https://huggingface.co/datasets/zalizedata/tech-job-postings-salary-dataset)
