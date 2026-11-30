# Tech job posting curation pilot

Curating Tech Job Posting Data for Applicant Decision-Making

Sha'Rise Griggs  |  Curating Data for A.I.

Section 1: Problem Framing

This project focuses on a problem that many technology job seekers run into: job postings do not always provide the same amount or quality of information. Some listings include salary, employment type, location, company details, and other useful fields, while others leave several of those fields blank. That makes it harder for a job seeker to compare opportunities quickly and decide which jobs are worth spending time on.

The specific user for this project is an early-career technology job seeker who is comparing open positions. The decision the user needs to make is whether a posting contains enough reliable information to be worth reviewing further or applying to. Without a more organized view of the data, the user may spend extra time opening incomplete listings, miss useful opportunities, or compare jobs using information that is not consistently structured.

The pilot tests a small data-curation workflow on a reproducible sample of 500 tech job postings. Instead of automatically deleting records that have missing fields, the workflow keeps the postings, checks important fields, assigns a transparent completeness score, and adds flags that explain what information is missing. The goal is not to decide whether a job is good or bad. The goal is to make the dataset easier to understand and compare while preserving useful records that might otherwise be removed by a strict filter.

Problem-framing summary

| User | Early-career technology job seeker |
| --- | --- |
| Decision | Which postings contain enough reliable information to compare or review further |
| Pilot response | Keep all records, score completeness, and flag missing information instead of deleting records automatically |

Section 2: Dataset Selection

The selected dataset is the DataForge (Zalize) Tech Job Postings with Parsed Salaries dataset.

Five dataset checks

| Check | Evidence and decision |
| --- | --- |
| License | The curated DataForge layer is licensed CC BY-NC 4.0 for academic and personal use. Attribution is required, and commercial use is handled separately. This fits a classroom pilot. |
| Provenance | The dataset states that postings were collected from public ATS job boards such as Greenhouse, Lever, Ashby, Workable, and SmartRecruiters. Each row includes a source URL and a collection timestamp, which makes the record traceable. |
| Quality | The data is usable but not spotless. In the 500-record pilot sample, many important fields were incomplete. For example, 303 records were missing structured salary values, 133 were missing employment type, 117 were missing city, and 60 were missing country. These problems give the pilot something real to audit and curate. |
| Coverage | The dataset covers technology job postings across multiple countries and work arrangements. The sample is not evenly distributed: the United States is the largest country group, and full-time jobs dominate employment type. This means the dataset is useful for the pilot but should not be treated as a perfectly representative picture of the entire job market. |
| Maintenance | The source describes the dataset as a monthly snapshot and provides collection timestamps. That is stronger than using an old fixed research file because job-posting data changes quickly. For this assignment, the pilot still uses one point-in-time sample so the results remain reproducible. |

Alternatives considered and rejected

UCI Student Performance: This was a strong and easy-to-manage option with a clear CC BY 4.0 license. I rejected it because the job-posting dataset was more directly connected to the decision problem I wanted to study and gave me a more personally meaningful curation use case.

Balanced Fake Job Postings: This option had a clear fraud label and obvious quality questions, but a balanced fraud/non-fraud sample does not reflect the natural frequency of fraudulent postings. It would also shift the project toward scam classification instead of data curation for applicant decision-making.

500-row DataForge sample repository: This looked ideal at first, but the sample file could not be loaded reliably from the repository during the project. Rather than depend on a broken file path, I used the maintained main DataForge dataset and created my own reproducible 500-record sample with random_state=42.

Selection decision

I selected the DataForge tech-job dataset because it passed the five checks well enough for an academic pilot, could be obtained and processed immediately, and contained real quality problems without requiring a large production system. The 500-record sample is small enough to inspect manually and run in one notebook session, while still being large enough to show patterns in missing data and representation.

Sources used for dataset selection

DataForge / Hugging Face, Tech Job Postings with Parsed Salaries: https://huggingface.co/datasets/zalizedata/tech-job-postings-salary-dataset

UCI Machine Learning Repository, Student Performance: https://archive.ics.uci.edu/dataset/320/student%2Bperformance

DataForge / Hugging Face, 500-row tech-job sample page: https://huggingface.co/datasets/zalizedata/tech-job-postings-salaries-sample

Section 3: Lifecycle Plan

The lifecycle plan describes how the 500-record pilot sample moves from initial appraisal through reuse. Each stage is tied to what I actually did in the notebook instead of only repeating the lifecycle stage names. The main goal is to preserve useful job postings, make quality issues visible, and avoid deleting records just because some fields are incomplete.

| Lifecycle stage | What I did for this dataset | What I did not keep / change |
| --- | --- | --- |
| Appraisal | I checked whether the dataset fit the project problem before using it. I reviewed the license, source, available fields, size, missing-data patterns, coverage, and maintenance. I also compared it with other possible datasets before selecting it. | I did not choose the student-performance or balanced fake-job datasets because they were less aligned with the applicant decision problem. I also did not rely on the broken 500-row sample repository. |
| Ingest | I loaded the smaller S configuration of the source dataset into Google Colab and converted it to a Pandas DataFrame. I then created a reproducible 500-record random sample using random_state=42 so the same pilot sample can be recreated. | I did not ingest the full dataset into the pilot workflow because the assignment calls for a small working pilot, not a production-scale system. |
| Processing | I profiled missing values, checked duplicates, manually reviewed 20 records, examined representation by remote status and country, tested the impact of a strict completeness filter, and created completeness scores and curation flags. | I did not fill missing fields with guessed values. I also did not delete incomplete postings just to make the data look cleaner. Records were kept and flagged instead. |
| Preservation | I preserved both the original sampled fields and the new curation fields in a separate curated output. The pilot exports the results as curated_tech_jobs_500.csv and saves an audit summary as audit_summary.json. | I did not overwrite the source dataset. The curated file is a separate derivative so the raw sample can still be traced and compared with the processed version. |
| Access | The notebook, curated CSV, and audit summary are intended for course review and demonstration. The output keeps the source URL field so a reviewer can trace a record back to the original job posting when that link is still available. | I did not design the pilot as a public job-search service or make claims that every posting is current. Access is limited to the academic pilot and its documented outputs. |
| Reuse | The workflow can be rerun on another sample or adapted to a newer job-posting extract. The scoring logic and flags make the curation decisions visible, so another person can understand how the output was produced. | The completeness score should not be reused as a measure of job quality, employer quality, or whether someone should apply. It only describes how complete selected structured fields are. |

The most important lifecycle decision was to keep incomplete records and document their limitations instead of dropping them. The filtering test showed that a strict rule requiring salary, employment type, and country would remove 391 of the 500 records. That result changed the pilot design: the final workflow preserves the records and adds completeness scores and flags so missing information remains visible.

Section 4: Quality Audit

I audited the 500-record pilot sample before building the curation workflow. The audit combined automated profiling with a manual review of 20 records. I checked missing values, duplicates, representation, salary completeness, and the effect of filtering decisions. The results showed that the main problem was not duplicate data; it was uneven completeness across important job-posting fields.

Automated profile

| Audit item | Finding |
| --- | --- |
| Pilot size | 500 job postings and 22 columns |
| Exact duplicate rows | 0 |
| Duplicate job IDs | 0 |
| Duplicate URLs | 0 |
| Missing structured salary | 303 records (60.6%) |
| Missing employment type | 133 records (26.6%) |
| Missing city | 117 records (23.4%) |
| Missing country | 60 records (12.0%) |
| Missing company industry | 347 records (69.4%) |
| Missing company domain | 297 records (59.4%) |

Manual review of 20 records

I manually reviewed 20 reproducibly selected postings to confirm whether the automated counts matched what a person would see. In that sample, 12 of 20 postings were missing structured salary values, 4 were missing employment type, and 4 were missing country. The manual review also found one clear posting where salary information appeared in the job title ("$125-$150/hr") even though the structured salary fields were blank. This showed why manual review matters: automated fields can miss useful information that is still present elsewhere in a record.

Representation and equity checks

| Check | Finding |
| --- | --- |
| Who is in the data? | 371 postings (74.2%) were non-remote and 129 (25.8%) were remote. The United States was the largest country group with 209 postings (41.8%). |
| Who is thin or absent? | Many countries had far fewer records than the United States, and 60 records had no country value. Employment type was also uneven: 342 were full-time, 133 were missing employment type, 11 were internships, 7 were part-time, and 7 were contract. |
| Is quality even across groups? | Structured salary was present for 37.7% of non-remote jobs and 44.2% of remote jobs. This shows that completeness was not identical across work arrangements. |
| What would my filtering remove? | A strict rule requiring salary, employment type, and country would keep only 109 records and remove 391 (78.2%). It would remove 299 of 371 non-remote jobs and 92 of 129 remote jobs, and all 60 records with missing country. |

How the audit changed the pilot

The audit changed my original approach. A simple delete-missing-records strategy would have removed most of the sample and could have reduced representation. Instead, I kept all 500 postings and created a five-point completeness score using salary, employment type, country, company industry, and company domain. The pilot produced 99 high-completeness records, 340 medium-completeness records, and 61 low-completeness records. Each record also received a curation flag explaining which fields were missing. This keeps the data usable while making its limitations visible.

Section 5: Governance Review

This review focuses on the rules and risks around using the job-posting data, including licensing, privacy, access, retention, and issues that would need to be escalated. The dataset is appropriate for this academic pilot, but using public data does not mean every future use is automatically unrestricted or risk-free.

Governance controls and decisions

| Governance area | Finding and project decision |
| --- | --- |
| License | The DataForge curated layer is licensed CC BY-NC 4.0. The dataset states: “academic/personal use, attribution + backlink required — commercial use requires a DataForge commercial license.” This project credits DataForge (data.zalize.com) and uses the data only for coursework. Upstream terms may also apply. |
| Privacy | The pilot uses job-posting and company metadata rather than applicant records. However, public job data can still contain identifying details such as company names, source URLs, ATS identifiers, or contact information. I did not perform a full legal or privacy review, so any personal contact details discovered in future versions should be minimized, flagged, or removed before wider sharing. |
| Access rules | The raw source and curated output should be used only for the class project and shared only as needed for grading or team work. The source license and attribution should travel with any shared copy. Access to any future dataset containing applicant or private account data would require stricter controls than this public-posting pilot. |
| Retention | For the pilot, I would keep the original 500-record sample unchanged for reproducibility and keep the curated CSV and audit summary as project artifacts through course evaluation. After the course, unnecessary duplicate copies should be deleted, while any retained academic copy should continue to preserve source and license information. |
| Unresolved issues / escalation | I could verify the published license and source methodology, but I cannot independently verify every upstream ATS term, whether every posting remains active, or whether all fields were collected under identical conditions. If this project were expanded beyond coursework or used commercially, I would escalate those questions to the dataset provider, the organization’s privacy/legal or data-governance contact, and the instructor or project owner before reuse. |

The governance review changes how I would reuse the pilot. I would not treat the curated file as a permanent or unrestricted job database. The project should preserve attribution, document the snapshot date, keep the raw sample for traceability, and clearly separate academic analysis from any future commercial use.

Source used for governance review

DataForge / Hugging Face, Tech Job Postings with Parsed Salaries — CC BY-NC 4.0: https://huggingface.co/datasets/zalizedata/tech-job-postings-salary-dataset

DataForge dataset page and license details: https://data.zalize.com/datasets/tech-job-postings-salary-dataset

Section 6: Responsible Data Practice

Responsible data practice was built into the pilot rather than added after the technical work. I reviewed consent, bias, privacy, and stakeholder impact using the actual 500-record sample and the decisions made in the notebook. The main principle was to make missing information visible without treating an incomplete posting as a bad job or automatically removing it.

Responsible data practice review

| Area | Project finding and decision |
| --- | --- |
| Consent | The dataset contains public job-posting information rather than applicant records. I did not collect consent directly from the people or organizations that originally published the postings, and the dataset documentation does not prove that every original poster agreed to every possible downstream use. For this class pilot, I rely on the dataset license and use the data only for academic analysis. If I wanted to reuse the data beyond that purpose, I would review the source terms again and escalate any unclear reuse or consent question before publishing or commercializing the result. |
| Bias | Representation is uneven. In the 500-record sample, 209 postings are from the United States, 129 are remote, and several countries and employment types appear only in small numbers. A strict completeness filter would have removed 391 of 500 records, including many records from smaller groups. Because of that, I kept all records and used completeness scores and flags instead of deleting incomplete postings. This reduces the chance that the curation process itself makes the dataset less representative. |
| Privacy | The pilot does not use applicant names, resumes, or other applicant records. The structured fields mainly describe jobs, companies, locations, salaries, and source URLs. However, public job descriptions can sometimes contain recruiter names, email addresses, phone numbers, or other contact details. I did not treat public availability as proof that personal contact information should be redistributed. Before sharing a larger derived dataset, I would scan free-text fields for direct personal contact information and remove or restrict it when it is not needed for the project purpose. |
| Stakeholder impact | The main stakeholders are job seekers, employers and recruiters, and the organizations that collect or redistribute job-posting data. Job seekers may benefit from clearer information about missing fields, but a completeness label could also influence them to ignore a legitimate opportunity. Employers could be affected if an incomplete posting is interpreted as low quality. For that reason, the pilot labels data completeness only; it does not score the employer, predict whether a job is good, or recommend that a person apply or not apply. |

Responsible-practice decision

The responsible choice for this pilot was to preserve uncertain or incomplete records and explain their limitations instead of silently deleting or judging them. The final output keeps all 500 postings, assigns a transparent completeness score, and lists the fields that are missing. This makes the curation decision reviewable and keeps the system focused on data quality rather than making unsupported claims about employers or job opportunities.

Planning document status: Complete. The six required sections are supported by the working 500-record pilot and its exported audit results. The presentation and peer-feedback components are completed separately.
