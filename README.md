# SIMD 2020 – Community Needs Analysis

## Project Overview

An interactive Power BI report analysing the Scottish Index of Multiple Deprivation (SIMD 2020) across Scotland's 32 local authorities, with a particular focus on Aberdeenshire.

This independent portfolio project explores geographical inequalities and potential barriers to accessing services, supporting evidence-based community planning and resource prioritisation.

## Project Objectives

- Identify geographical concentrations of deprivation.

- Compare local authorities against the national benchmark.

- Explore education, employment and geographic access deprivation.

- Identify potential barriers to community participation.

- Communicate analytical findings through interactive dashboards.

## Data Source

Scottish Government – Scottish Index of Multiple Deprivation (SIMD 2020v2).

[Scottish Index of Multiple Deprivation 2020: data and resources](https://www.gov.scot/collections/scottish-index-of-multiple-deprivation-2020/)

The analysis covers 6,976 data zones across 32 Scottish local authorities.

## Tools and Technical Skills

- Microsoft Power BI Desktop

- Power Query

- Data Analysis Expressions (DAX)

- Data cleaning and transformation

- Dataset integration

- Data quality validation

- Interactive data visualisation

- Conditional formatting

- Dynamic analytical insights

- KPI development and benchmarking

## Methodology

- Imported SIMD ranking and indicator datasets into Power BI.

- Cleaned and transformed data using Power Query.

- Integrated datasets using the Data Zone identifier.

- Investigated data conversion errors and retained missing values as null rather than zero.

- Validated 6,976 unique data zone identifiers.

- Checked column quality across the entire dataset.

- Developed DAX measures to calculate deprivation counts and percentages.

- Applied a national benchmark of 20%.

- Created interactive council area filters and dynamic analytical summaries.

- Tested dashboard calculations and filter interactions.

## Dashboard 1 – Deprivation Overview

Provides an overview of overall deprivation across Scottish local authorities, including national comparisons and individual data zone rankings.

### Scotland

![Scotland Deprivation Overview](screenshots/01-deprivation-overview-scotland.png)

### Aberdeenshire

![Aberdeenshire Deprivation Overview](screenshots/02-deprivation-overview-aberdeenshire.png)

## Dashboard 2 – Community Needs and Barriers

Explores geographical differences across three deprivation domains: education, employment and geographic access to services.

### Scotland

![Scotland Community Needs](screenshots/03-community-needs-scotland.png)

### Aberdeenshire

![Aberdeenshire Community Needs](screenshots/04-community-needs-aberdeenshire.png)

## Key Analytical Findings

- Scotland contains 6,976 data zones, of which 1,395 fall within the most deprived 20% overall.

- Aberdeenshire contains 340 data zones, of which 9 (2.6%) fall within Scotland's most deprived 20% overall.

- These nine data zones are concentrated in Fraserburgh and Peterhead.

- Aberdeenshire is 17.4 percentage points below the national overall deprivation benchmark.

- However, 43.8% of Aberdeenshire's data zones fall within Scotland's most deprived 20% for geographic access.

- The corresponding figures are 6.2% for education and 2.1% for employment.

These findings demonstrate how relatively low overall deprivation can coexist with substantial geographical access challenges.

## Relevance to Community Service Planning

The analysis could support:

- Community Learning and Development planning.

- Investigation of potentially underserved geographical areas.

- Identification of potential barriers to participation.

- Targeted youth work and adult learning provision.

- Resource allocation and service improvement.

- Evidence-based decision-making.

## Limitations

SIMD measures relative area-based deprivation rather than individual circumstances. The percentages represent data zones, not residents.

The analysis uses SIMD 2020 data and does not directly measure current service demand, participation, waiting lists or learner outcomes.

Further analysis incorporating service-level data and community feedback would be required to establish unmet need and evaluate service effectiveness.

## Future Development

- Integrate service participation and demographic datasets.

- Explore relationships between deprivation and service accessibility.

- Investigate inequalities in learner engagement and outcomes.

- Develop additional indicators to support service planning.

## Author

**Somaia Elsheikhi**

MSc Data Science | BSc Statistics

Independent data analytics portfolio project.
Scottish Index of Multiple Deprivation 2020: data and resources
Collection of documents relating to the Scottish Index of Multiple Deprivation - a standard tool for identifying areas with relatively high levels of deprivation.
 