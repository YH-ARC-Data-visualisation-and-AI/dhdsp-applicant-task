# Data dictionary: DHDSP applicant data task

Three files in this folder, one row per local authority per measure per period, covering the 153 upper-tier local authorities in England. All three come from public, open sources (Open Government Licence v3.0). The data is aggregate, so it contains no information about individuals.

The files are as published. We have cut them down to the relevant rows and columns but **not cleaned or joined them**. Linking them is part of the task.

## sen_by_la.csv

Source: Department for Education, *Special educational needs in England*, academic year 2025/26 release. Data set: "Pupils in all schools, by type of SEN provision". Downloaded via the DfE statistics API, 3 December 2026.
https://explore-education-statistics.service.gov.uk/find-statistics/special-educational-needs-in-england

| Column | Meaning |
| --- | --- |
| time_period | Academic year of the January school census, e.g. 202526 = January 2026 |
| region_name | Government office region |
| old_la_code | DfE's 3-digit local authority number |
| new_la_code | ONS local authority code (9 characters, e.g. E08000032) |
| la_name | Local authority name |
| phase_type_grouping | School phase: Total, State-funded primary, State-funded secondary, State-funded special school |
| sen_provision | Total (all pupils), Education, health and care plan, or SEN support / SEN without an EHC plan |
| pupil_count | Number of pupils |
| pupil_percent | Percentage of all pupils in that phase. The "Total" row is always 100. |

Includes all school types: state-funded, independent and non-maintained special schools.

## child_health_by_la.csv

Source: Office for Health Improvement and Disparities (OHID), Fingertips public health profiles. Area type: Counties and UAs (from April 2023). Downloaded via the Fingertips API, 3 December 2026.
https://fingertips.phe.org.uk

Three indicators, each for its latest three time periods:

| Indicator ID | Indicator | Unit | Period |
| --- | --- | --- | --- |
| 93700 | Children in relative low-income families (under 16s) | % | Financial year |
| 90631 | School readiness: % achieving a good level of development at the end of Reception | % | Academic year |
| 91743 | Premature births (less than 37 weeks gestation) | Crude rate per 1,000 live births | 3-year rolling period |

| Column | Meaning |
| --- | --- |
| Indicator ID, Indicator Name | Which measure the row is |
| Area Code, Area Name, Area Type | The geography. Area Type is "England" for the national comparator rows. |
| Age | Age group the indicator covers |
| Time period | The period the value refers to |
| Value | The indicator value |
| Lower / Upper CI 95.0 limit | 95% confidence interval, where published |
| Count, Denominator | The numerator and denominator behind the value |
| Value note | Notes from the publisher |

## deprivation_by_la.csv

Source: Ministry of Housing, Communities and Local Government, *English Indices of Deprivation 2025*, File 11: Local Authority District summaries (upper tier).
https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025

| Column | Meaning |
| --- | --- |
| Upper Tier Local Authority District code / name (2024) | The geography |
| IMD - Average score | Population-weighted average Index of Multiple Deprivation score. Higher means more deprived. |
| IMD - Rank of average score | 1 = most deprived |
| IMD - Proportion of LSOAs in most deprived 10% nationally | Share of the area's neighbourhoods in England's most deprived tenth |
| IDACI - Average score | Income Deprivation Affecting Children Index: roughly, the share of children living in income-deprived households |
| IDACI - Rank of average score | 1 = most deprived |
