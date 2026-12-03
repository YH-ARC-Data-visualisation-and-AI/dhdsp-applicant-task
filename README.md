# Developing Health Data Science Programme: Applicant Data Task

This is the data task for applicants to the Developing Health Data Science Programme (DHDSP), a year-in-industry placement with the Yorkshire and Humber Applied Research Collaboration (ARC-YH).

The task takes about **2.5 hours**. You'll use real, open data about children in England to answer a question a local authority might ask. There is no single right answer. We're interested in how you think, how you handle real data, and how clearly you explain what you found.

You don't need to be an expert coder. Applicants from computing, engineering, psychology and the quantitative social sciences are all welcome. The assessment gives as much weight to careful reasoning and clear communication as to technical skill.

## The scenario

A local authority's children's services team writes to you:

> "Some areas seem to identify far fewer children with special educational needs than others. We worry children are missing out on support. Using public data, can you tell us whether some local authorities identify fewer children with SEND than we'd expect given how many children face disadvantage? Where should we look first?"

## Ground rules

- **Spend about 2.5 hours**, and stop at 3 hours at most. We'd rather see a careful, honest, unfinished piece than a rushed one. Tell us what you would do next, and how long you spent.
- **Use any tool you like:** Python, R, SQL, Stata, SPSS, QGIS, Excel or anything else. We will assess your reasoning, not your software choice.
- **AI tools are allowed**, but tell us what you used them for (see "What to submit").

## The task

| Part | Suggested time | What to do |
| --- | --- | --- |
| Before you start: read around the subject | ~15 min | Get to know the context: what SEN support and EHC plans are, how SEND is identified in England, and how child disadvantage is measured. You don't need to write anything up for this step. |
| A. Understand and link the data | ~45 min | Load the provided data files and join them by local authority. Report what didn't match, what was missing or suppressed, and what you did about it. |
| B. Analyse | ~45 min | Describe how SEN identification (SEN support and EHC plans) relates to child disadvantage. Make **one** chart that best answers the question. Optionally, fit a simple model and identify the local authorities that sit well below what you'd expect. |
| C. Think critically | ~25 min | In up to 300 words: what can this data tell the council, and what can't it? Consider alternative explanations, uncertainty, and the data you'd want next. |
| D. Communicate | ~20 min | Write up to 200 words for the council's children's services lead. Assume they're not an analyst. Give them a clear, proportionate answer. |

## The data

All files are in [`data/`](data/). [`data/data_dictionary.md`](data/data_dictionary.md) explains every column and links to the original sources.

| File | Source | What it contains |
| ---  | --- | --- |
| `sen_by_la.csv` | Department for Education, *Special educational needs in England* | Pupils with SEN support and EHC plans by local authority and school phase, January 2024 to 2026 |
| `child_health_by_la.csv` | OHID Fingertips | Children in relative low-income families, school readiness at the end of Reception, and premature births |
| `deprivation_by_la.csv` | MHCLG, English Indices of Deprivation 2025 | Index of Multiple Deprivation and Income Deprivation Affecting Children Index (IDACI) by local authority |

The files are as published: we have selected the relevant rows and columns but **not cleaned or joined them**. Working out how to link them is part of the task.

All the data is open, aggregate and published under the Open Government Licence. It contains no information about individuals, so no data governance approvals are needed.

## What to submit

Submit **one zip file** containing:

1. **Your code, workbook or a step-by-step log** of what you did, so that someone else could repeat it.
2. **A write-up of no more than 2 pages**, including your chart and a short data summary (below), covering Parts A to D. You can use [`DHDSP_submission_template.md`](DHDSP_submission_template.md) or the Word version, [`DHDSP_submission_template.docx`](DHDSP_submission_template.docx), as a starting point.
3. **Your final joined table as a CSV:** one row per local authority, with the columns you analysed. If you built it in Excel, save that sheet as CSV.
4. **A short statement of any AI tools you used** and what for. Using AI won't count against you. Not being able to explain your own work, or the AI prompts you used, at interview will.

### Data summary

Start your write-up with a short box or table describing your final joined table:

- **Rows:** how many local authorities are in it.
- **Join:** which column(s) you joined on, and how you checked the join worked.
- **Columns:** each variable you analysed, its source file and the time period you used.
- **Exclusions:** anything you filtered out (e.g. national rows, totals, school phases) and why.
- **Any other notes:** anything else you noticed about the final data or any missing data you noticed.

## At interview

We'll ask you to walk us through your submission, so keep your files to hand.

## How to submit and get help

<!-- TODO: add the submission route and deadline -->

If you need adjustments, such as extra time or a different format, or have questions about the task, email yharc_dhdsp@leeds.ac.uk.

## Licence

The data in `data/` is Crown copyright and published under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). See [LICENCE.md](LICENCE.md) for the attributions.
