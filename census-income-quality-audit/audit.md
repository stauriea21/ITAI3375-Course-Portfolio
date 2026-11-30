# Census income dataset audit

ITAI 3375 Curating Data for AI Optimization

Sharise Griggs
September 24, 2026

Dataset and audit scope

Dataset: Adult (Census Income), UCI Machine Learning Repository. The records were extracted by Barry Becker from the 1994 Census database. The published task is to predict whether a person earns more than $50,000 per year. I audited the 32,561-row training file with 15 columns. I used a public CSV copy of the UCI file because it already includes column names.

Source used in notebook: https://raw.githubusercontent.com/pooja2512/Adult-Census-Income/master/adult.csv

Official source: https://archive.ics.uci.edu/dataset/2/adult

Manual sample

I manually read the first 50 records in the CSV. Nine of the 50 records had at least one missing field. Seven had missing workclass and occupation, and two had missing native country. This was a spot-check, not a random sample, so I used it to confirm the problem was visible in real rows. I did not use 9 out of 50 as the overall missing-data rate.

Seven quality dimensions

1. Completeness. Occupation has 1,843 missing values (about 5.7%), workclass has 1,836 (about 5.6%), and native country has 583 (about 1.8%). Occupation matters most because type of work can be an important input for predicting income. Deleting all incomplete rows without checking the pattern could create more bias.

2. Uniqueness. The file has 24 exact duplicate rows, about 0.07%. There is no unique person or row ID. Because of that, I cannot prove whether an exact duplicate is an accidental duplicate or two different people with the same recorded values.

3. Validity. The numeric ranges include age 17 to 90, hours per week 1 to 99, and capital gain up to 99,999. The 99,999 value needs caution because Census income variables can use fixed limits/top-coding. I would document it as capped and not assume it is an exact uncapped amount.

4. Consistency. The case-and-space check did not find duplicate text categories caused by capitalization or extra spaces in this CSV. The category spellings should stay exactly as published. The question-mark missing marker was converted to a real missing value when the data loaded.

5. Representation. The file is 66.9% male and 33.1% female. The 1994 U.S. resident population was close to half male and half female, so the unweighted training file is much more male-heavy. Race coverage is also uneven: White has 27,816 rows, while Amer-Indian-Eskimo has 311 and Other has 271. These small groups are thin for separate model testing.

6. Timeliness. The data is from 1994, so it is about 32 years old in 2026. It is useful for learning and historical research, but I would not use it to make current income or workforce decisions. For a current-use income model, I would want recent data, roughly within the last five years, and I would test for data drift.

7. Traceability. I can trace the dataset to UCI and the 1994 Census source, but I cannot trace one released row back to an original Census response. The public file has no source-record ID, so record-level traceability is limited.

Four equity and coverage checks

Sex coverage: Male: 21,790 rows (66.9%). Female: 10,771 rows (33.1%). The raw row split is not close to the overall 1994 population split.

Income label rate by sex: 30.6% of male records are labeled >50K, compared with 10.9% of female records. This is a large historical label difference. It does not prove that sex caused income, but a model could learn the pattern.

Race coverage: White: 85.4%, Black: 9.6%, Asian-Pac-Islander: 3.2%, Amer-Indian-Eskimo: 1.0%, Other: 0.8%. The smallest groups may not support stable group-specific evaluation.

Income label rate by race: The >50K rate ranges from about 9.2% for Other and 11.6% for Amer-Indian-Eskimo to 26.6% for Asian-Pac-Islander and 25.6% for White. These are patterns in a historical filtered dataset, not claims about what any group should earn.

Important limit: the dataset includes fnlwgt, which is a Census sampling-weight field. Raw row percentages should not be treated as exact population estimates. Population claims should use the weights, and model results should be checked separately by group.

Three biggest findings

Prioritized remediation plan

| Problem | How bad | Fix | Owner | Effort | Accepted limit |
| --- | --- | --- | --- | --- | --- |
| Data is from 1994 | Very high for current use | Use recent data and test for drift before a current model is released | Data owner + data science team | High | Current-use source should be about 5 years old or newer unless there is a documented reason |
| Missing occupation/workclass (~5.6%) | High | Investigate why values are missing. Keep an Unknown flag or use validated imputation instead of silently deleting rows | Data engineer + data steward | Medium | Less than 1% missing in a critical predictor, or missingness must be modeled and documented |
| Thin group coverage and raw unweighted comparisons | High | Use fnlwgt for population estimates. Evaluate model performance separately by sex and race | Data scientist + Responsible AI reviewer | Medium | At least 500 rows for a separately reported subgroup, or clearly mark the metric as unstable |
| Large historical label gaps by sex/race | High risk for modeling | Test error rates by group and complete a fairness review before deployment | ML team + Responsible AI reviewer | Medium | No deployment until the team defines and meets a documented group-error-gap threshold |
| 24 exact duplicate rows | Low | Verify and remove exact duplicates unless they can be shown to be separate valid records | Data engineer | Low | 0 unexplained exact duplicates after cleaning |
| capital.gain reaches 99,999 | Medium | Treat it as capped/top-coded unless the source codebook proves it is exact | Data steward + data scientist | Low | 0 undocumented capped or sentinel values treated as ordinary measurements |

What I would leave alone

I would leave the valid age range, hours-per-week range, and the published category spellings alone because I did not find evidence that they are entry errors. I would also keep rare race groups instead of deleting them. Removing them would make representation worse. I would flag their small sample sizes and avoid making strong conclusions from a very small group.

What I checked and what I could not check

I audited 32,561 rows and 15 columns. I ran automated checks for missing values, duplicates, numeric ranges, text consistency, and group representation. I manually reviewed 50 rows and found 9 rows with at least one missing field. I completed four equity/coverage checks and made three focused visualizations.

I did not try to identify individual people. I could not trace one row to an original Census response because the public file does not contain a source-record ID. I also could not treat the raw race and sex shares as exact U.S. population shares without applying the fnlwgt sampling weights. I documented those limits instead of guessing.

References

Sources: UCI Machine Learning Repository, Adult dataset (archive.ics.uci.edu/dataset/2/adult); U.S. Census Bureau, 1990–1994 population estimates; IPUMS CPS capital-gain documentation; public CSV used by the notebook (raw.githubusercontent.com/pooja2512/Adult-Census-Income/master/adult.csv).
