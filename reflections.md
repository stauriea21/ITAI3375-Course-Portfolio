# Reflections

## Keep missing fields visible

In the extraction lab, I had three postings and one did not include pay. I kept that field blank and retained the source reference. Three readable files were enough to try the workflow, but they did not tell me whether the rules would work on postings with multiple locations or unusual salary formats. Next time I would add remote, hybrid, and multi-location examples and record which rules failed on each one.

## Test a filter before using it

The tech job posting pilot changed how I think about cleaning data. Requiring salary, employment type, and country would have kept just 109 of the 500 records. I kept every row, added flags, and used a score to make missing fields easier to see. Next time I would compare what the filter removes in different work arrangements and countries before deciding whether any field should be required.

## Treat a small review as a first check

The census audit reviewed the first 50 rows by hand, and nine had missing fields. Reviewing the first rows made it easy to confirm the issue, but file order may affect what I saw. Next time I would keep that initial check and add a reproducible sample across groups, recording the sample size and issue counts for each group.

## Measure the work before committing to a budget

The labeling plan assumes two minutes per item. That number affects both the schedule and the budget, and hard cases may take longer when reviewers disagree or have to check a fact. I would start with the 30 planned practice items and use the observed review time, agreement, and escalation counts to update the estimate.
