# Validation Record

Independent checks of the exported CSV reproduced the audit summary. Counts below refer to the fixed sample of 500 postings.

| Check | Count |
| --- | ---: |
| Exact duplicate rows, duplicate job IDs, duplicate URLs | 0 each |
| Rows with posting ID, source URL, and collection timestamp | 500 |
| Missing at least one structured salary bound | 303 |
| Missing employment type | 133 |
| Missing city | 117 |
| Missing country | 60 |
| High, medium, and low completeness | 99, 340, 61 |

## Manual spot-check

The pilot documented a 20-record review. Recreating that same sample with seed 10 shows 15 of 20 postings with at least one gap among structured salary, employment type, or country. Twelve had missing salary, four lacked employment type, and four lacked country. The counts overlap. The pilot documented one posting with an hourly pay range in the title and blank structured pay fields. That example is why I report missing structured pay separately from what a posting might say in its text.

## Coverage and filter impact

| Group | Postings | Both salary bounds present | Would be excluded by the strict filter |
| --- | ---: | ---: | ---: |
| Remote | 129 | 57 (44.2%) | 92 (71.3%) |
| Non-remote | 371 | 140 (37.7%) | 299 (80.6%) |
| Total | 500 | 197 (39.4%) | 391 (78.2%) |

The United States accounted for 209 postings. India had 33, France 21, the United Kingdom 20, and Germany 18. Sixty had no country value. All 60 would fail the strict filter. I retained incomplete rows so readers could decide which details to follow up on. The rows came from the source dataset. No synthetic postings were added.
