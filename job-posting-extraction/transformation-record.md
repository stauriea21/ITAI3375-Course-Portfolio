# Extraction transformation record

Transformation Record

Sha'Rise Griggs | ITAI-3375 Curating Data for A.I. | October 2, 2026

Overview. For this lab, I used the sample job-posting files in the notebook and turned the information into a small structured dataset. I focused on keeping the data easy to trace back to the original file and checking what information was missing instead of treating every blank as an error.

1. What went in

I used 3 text files from the source_files folder. All 3 files were readable and usable. They contained job-posting information such as the job title, organization, location, salary when it was listed, and required skills.

2. What came out

The pipeline produced 3 structured rows, one for each source file. The job title, organization, location, skills, and source-file fields were complete for all 3 records. The pay field was complete for 2 of the 3 records. The Junior Data Analyst posting did not include a salary, so that value stayed blank.

3. What was discarded

The final schema did not keep every word from the original files. It left out labels such as “Salary:” and “Requires,” the original sentence layout and formatting, and extra wording around the skills. I kept only the fields that were needed for the questions I wanted the dataset to answer.

4. Who could be misrecorded

Job postings that use a different format could be represented badly by these rules. For example, remote jobs, hybrid jobs, or postings with more than one location may not fit the current location pattern correctly. I would change the location rule so it can recognize remote, hybrid, and multiple-location postings.

5. What failed

No files failed to process. All 3 files were extracted successfully. One pay value was missing, but that was not a pipeline failure because the original Junior Data Analyst posting did not provide salary information.

6. What I would fix first

If I had another day, I would improve the extraction rules so they can recognize more salary formats and more types of locations. I would also test the pipeline with a larger and more varied set of job postings to see where the current rules stop working well.

Accuracy and completeness note

The pipeline processed 3 out of 3 files, so the file-processing success rate was 100%. Across the selected fields, the only missing value was pay for 1 of the 3 records. Every output row kept a source-file reference, which means the results can be traced back to the original text file.
