# Résumé screening governance plan

Sha’Rise Griggs  |  ITAI-3375: Curating Data for A.I.  |  November 5, 2026

Project: FairScreen AI — a hypothetical résumé-screening assistant

1. Project, Data, and People

FairScreen AI is a proposed tool for a fictional Houston company called Bayou Tech Services. The company receives many applications for entry-level IT support jobs. The AI would read résumés, identify job-related skills such as troubleshooting, customer service, and computer knowledge, and recommend applications for a recruiter to review. It would not make the final hiring decision or automatically reject anyone. A person would review all applicants before any rejection decision.

The system would use only application information needed for hiring: résumé text, work history, job-related certifications, skills, and the posted job requirements. It would also store the AI score, a short explanation of the recommendation, the model version, review outcome, and access logs. Names and contact information would be stored separately from the scoring data when practical. Voluntary demographic information, if lawfully collected for fairness testing, would be restricted to authorized auditors and never used to score applicants.

People involved include job applicants, recruiters, the hiring manager, the AI engineer, a privacy/security officer, and a compliance lead. Main risks are an unfair score, an incorrect résumé reading, exposure of personal information, or a recruiter trusting the AI without checking its explanation.

2. Regulatory Mapping and Project Policies

This plan assumes a private employer with operations in Houston, Texas, and a résumé-only tool (no AI video interviews). Law applicability would be checked again if the employer changes location, hiring practices, or data collection.

| Rule or standard | Why it matters for this dataset | Action in this plan |
| --- | --- | --- |
| Title VII / EEOC selection rules | Résumé rankings may disadvantage protected groups even if the tool does not intentionally use race or sex. | Check selection-rate differences, investigate unexplained gaps, and rely on job-related criteria only. |
| Americans with Disabilities Act (ADA) | A résumé parser might misread alternative formats or penalize employment gaps linked to disability. | Offer accessible application methods and human review or accommodation requests. |
| New York City Local Law 144 (conditional) | If this tool qualifies as an AEDT and is used for covered NYC hiring, special obligations apply. | Before covered NYC use: independent bias audit within the required year, publish audit summary, and give required advance notice. |
| Company privacy and security policies | Résumés contain names, email addresses, work history, and other personal information. | Limit access, encrypt stored and transmitted data, set retention rules, and record access. |

My proposed policies are: (1) no fully automatic rejection; (2) use job-related scoring criteria approved by the hiring manager; (3) prohibit use of names, photos, age clues, or protected-trait predictions for scoring; (4) give applicants a contact for questions and accommodations; (5) restrict access to résumés; and (6) review the system after model changes. These are project safeguards, not claims that every item is required by a specific law.

3. Named Roles and Decision Rights

| Role owner | Responsibility and decision authority |
| --- | --- |
| Recruiting Lead — Maya Chen | Approves job criteria; reviews every applicant decision; can override any AI recommendation with a written reason. |
| Hiring Manager — Daniel Ortiz | Confirms essential job skills; chooses interview candidates after human review; cannot change the scoring rules alone. |
| AI Engineer — Jordan Lee | Tests résumé extraction and model performance; can recommend fixes but cannot authorize deployment. |
| Compliance Officer — Taylor Brooks | Approves fairness checks and deployment from a compliance perspective; may halt use when legal risks appear. |
| Security Officer — Alexis Reed | Controls data access and investigates security alerts; may suspend the system after a suspected breach. |
| HR Director — Morgan Patel | Accountable owner; signs final launch approval only after compliance, security, and recruiting sign-offs. |

4. Audit Checkpoints Across the AI Lifecycle

| When | What is checked | Evidence / pass rule |
| --- | --- | --- |
| Before data use | Confirm lawful source, required fields, permissions, missing values, and duplicates. | Data inventory and sample report; no unnecessary sensitive fields in scoring input. |
| Before model launch | Test parsing accuracy and scoring on held-out sample résumés; compare group selection rates where lawful data exists. | Testing log with numerator/denominator for every group; examine material gaps before launch. |
| Before deployment | Verify recruiter override, accessibility route, security controls, and required notices. | Signed launch checklist from Recruiting, Compliance, Security, and HR. |
| Monthly after launch | Review erroneous rankings, applicant complaints, overrides, and security access logs. | Monthly audit note with issues, owners, due dates, and outcomes. |
| After model or criteria changes | Repeat accuracy, fairness, and access-control tests before using the update. | Version record and new approval; rollback if checks fail. |

For a real audit I would sample 40 hypothetical applications and record exactly how many had parsing or ranking problems. For example, if 6 of 40 had errors, the error rate would be 6/40 = 15%. This is only an illustration; no actual applicant data was tested for this class exercise. If demographic group counts are too small for reliable comparisons, the report would say so rather than claim the model is fair.

5. Short Incident Response Procedure

Example incident: A recruiter reports that FairScreen AI gives lower scores to résumés with employment gaps, despite applicants having the required skills. These are proposed internal response targets, not legal notification deadlines.

| Target time | Required action / owner |
| --- | --- |
| 0–1 hour | Recruiting Lead pauses AI ranking for the affected job and alerts Compliance and the AI Engineer. Recruiters switch to manual review. |
| Within 4 hours | AI Engineer preserves the model version, inputs, outputs, and logs; Security Officer checks whether personal data was exposed. |
| Within 24 hours | Compliance Officer assesses affected applicants, bias risks, and applicable legal notice requirements. HR Director decides whether all AI use must stop. |
| Within 48 hours | Recruiting Lead re-reviews affected applications manually and corrects decisions when needed; applicant communications are approved by HR and Compliance. |
| Within 5 business days | AI Engineer proposes a fix and reruns accuracy/fairness tests. Compliance and Security approve checks before HR authorizes restart. |
| Within 10 business days | Compliance Lead closes the incident report or documents unresolved actions, an owner, and a follow-up date. |

The incident record must include discovery time, number of affected applicants, evidence, responsible person, decisions changed, notifications if required, and final status. The team must not delete evidence or restart the model just because the problem seems smaller.

6. Conclusion and Honest Limitations

My main conclusion is that a résumé-screening AI system should support recruiters, not replace their judgment. It could make reviewing applications faster, but speed would not matter if qualified applicants were unfairly screened out. Clear job-related rules, human review, named decision-makers, routine audits, and a short incident procedure help make the system safer and easier to explain.

This is a planning exercise using a fictional company, roles, dataset, and incident. I did not build the tool, run an actual bias audit, inspect real résumés, or verify any company’s legal compliance. Before a real launch, the company would need legal review, real testing, and evidence that the safeguards work.

References

U.S. Equal Employment Opportunity Commission. Employment Tests and Selection Procedures. https://www.eeoc.gov/laws/guidance/employment-tests-and-selection-procedures

U.S. Equal Employment Opportunity Commission. U.S. EEOC and U.S. Department of Justice Warn Against Disability Discrimination (2022). https://www.eeoc.gov/newsroom/us-eeoc-and-us-department-justice-warn-against-disability-discrimination

New York City Department of Consumer and Worker Protection. Automated Employment Decision Tools. https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page

New York City Department of Consumer and Worker Protection. Automated Employment Decision Tools: Frequently Asked Questions. https://www.nyc.gov/site/dca/businesses/faq-automated-employment-decision-tools.page
