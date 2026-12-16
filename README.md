## Project Overview

This project investigates trends and patterns in U.S. Veterans Disability Compensation using publicly available data from Data.gov and the Department of Veterans Affairs (VA).

Using Microsoft Power BI, I combined and analyzed six fiscal years of county-level compensation data (2019–2025, excluding 2022) to explore changes in disability compensation recipients across geographic regions, age groups, gender, and disability rating categories.

The goal was to identify demographic and geographic patterns, evaluate government data quality, and develop an interactive dashboard that makes veterans' compensation trends easier to understand.

## Project Objectives

- Analyze changes in the number of disability compensation recipients over time.
- Examine the distribution of recipients across disability rating categories.
- Evaluate government data completeness, consistency, and reporting accuracy.
- Transform raw government datasets into meaningful visualizations and analytical insights.

## Data Sources & Scope

- **Source:** Data.gov – U.S. Department of Veterans Affairs.
- **Format:** CSV / Excel.
- **Time Period:** Fiscal Years 2019, 2020, 2021, 2023, 2024, and 2025.
- **Datasets:** 6 annual datasets.
- **Geographic Level:** State and county.
- **Key Variables:** Total recipients, disability rating categories, age groups, gender, state, county, and FIPS codes.
- **Data Volume:** 100,000+ rows across the original datasets.

## Data Cleaning & Preparation

- Combined six annual datasets into a consolidated dataset using Power Query.
- Standardized and prepared geographic identifiers, including state, county, and FIPS codes.
- Investigated missing values across demographic and disability rating categories.
- Created missing-data flags to identify counties with incomplete demographic or disability rating information.
- Developed validation checks to compare reported totals against demographic and disability rating breakdowns.
- Classified validation results into three categories: Match, Mismatch, and Cannot Validate.
- Preserved missing values rather than automatically treating them as zero to avoid misrepresenting government reporting data.

## Dashboard Features

The interactive Power BI dashboard includes:

- **Recipient Trends:** Tracks the total number of disability compensation recipients across fiscal years.
- **Geographic Analysis:** Uses state-level maps to visualize the geographic distribution of recipients.
- **Disability Rating Analysis:** Compares recipient distributions across disability rating categories, including 0–20%, 30–40%, 50–60%, 70–90%, and 100%.
- **Demographic Analysis:** Examines recipient distributions by age group and gender.
- **Key Performance Indicators (KPIs):** Highlights total recipients and average recipients per county-year.
- **Interactive Visualizations:** Allows users to explore different dimensions of compensation data through dashboard filters and visual comparisons.

## Key Findings & Insights

- **Increasing Recipient Population:** Total disability compensation recipients increased from approximately 4.94 million in 2019 to 6.33 million in 2025, indicating sustained growth over the analyzed period.
- **Growth in Higher Disability Ratings:** Disability ratings in the 70–100% categories demonstrated increasing recipient counts, highlighting a shift toward higher reported disability rating categories.
- **Geographic Differences:** Compensation recipients were not evenly distributed across states, with Texas, California, and Florida among the states with the largest recipient populations.
- **Data Quality Issues:** Missing demographic and disability rating information was identified across multiple counties and fiscal years.
- **Reporting Consistency:** Demographic validation checks helped identify counties where reported male and female recipient totals did not match total reported recipients.
- **Data Transparency:** The project demonstrated the importance of evaluating government data completeness and consistency before drawing conclusions from public datasets.

## Future Research & Improvements

- Investigate missing data patterns across additional fiscal years.
- Incorporate veteran population estimates to calculate recipient rates rather than relying solely on raw recipient counts.
- Examine demographic concentrations across geographic regions.
- Investigate possible relationships between disability rating distributions and geographic or demographic characteristics.
- Expand the analysis as additional VA datasets become available.

## Project Information

- **Course:** ITEC 4210 – Information Analytics
- **Project Type:** Individual Data Analytics & Business Intelligence Project
- **Primary Tool:** Microsoft Power BI
- **Data Source:** U.S. Department of Veterans Affairs / Data.gov
- **Author:** Anita Philip
<img width="2000" height="1135" alt="image" src="https://github.com/user-attachments/assets/a51f5fc0-d20b-4c37-b22e-b0976c3ebdf2" />
