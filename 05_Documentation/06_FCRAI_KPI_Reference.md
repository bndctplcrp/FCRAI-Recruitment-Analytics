# 06\_FCRAI\_KPI\_Reference

# FCRAI — KPI REFERENCE

**Document ID:** 06\_FCRAI\_KPI\_Reference  
**Project:** FastCash Recruitment Analytics & Intelligence (FCRAI)  
**Platform:** Microsoft Power BI  
**Primary Data Source:** Applicants\_Final  
**Document Version:** 1.1  
**Original Date:** November 17, 2026  
**Last Updated:** November 27, 2026  
**Prepared By:** Benedict V. Policarpio  
**Document Status:** Implemented Measures Documented — Final KPI Validation Pending

---

## 1. Purpose

This document defines the Key Performance Indicators (KPIs), supporting analytical measures, calculation methods, conditional formatting rules, and dynamic analytical summaries implemented in the FCRAI Power BI report.

It establishes consistent analytical definitions to ensure that recruitment outcomes, hiring conversion, interview coverage, screening outcomes, and recruitment performance are interpreted correctly.

The document is aligned with the implemented three-page Power BI dashboard, the exported DAX measure inventory, and the documented data preparation workflow.

The objectives of this document are to:

- Establish standardized recruitment KPI definitions.
- Document implemented DAX calculations.
- Identify the source tables and fields used in analytical calculations.
- Document filter context and reporting-date behavior.
- Define recruitment performance comparison rules.
- Document data quality measures and limitations.
- Establish KPI validation and reconciliation requirements.
- Maintain traceability between business questions, measures, and dashboard visuals.

---

## 2. KPI Calculation Principles

### 2.1 General Calculation Rules

| Principle | Definition |
| --- | --- |
| Analytical Grain | One retained application record in Applicants\_Final |
| Application Counting | Count application records rather than distinct individuals |
| Hired Classification | RecruitmentStatus equals HIRED |
| Primary Reporting Date | ApplicationDate |
| Date Dimension | DimDate |
| Filter Context | Applicable slicers, visual filters, page filters, and report filters |
| Missing Values | Preserve missing values unless a documented transformation specifies otherwise |
| Deduplication | Use the documented five-field application-level key |
| Minimum Application Volume | 30 applications for selected performance comparisons |
| Zero-Denominator Treatment | Implemented DIVIDE measures return zero |
| Data Quality Treatment | Identify and document unreliable records rather than fabricate replacement values |

### 2.2 Application-Level Counting

The Total Applications measure counts rows in Applicants\_Final.

The implemented measure does not apply a separate eligibility condition beyond the applicable filter context.

Consequently, the reliability of application counts depends on the suitability of records retained during data preparation and deduplication.

Multiple applications submitted by the same person may remain when they represent legitimate separate applications.

### 2.3 Hiring Rate Interpretation

Hiring Rate represents the proportion of retained application records currently classified as hired.

It does not necessarily represent:

- The percentage of unique applicants hired.
- Hiring activity occurring during the selected calendar month.
- Hiring target achievement.
- Verified sequential recruitment-stage conversion.

Because the reported date relationship uses ApplicationDate, selected-period hiring metrics generally describe the outcomes of applications submitted during that period.

### 2.4 Percentage Calculations

Percentage measures return decimal ratios in DAX.

Power BI percentage formatting converts these ratios into percentage displays.

The implemented DIVIDE expressions use zero as their alternate result when the denominator is zero or blank.

This differs from the blank-result behavior proposed in the Project Charter v1.2 and requires documentation alignment or a future measure revision.

---

## 3. Power BI Model and Dashboard Overview

### 3.1 Model Inventory

| Table | Classification | Measures |
| --- | --- | --- |
| Applicants\_Final | Primary recruitment analytical table | 25 |
| DimDate | Date dimension | 0 |
| RecruitmentStages | Supporting recruitment-stage table | 1 |
| DataQualityFields | Supporting data quality table | 1 |
| Total | Four visible model tables | 27 |

The provided measure inventory contains 27 measures with a Valid metadata state.

A Valid metadata state does not independently establish that the calculated results are correct or that every measure is actively used in the dashboard.

### 3.2 Measure Classification

| Measure Category | Number of Measures |
| --- | --- |
| Core Recruitment KPIs | 3 |
| Recruitment Funnel and Interview Metrics | 7 |
| Data Quality Measures | 6 |
| Performance Evaluation Measure | 1 |
| Dynamic Analytical Summaries | 3 |
| Conditional Formatting Measures | 7 |
| Total | 27 |

### 3.3 Implemented Dashboard Pages

| Page | Dashboard Title | Analytical Purpose |
| --- | --- | --- |
| 1 | Recruitment Overview | Monitor recruitment volumes, hiring outcomes, and overall trends |
| 2 | Recruitment Funnel Analysis | Evaluate recorded interview coverage, unsuccessful applications, and screening feedback |
| 3 | Recruiter & Branch Performance | Compare hiring rates across branches, areas, positions, and recruiters |

### 3.4 Dashboard Slicer Configuration

| Slicer | Page 1 | Page 2 | Page 3 |
| --- | --- | --- | --- |
| Year | Yes | Yes | Yes |
| Month | Yes | Yes | Yes |
| Branch | Yes | Yes | Yes |
| Position | No | Yes | No |
| Recruiter | No | No | Yes |

The slicer configuration is based on the latest exported dashboard PDF.

Slicer interactions, synchronization settings, and additional hidden filters require verification in the actual Power BI report.

---

## 4. Recruitment Overview KPIs

### KPI-001 — Total Applications

**Home Table:** Applicants\_Final

**Business Definition:** Total number of retained application records within the applicable filter context.

**Calculation:** Count rows in Applicants\_Final.

**Implemented DAX:**

```
Total Applications =
COUNTROWS(Applicants_Final)
```

**Data Type:** Integer

**Observed Dashboard Value:** 10,445

**Applicable Pages:**

- Page 1 — Recruitment Overview
- Page 2 — Recruitment Funnel Analysis
- Page 3 — Recruiter & Branch Performance

**Validation Method:** Compare against the final deduplicated Excel dataset using equivalent filtering conditions.

**Limitation:** The measure counts application records, not unique individuals. COUNTROWS may return blank when no records remain in the filter context.

---

### KPI-002 — Total Hired

**Home Table:** Applicants\_Final

**Business Definition:** Total number of retained application records currently classified as hired.

**Implemented DAX:**

```
Total Hired =
CALCULATE(
    COUNTROWS(Applicants_Final),
    Applicants_Final[RecruitmentStatus] = "HIRED"
)
```

**Data Type:** Integer

**Observed Dashboard Value:** 479

**Applicable Pages:** Pages 1, 2, and 3.

**Validation Method:** Compare against the number of HIRED records in Applicants\_Final under equivalent filters.

**Limitations:**

- A hiring date is not required by the implemented calculation.
- Conflicting statuses within duplicate groups may affect the result.
- The measure does not count distinct hired individuals.
- The calculation applies a HIRED filter to RecruitmentStatus, which can replace an existing direct filter on that same column.

---

### KPI-003 — Hiring Rate

**Home Table:** Applicants\_Final

**Business Definition:** Proportion of retained application records classified as hired.

**Formula:**

Hiring Rate = Total Hired ÷ Total Applications × 100

**Implemented DAX:**

```
Hiring Rate =
DIVIDE(
    [Total Hired],
    [Total Applications],
    0
)
```

**Data Type:** Decimal Number

**Display Format:** Percentage

**Observed Dashboard Value:** 4.59%

**Independent Arithmetic Check:**

479 ÷ 10,445 × 100 = 4.59% (rounded)

**Applicable Pages:**

- Page 1 — Recruitment Overview
- Page 3 — Recruiter & Branch Performance

**Limitations:**

- Returns zero when the denominator is zero or blank.
- Does not measure hiring-date-based conversion.
- Does not automatically exclude records containing data quality anomalies.
- Must be interpreted alongside application volume.

---

## 5. Recruitment Funnel and Interview Metrics

The Recruitment Funnel Analysis page uses recorded interview dates and recruitment statuses to summarize the recruitment process.

The measures describe interview-stage coverage and recorded stage-count ratios.

They do not independently establish verified sequential applicant progression.

### KPI-004 — Initial Interviews

**Home Table:** Applicants\_Final

**Definition:** Number of application records containing a nonblank InitialInterviewDate.

**Implemented DAX:**

```
Initial Interviews =
CALCULATE(
    COUNTROWS(Applicants_Final),
    NOT ISBLANK(Applicants_Final[InitialInterviewDate])
)
```

**Observed Dashboard Value:** 519

**Filter Context:** Position = BRANCH OIC2; displayed Year, Month, and Branch slicers set to All.

**Limitation:** A populated date does not independently establish that the interview occurred correctly or in chronological order.

---

### KPI-005 — Second Interviews

**Home Table:** Applicants\_Final

**Definition:** Number of application records containing a nonblank SecondInterviewDate.

**Implemented DAX:**

```
Second Interviews =
CALCULATE(
    COUNTROWS(Applicants_Final),
    NOT ISBLANK(Applicants_Final[SecondInterviewDate])
)
```

**Observed Dashboard Value:** 152

**Historical Reference:** 3,018 from the earlier KPI Reference.

**Filter Context of Current Observation:** Position = BRANCH OIC2.

**Limitation:** The measure does not require a recorded initial interview before counting a second interview.

---

### KPI-006 — Final Interviews

**Home Table:** Applicants\_Final

**Definition:** Number of application records containing a nonblank FinalInterviewDate.

**Implemented DAX:**

```
Final Interviews =
CALCULATE(
    COUNTROWS(Applicants_Final),
    NOT ISBLANK(Applicants_Final[FinalInterviewDate])
)
```

**Observed Dashboard Value:** 77

**Historical Reference:** 1,332 from the earlier KPI Reference.

**Filter Context of Current Observation:** Position = BRANCH OIC2.

**Limitation:** The calculation does not require verified completion of earlier recruitment stages.

---

### KPI-007 — Initial Interview Coverage Rate

**Home Table:** Applicants\_Final

**Definition:** Proportion of retained application records containing an initial interview date.

**Formula:**

Initial Interviews ÷ Total Applications × 100

**Implemented DAX:**

```
Initial Interview Coverage Rate =
DIVIDE(
    [Initial Interviews],
    [Total Applications],
    0
)
```

**Observed Dashboard Value:** 99.2%

**Calculation Check:**

519 ÷ 523 × 100 = 99.2% (rounded)

**Historical Reference:** 96.81%

**Interpretation:** Measures recorded initial interview coverage, not confirmed interview attendance.

---

### KPI-008 — Second-to-Initial Ratio

**Actual Measure Name:** Second to Initial Ratio

**Home Table:** Applicants\_Final

**Definition:** Ratio of recorded second interviews to recorded initial interviews.

**Implemented DAX:**

```
Second to Initial Ratio =
DIVIDE(
    [Second Interviews],
    [Initial Interviews],
    0
)
```

**Observed Dashboard Value:** 29.3%

**Calculation Check:**

152 ÷ 519 × 100 = 29.3% (rounded)

**Historical Reference:** 29.85%

**Limitation:** This is an aggregate stage-count ratio rather than a verified progression rate.

---

### KPI-009 — Final-to-Second Ratio

**Actual Measure Name:** Final to Second Ratio

**Home Table:** Applicants\_Final

**Definition:** Ratio of recorded final interviews to recorded second interviews.

**Implemented DAX:**

```
Final to Second Ratio =
DIVIDE(
    [Final Interviews],
    [Second Interviews],
    0
)
```

**Observed Dashboard Value:** 50.7%

**Calculation Check:**

77 ÷ 152 × 100 = 50.7% (rounded)

**Historical Reference:** 44.14%

**Limitation:** This measure does not verify that all final-interview records progressed through the second interview stage.

---

### KPI-010 — Funnel Stage Count

**Home Table:** RecruitmentStages

**Definition:** Dynamically returns the application, interview, or hiring count corresponding to the selected recruitment stage.

**Implemented DAX:**

```
Funnel Stage Count =
SWITCH(
    SELECTEDVALUE(RecruitmentStages[Stage]),
    "Applications", [Total Applications],
    "Initial Interview", [Initial Interviews],
    "Second Interview", [Second Interviews],
    "Final Interview", [Final Interviews],
    "Hired", [Total Hired],
    BLANK()
)
```

**Supporting Table Columns:**

| Column | Purpose |
| --- | --- |
| Stage | Recruitment-stage category |
| StageOrder | Recruitment-stage display order |

**Observed Recruitment Funnel**

| Stage | Recorded Count | Percentage of Applications |
| --- | --- | --- |
| Applications | 523 | 100.0% |
| Initial Interview | 519 | 99.2% |
| Second Interview | 152 | 29.1% |
| Final Interview | 77 | 14.7% |
| Hired | 26 | 5.0% |

**Filter Context:** Position = BRANCH OIC2.

The percentages displayed within the exported funnel represent each stage relative to the application count. They differ from the separate second-to-initial and final-to-second ratio KPI cards.

**Important Limitation:** The funnel uses independently recorded stage counts. It must not be interpreted as a verified sequential cohort funnel or used to calculate definitive candidate dropout rates without additional validation.

---

## 6. Recruitment Outcome and Distribution Analysis

The current dashboard uses the Total Applications measure with categorical fields to display recruitment distributions.

Separate DAX measures are not required for every categorical breakdown.

### 6.1 Recruitment Status Distribution

**Measure:** Total Applications

**Category:** Applicants\_Final\[RecruitmentStatus\]

**Purpose:** Identify the distribution of application records across recorded recruitment outcomes.

**Observed Page 1 Results:**

| Recruitment Status | Application Records |
| --- | --- |
| FAILED - INITIAL SCREENING | 6,857 |
| FAILED - FINAL INTERVIEW | 1,416 |
| FAILED IN 2ND INTERVIEW | 618 |
| HIRED | 479 |

These are the visible categories in the exported dashboard. Other categories may exist outside the visible chart area.

### 6.2 Unsuccessful Applications by Status

**Measure:** Total Applications

**Category:** Applicants\_Final\[RecruitmentStatus\]

**Purpose:** Identify the most frequently recorded unsuccessful recruitment outcomes.

**Observed Page 2 Results:**

| Recruitment Status | Application Records |
| --- | --- |
| FAILED - INITIAL SCREENING | 323 |
| FAILED - FINAL INTERVIEW | 77 |
| WITHDRAWN | 14 |
| DECLINED JOB OFFER | 11 |
| FAILED IN 2ND INTERVIEW | 5 |

**Filter Context:** Position = BRANCH OIC2.

Failed applications, withdrawn applications, and declined offers should remain distinguishable because they may reflect different recruitment circumstances.

The exact visual-level status filter configuration requires verification.

### 6.3 Screening Feedback Distribution

**Measure:** Total Applications

**Category:** Applicants\_Final\[InitialInterviewFeedback\]

**Purpose:** Identify frequently recorded initial interview feedback categories.

Examples include:

- Passed
- Not Responding
- High Salary Demand
- Not interested
- Currently employed

The most frequently recorded feedback in the exported Page 2 selection was Passed, with 149 application records.

Screening feedback categories may represent successful outcomes, unsuccessful outcomes, or candidate circumstances. They must not all be interpreted as reasons for rejection.

### 6.4 Applications by Branch

**Measure:** Total Applications

**Category:** Applicants\_Final\[Branch\]

**Purpose:** Compare recorded application volumes across branches.

**Observed Page 1 Results:**

| Branch | Applications |
| --- | --- |
| LUCENA | 265 |
| TARLAC | 252 |
| CALAMBA | 250 |
| LEGASPI | 217 |

These values represent visible chart entries rather than a complete branch inventory.

### 6.5 Monthly Applications Trend and Hiring Outcomes

**Measures:**

- Total Applications
- Total Hired

**Time Dimension:** DimDate\[Year Month\]

**Purpose:** Compare application volumes and hiring outcomes across application months.

The observed dashboard identifies July 2026 as the month with the highest application volume, containing 1,976 application records.

Because the reported calendar relationship uses ApplicationDate, the Total Hired series represents hired outcomes grouped by application month, not necessarily hires completed during that month.

### 6.6 Measures Not Currently Implemented

The following KPIs were proposed in the Project Charter but were not found as standalone measures in the provided inventory.

| Proposed KPI | Implementation Status |
| --- | --- |
| Total Failed | No dedicated measure identified |
| Failure Rate | No dedicated measure identified |
| Initial Screening Failure Rate | No dedicated measure identified |
| Monthly Applications | Implemented through Total Applications and date context |
| Monthly Hires | Implemented through Total Hired and date context |

Unsuccessful outcome distributions are currently supported through existing counts and categorical filtering.

Additional failure-rate measures should only be introduced when their business definitions and required status classifications are validated.

---

## 7. Recruiter and Branch Performance Metrics

Page 3 evaluates hiring performance across four operational dimensions.

The existing Hiring Rate measure is reused under different categorical filter contexts.

### 7.1 Segmented Hiring Rate Definitions

| Analytical Metric | DAX Measure | Grouping Column |
| --- | --- | --- |
| Hiring Rate by Branch | Hiring Rate | Applicants\_Final\[Branch\] |
| Hiring Rate by Area | Hiring Rate | Applicants\_Final\[Area\] |
| Hiring Rate by Position | Hiring Rate | Applicants\_Final\[Position\] |
| Hiring Rate by Recruiter | Hiring Rate | Applicants\_Final\[RecruitmentInCharge\] |

Each chart calculates the hired proportion within its respective application group.

Separate DAX measures are not required because the existing Hiring Rate measure responds to the categorical filter context.

### 7.2 Observed Hiring Rate by Area

| Area | Hiring Rate |
| --- | --- |
| CENTRAL LUZON | 3.07% |
| SOUTH LUZON | 3.12% |
| NORTH LUZON | 4.01% |
| VISAYAS | 9.20% |
| MINDANAO | 9.28% |

These values were observed in the exported Page 3 dashboard.

They require interpretation alongside the corresponding application volumes and recruitment conditions.

### 7.3 Observed Hiring Rate by Position

| Position | Hiring Rate |
| --- | --- |
| MARKETING REPRESENTATIVE | 4.39% |
| BRANCH OIC2 | 4.97% |
| BRANCH OIC1 | 5.56% |
| CUSTOMER SERVICE REPRESENTATIVE | 15.05% |

These results describe observed application-to-hire outcomes rather than definitive measures of recruitment efficiency.

### SUP-001 — Minimum Volume Flag

**Home Table:** Applicants\_Final

**Purpose:** Identify application groups meeting the minimum application-volume threshold.

**Implemented DAX:**

```
Minimum Volume Flag =
IF(
    [Total Applications] >= 30,
    1,
    0
)
```

**Output Definition:**

| Application Volume | Flag |
| --- | --- |
| At least 30 applications | 1 |
| Fewer than 30 applications | 0 |

The threshold supports more meaningful comparisons by identifying groups with relatively small application volumes.

The threshold of 30 is an implemented analytical convention and does not independently establish statistical significance.

The exact application of this flag as a visual-level filter must be verified in Power BI.

### 7.4 Performance Interpretation

Hiring-rate comparisons should consider:

- Total application volume.
- Differences in recruitment demand.
- Position requirements.
- Candidate availability.
- Recruiter assignments.
- Branch and geographic conditions.
- Completeness of recruitment outcomes.
- Differences in the maturity of application cohorts.

A low hiring rate identifies an area for further investigation. It does not automatically establish poor recruiter performance.

---

## 8. Data Quality Measures

The dedicated fourth dashboard page has been removed.

However, six data quality measures remain in the Power BI model and can support internal analytical validation.

### KPI-011 — Missing Contact Numbers

**Home Table:** Applicants\_Final

**Definition:** Number of application records with a blank or empty contact-number value.

**Implemented DAX:**

```
Missing Contact Numbers =
CALCULATE(
    COUNTROWS(Applicants_Final),
    ISBLANK(Applicants_Final[ContactNumber])
        || TRIM(Applicants_Final[ContactNumber]) = ""
)
```

**Historical Reference:** 106 records.

**Limitation:** The implemented measure does not validate whether nonblank contact numbers are complete, correctly formatted, or usable.

The current measure does not include the COALESCE wrapper documented in Version 1.0 and may return blank when no matching rows exist.

---

### KPI-012 — Missing Application Dates

**Home Table:** Applicants\_Final

**Definition:** Number of retained application records with a blank ApplicationDate.

**Implemented DAX:**

```
Missing Application Dates =
COALESCE(
    CALCULATE(
        COUNTROWS(Applicants_Final),
        ISBLANK(Applicants_Final[ApplicationDate])
    ),
    0
)
```

**Historical Reference:** 0 records.

**Validation Note:** Date slicers may exclude records with missing or unmatched application dates. Full-dataset validation must be performed without unintended date filters.

---

### KPI-013 — Hired Without Hire Date

**Home Table:** Applicants\_Final

**Definition:** Number of records classified as HIRED that do not contain a hire date.

**Implemented DAX:**

```
Hired Without Hire Date =
CALCULATE(
    COUNTROWS(Applicants_Final),
    Applicants_Final[RecruitmentStatus] = "HIRED",
    ISBLANK(Applicants_Final[HireDate])
)
```

**Historical Reference:** 32 records.

**Business Significance:** Identifies potentially incomplete recruitment documentation or inconsistencies between hiring status and recorded hiring date.

The current implementation does not contain the COALESCE wrapper documented in Version 1.0.

---

### KPI-014 — Missing Contact Rate

**Home Table:** Applicants\_Final

**Definition:** Proportion of application records with missing contact-number values.

**Implemented DAX:**

```
Missing Contact Rate =
DIVIDE(
    [Missing Contact Numbers],
    [Total Applications],
    0
)
```

**Display Format:** Percentage recommended.

**Purpose:** Evaluate contact-information completeness.

**Limitation:** The measure identifies missing contact values rather than validating telephone number accuracy.

No current evaluated result was provided.

---

### KPI-015 — Initial Interview Before Application

**Home Table:** Applicants\_Final

**Definition:** Number of application records where both application and initial interview dates are populated and the initial interview date precedes the application date.

**Implemented DAX:**

```
Initial Interview Before Application =
COALESCE(
    COUNTROWS(
        FILTER(
            Applicants_Final,
            NOT ISBLANK(Applicants_Final[ApplicationDate])
                &&
            NOT ISBLANK(Applicants_Final[InitialInterviewDate])
                &&
            Applicants_Final[InitialInterviewDate]
                < Applicants_Final[ApplicationDate]
        )
    ),
    0
)
```

**Historical Audit Reference:** 206 records.

**Purpose:** Identify potentially invalid recruitment chronology.

**Limitation:** This measure identifies suspicious date sequences but does not determine which recorded date is incorrect.

---

### KPI-016 — Missing Field Count

**Home Table:** DataQualityFields

**Definition:** Dynamically returns the number of missing values corresponding to the selected recruitment field.

**Implemented DAX:**

```
Missing Field Count =
SWITCH(
    SELECTEDVALUE(DataQualityFields[Field]),
    "Contact Number", [Missing Contact Numbers],
    "Application Date", [Missing Application Dates],
    "Initial Interview Date",
        COUNTROWS(
            FILTER(
                Applicants_Final,
                ISBLANK(Applicants_Final[InitialInterviewDate])
            )
        ),
    "Second Interview Date",
        COUNTROWS(
            FILTER(
                Applicants_Final,
                ISBLANK(Applicants_Final[SecondInterviewDate])
            )
        ),
    "Final Interview Date",
        COUNTROWS(
            FILTER(
                Applicants_Final,
                ISBLANK(Applicants_Final[FinalInterviewDate])
            )
        ),
    "Hire Date",
        COUNTROWS(
            FILTER(
                Applicants_Final,
                ISBLANK(Applicants_Final[HireDate])
            )
        ),
    BLANK()
)
```

**Supporting Table:** DataQualityFields

**Supporting Column:** Field

**Supported Missing-Value Categories:**

| Category | Evaluation |
| --- | --- |
| Contact Number | Blank or empty contact values |
| Application Date | Blank application dates |
| Initial Interview Date | Blank initial interview dates |
| Second Interview Date | Blank second interview dates |
| Final Interview Date | Blank final interview dates |
| Hire Date | Blank hire dates |

**Limitation:** Missing interview and hire dates may be expected when applicants have not reached the corresponding recruitment stages.

Missing values should not automatically be classified as data quality errors.

A missing Hire Date across all applications also differs from a missing Hire Date specifically among hired applicants.

---

## 9. Dynamic Analytical Summary Measures

Three text-based DAX measures generate dynamic analytical narratives.

All three measures are stored in Applicants\_Final.

### SUM-001 — P1 Analytics Summary

**Applicable Page:** Recruitment Overview

**Purpose:** Generate a concise narrative describing overall recruitment activity.

**Implemented Analytical Logic:**

- Identify the selected reporting period.
- Describe selected branch filters.
- Report Total Applications.
- Report Total Hired.
- Report Hiring Rate.
- Identify the month with the highest application count when multiple populated months are available.
- Identify the most frequently recorded nonblank recruitment status.
- Return a no-data message when no applications match the selected filters.

**Primary Dependencies:**

- Total Applications
- Total Hired
- Hiring Rate
- DimDate\[Year\]
- DimDate\[Month Name\]
- DimDate\[Year Month\]
- Applicants\_Final\[Branch\]
- Applicants\_Final\[RecruitmentStatus\]

**Observed Summary Results:**

- Total Applications: 10,445
- Total Hired: 479
- Hiring Rate: 4.59%
- Highest application month: July 2026
- July applications: 1,976
- Most common status: FAILED - INITIAL SCREENING
- Applications under that status: 6,857

**Validation Requirements:**

- Verify selected-period descriptions.
- Verify branch filtering.
- Confirm the Year Month format remains compatible with the DAX date-parsing logic.
- Confirm no-data behavior.
- Verify that displayed counts match the associated charts and cards.

---

### SUM-002 — P2 Analytics Summary

**Applicable Page:** Recruitment Funnel Analysis

**Purpose:** Identify the most frequent unsuccessful recruitment outcome and initial interview feedback.

**Implemented Analytical Logic:**

- Identify the selected reporting period.
- Describe selected branch and position filters.
- Identify unsuccessful status categories.
- Count applications within each unsuccessful category.
- Identify the most frequently recorded unsuccessful outcome.
- Identify the most frequently recorded nonblank screening feedback.
- Return an understandable analytical paragraph.

**Unsuccessful Status Classification:**

A status is included when its standardized text:

- Begins with FAILED.
- Contains DECLINED.
- Contains WITHDRAW.

**Primary Dependencies:**

- Total Applications
- DimDate\[Year\]
- DimDate\[Month Name\]
- Applicants\_Final\[Branch\]
- Applicants\_Final\[Position\]
- Applicants\_Final\[RecruitmentStatus\]
- Applicants\_Final\[InitialInterviewFeedback\]

**Observed Dashboard Results:**

| Item | Result |
| --- | --- |
| Selected Position | BRANCH OIC2 |
| Most Common Unsuccessful Status | FAILED - INITIAL SCREENING |
| Affected Applications | 323 |
| Most Common Screening Feedback | Passed |

**Limitations:**

- The text-based classification may not include every possible unsuccessful outcome.
- The most frequently recorded feedback is not necessarily the primary cause of unsuccessful applications.
- The measure does not independently establish causal recruitment bottlenecks.

---

### SUM-003 — P3 Analytics Summary

**Applicable Page:** Recruiter & Branch Performance

**Purpose:** Summarize recruitment performance across branches, areas, and positions under the applicable filter context.

**Implemented Analytical Logic:**

- Identify the selected reporting period.
- Describe selected branches.
- Describe selected recruiters.
- Apply a minimum application threshold of 30.
- Exclude blank or empty category labels from ranking comparisons.
- Identify the branch with the lowest hiring rate.
- Identify the areas with the lowest and highest hiring rates.
- Identify the positions with the lowest and highest hiring rates.
- Return an analytical paragraph containing the identified results.

**Primary Dependencies:**

- Total Applications
- Hiring Rate
- DimDate\[Year\]
- DimDate\[Month Name\]
- Applicants\_Final\[Branch\]
- Applicants\_Final\[Area\]
- Applicants\_Final\[Position\]
- Applicants\_Final\[RecruitmentInCharge\]

**Observed Dashboard Summary:**

| Analytical Finding | Result |
| --- | --- |
| Lowest Hiring Rate Branch Identified in Summary | PUERTO PRINCESA |
| Lowest Hiring Rate Area | CENTRAL LUZON — 3.07% |
| Highest Hiring Rate Area | MINDANAO — 9.28% |
| Lowest Hiring Rate Position | MARKETING REPRESENTATIVE — 4.39% |
| Highest Hiring Rate Position | CUSTOMER SERVICE REPRESENTATIVE — 15.05% |

**Limitations:**

- The exported DAX does not independently rank recruiters within the summary paragraph.
- Recruiter selections influence the filter context and narrative description.
- The summary applies its own 30-application threshold rather than referencing Minimum Volume Flag directly.
- Summary rankings may differ from the visible chart rankings if visual-level filters are different.
- The exported PDF omits the numeric lowest-branch rate in the summary, while the supplied DAX includes that value. This difference requires verification.

The complete original DAX expressions for all three summary measures are retained in the accompanying DAX Expression Appendix.

---

## 10. Conditional Formatting Measures

Seven DAX measures are implemented to support conditional formatting.

### 10.1 Page 2 — Recruitment Funnel Analysis

| ID | Measure Name | Purpose |
| --- | --- | --- |
| CF-001 | P2 Funnel Stage Color | Assign colors according to recruitment stage |
| CF-002 | P2 Status Bar Color | Highlight high-volume unsuccessful recruitment statuses |
| CF-003 | P2 Feedback Bar Color | Highlight the most frequently recorded feedback category |

### CF-001 — P2 Funnel Stage Color

**Home Table:** Applicants\_Final

**Implemented DAX:**

```
P2 Funnel Stage Color =
SWITCH(
    SELECTEDVALUE(RecruitmentStages[Stage]),
    "Applications", "#07358D",
    "Initial Interview", "#1769D2",
    "Second Interview", "#60A5FA",
    "Final Interview", "#93C5FD",
    "Hired", "#FFB321",
    "#94A3B8"
)
```

**Defined Color Mapping:**

| Recruitment Stage | Hex Code |
| --- | --- |
| Applications | #07358D |
| Initial Interview | #1769D2 |
| Second Interview | #60A5FA |
| Final Interview | #93C5FD |
| Hired | #FFB321 |
| Other or Unselected | #94A3B8 |

The exported dashboard displays different funnel colors from this defined mapping. Verify whether the measure is actively assigned to the funnel visual or whether manual formatting is being used.

### CF-002 — P2 Status Bar Color

**Home Table:** Applicants\_Final

**Implemented Logic:**

- Identify the current recruitment status.
- Calculate the current application count.
- Identify unsuccessful statuses using FAILED, DECLINED, and WITHDRAW text conditions.
- Determine the largest application count among selected unsuccessful statuses.
- Return yellow when the current positive count equals that maximum.
- Return gray for a blank selected status.
- Return blue otherwise.

**Color Mapping:**

| Condition | Hex Code |
| --- | --- |
| Count equals largest unsuccessful status count | #FFB321 |
| Other nonblank status | #1769D2 |
| Blank status | #94A3B8 |

**Limitation:** Equal counts may highlight multiple categories. The final color condition does not independently require the current category to be unsuccessful, so the visual-level filtering must also be verified.

### CF-003 — P2 Feedback Bar Color

**Home Table:** Applicants\_Final

**Implemented Logic:**

- Identify the current initial interview feedback category.
- Calculate its application count.
- Identify nonempty feedback categories.
- Determine the largest application count among selected feedback categories.
- Highlight a positive count equal to the maximum.
- Return gray for a blank selected category.
- Return blue otherwise.

**Color Mapping:**

| Condition | Hex Code |
| --- | --- |
| Highest feedback count | #FFB321 |
| Other feedback category | #1769D2 |
| Blank selected category | #94A3B8 |

Tied highest counts may result in multiple highlighted categories.

---

### 10.2 Page 3 — Recruiter & Branch Performance

| ID | Measure Name | Comparison Field |
| --- | --- | --- |
| CF-004 | P3 Branch Bar Color | Branch |
| CF-005 | P3 Area Bar Color | Area |
| CF-006 | P3 Position Bar Color | Position |
| CF-007 | P3 Recruiter Bar Color | RecruitmentInCharge |

All four measures are stored in Applicants\_Final.

### 10.3 Performance Color Rules

| Condition | Color | Hex Code |
| --- | --- | --- |
| Fewer than 30 applications | Gray | #94A3B8 |
| Hiring rate below the selected benchmark | Yellow | #FFB321 |
| Hiring rate at or above the selected benchmark | Blue | #1769D2 |

The minimum application-volume condition takes priority over the hiring-rate comparison.

### 10.4 Benchmark Definition

Each performance color measure calculates a selected-context hiring rate using CALCULATE and ALLSELECTED on the relevant categorical field.

The benchmark is the combined hiring rate across the applicable selection, subject to other remaining filters.

It is not a simple arithmetic average of individual branch, recruiter, area, or position hiring rates.

### CF-004 — P3 Branch Bar Color

```
P3 Branch Bar Color =
VAR Applications = [Total Applications]
VAR Rate = [Hiring Rate]
VAR Benchmark =
    CALCULATE(
        [Hiring Rate],
        ALLSELECTED(Applicants_Final[Branch])
    )
RETURN
    SWITCH(
        TRUE(),
        Applications < 30, "#94A3B8",
        Rate < Benchmark, "#FFB321",
        "#1769D2"
    )
```

### CF-005 — P3 Area Bar Color

```
P3 Area Bar Color =
VAR Applications = [Total Applications]
VAR Rate = [Hiring Rate]
VAR Benchmark =
    CALCULATE(
        [Hiring Rate],
        ALLSELECTED(Applicants_Final[Area])
    )
RETURN
    SWITCH(
        TRUE(),
        Applications < 30, "#94A3B8",
        Rate < Benchmark, "#FFB321",
        "#1769D2"
    )
```

### CF-006 — P3 Position Bar Color

```
P3 Position Bar Color =
VAR Applications = [Total Applications]
VAR Rate = [Hiring Rate]
VAR Benchmark =
    CALCULATE(
        [Hiring Rate],
        ALLSELECTED(Applicants_Final[Position])
    )
RETURN
    SWITCH(
        TRUE(),
        Applications < 30, "#94A3B8",
        Rate < Benchmark, "#FFB321",
        "#1769D2"
    )
```

### CF-007 — P3 Recruiter Bar Color

```
P3 Recruiter Bar Color =
VAR Applications = [Total Applications]
VAR Rate = [Hiring Rate]
VAR Benchmark =
    CALCULATE(
        [Hiring Rate],
        ALLSELECTED(
            Applicants_Final[RecruitmentInCharge]
        )
    )
RETURN
    SWITCH(
        TRUE(),
        Applications < 30, "#94A3B8",
        Rate < Benchmark, "#FFB321",
        "#1769D2"
    )
```

### 10.5 Conditional Formatting Limitations

Conditional formatting measures provide visual interpretation rather than additional recruitment KPIs.

The following considerations apply:

- Below-benchmark performance does not automatically establish poor performance.
- Gray indicates low application volume rather than failure.
- Visual-level minimum-volume filters may prevent gray categories from appearing.
- Changing slicers may change the selected-context benchmark.
- The color measures use a hardcoded threshold of 30 rather than directly referencing Minimum Volume Flag.
- Actual visual assignments must be verified in Power BI.

---

## 11. Dashboard Visual and Measure Mapping

### 11.1 Page 1 — Recruitment Overview

| Visual | Measure | Supporting Field |
| --- | --- | --- |
| Total Applications Card | Total Applications | Applicants\_Final |
| Total Hired Card | Total Hired | RecruitmentStatus |
| Hiring Rate Card | Hiring Rate | Total Hired and Total Applications |
| Monthly Applications Trend and Hiring Outcomes | Total Applications; Total Hired | DimDate\[Year Month\] |
| Recruitment Status Distribution | Total Applications | RecruitmentStatus |
| Applications by Branch | Total Applications | Branch |
| Analytics Summary & Key Insights | P1 Analytics Summary | Date, branch, and recruitment status fields |

**Slicers:** Year, Month, Branch.

### 11.2 Page 2 — Recruitment Funnel Analysis

| Visual | Measure | Supporting Field |
| --- | --- | --- |
| Initial Interview Card | Initial Interviews | InitialInterviewDate |
| Second Interview Card | Second Interviews | SecondInterviewDate |
| Final Interview Card | Final Interviews | FinalInterviewDate |
| Initial Interview Coverage Rate Card | Initial Interview Coverage Rate | Initial Interviews and Total Applications |
| Second-to-Initial Ratio Card | Second to Initial Ratio | Interview counts |
| Final-to-Second Ratio Card | Final to Second Ratio | Interview counts |
| Recruitment Funnel | Funnel Stage Count | RecruitmentStages\[Stage\] |
| Unsuccessful Applications by Status | Total Applications | RecruitmentStatus |
| Screening Feedback Distribution | Total Applications | InitialInterviewFeedback |
| Analytics Summary & Key Insights | P2 Analytics Summary | Date, branch, position, status, and feedback fields |

**Supporting Conditional Formatting Measures:**

- P2 Funnel Stage Color
- P2 Status Bar Color
- P2 Feedback Bar Color

**Slicers:** Year, Month, Branch, Position.

### 11.3 Page 3 — Recruiter & Branch Performance

| Visual | Measure | Supporting Field |
| --- | --- | --- |
| Total Applications Card | Total Applications | Applicants\_Final |
| Total Hired Card | Total Hired | RecruitmentStatus |
| Hiring Rate Card | Hiring Rate | Total Hired and Total Applications |
| Hiring Rate by Branch | Hiring Rate | Branch |
| Hiring Rate by Area | Hiring Rate | Area |
| Hiring Rate by Position | Hiring Rate | Position |
| Hiring Rate by Recruiter | Hiring Rate | RecruitmentInCharge |
| Analytics Summary & Key Insights | P3 Analytics Summary | Date and operational grouping fields |

**Supporting Measures:**

- Minimum Volume Flag
- P3 Branch Bar Color
- P3 Area Bar Color
- P3 Position Bar Color
- P3 Recruiter Bar Color

**Slicers:** Year, Month, Branch, Recruiter.

### 11.4 Internal Data Quality Measures

The following measures are retained in the analytical model but are not displayed on a dedicated page in the latest exported dashboard.

- Missing Contact Numbers
- Missing Application Dates
- Hired Without Hire Date
- Missing Contact Rate
- Initial Interview Before Application
- Missing Field Count

The DataQualityFields table remains available for internal validation.

---

## 12. Business Question and KPI Alignment

| Business Question | Supporting Measure or Analysis | Location |
| --- | --- | --- |
| How many applications result in successful hires? | Total Hired | Pages 1 and 3; Page 2 funnel |
| What is the overall hiring rate? | Hiring Rate | Pages 1 and 3 |
| Which statuses account for unsuccessful applications? | Total Applications by RecruitmentStatus | Pages 1 and 2 |
| Which screening feedback categories are most common? | Total Applications by InitialInterviewFeedback | Page 2 |
| Which branches have relatively low hiring rates? | Hiring Rate by Branch | Page 3 |
| How does hiring performance vary across areas? | Hiring Rate by Area | Page 3 |
| Which positions have the highest and lowest hiring rates? | Hiring Rate by Position | Page 3 |
| How do applications and hiring outcomes change over time? | Total Applications and Total Hired by Year Month | Page 1 |
| Which data quality issues affect KPI reliability? | Data quality measures and Power Query audits | Supporting documentation |
| How does hiring performance vary across recruiters? | Hiring Rate by Recruiter | Page 3 |
| What is the recorded coverage of recruitment interview stages? | Interview counts and coverage ratios | Page 2 |

---

## 13. KPI Validation Register

### 13.1 Current Recruitment Overview Results

The following values are observed in Pages 1 and 3 of the latest dashboard export with all displayed slicers set to All.

| Metric | Observed Value | Validation Status |
| --- | --- | --- |
| Total Applications | 10,445 | Matches previously documented analytical record count |
| Total Hired | 479 | Observed in latest dashboard |
| Hiring Rate | 4.59% | Arithmetic calculation matches |
| Highest Application Month | July 2026 | Observed in dashboard |
| Highest Monthly Application Volume | 1,976 | Observed in dashboard |
| Most Common Recruitment Status | FAILED - INITIAL SCREENING | Observed in dashboard |
| Applications Under Most Common Status | 6,857 | Observed in dashboard |

### 13.2 Current Recruitment Funnel Results

**Observed Filter Context:** Position = BRANCH OIC2; Year, Month, and Branch set to All.

| Metric | Observed Value | Validation Status |
| --- | --- | --- |
| Total Applications | 523 | Observed in funnel |
| Initial Interviews | 519 | Observed |
| Second Interviews | 152 | Observed |
| Final Interviews | 77 | Observed |
| Total Hired | 26 | Observed in funnel |
| Initial Interview Coverage Rate | 99.2% | Arithmetic calculation matches |
| Second-to-Initial Ratio | 29.3% | Arithmetic calculation matches |
| Final-to-Second Ratio | 50.7% | Arithmetic calculation matches |

These results are specific to the selected position and must not be presented as company-wide recruitment totals.

### 13.3 Historical Interview Metric References

| Metric | Earlier Documented Value |
| --- | --- |
| Second Interviews | 3,018 |
| Final Interviews | 1,332 |
| Initial Interview Coverage Rate | 96.81% |
| Second-to-Initial Ratio | 29.85% |
| Final-to-Second Ratio | 44.14% |

The original filter context and current refreshed values require verification before direct comparison with the latest dashboard export.

### 13.4 Historical Data Quality References

| Measure | Historical Result | Current Status |
| --- | --- | --- |
| Missing Contact Numbers | 106 | Requires refreshed validation |
| Missing Application Dates | 0 | Requires refreshed validation |
| Hired Without Hire Date | 32 | Requires refreshed validation |
| Initial Interview Before Application | 206 | Requires refreshed validation |
| Missing Contact Rate | Not provided | Requires evaluation |
| Missing Field Count | Category-dependent | Requires evaluation |

Historical audit results are not automatically equivalent to current Power BI measure results.

### 13.5 Validation Status Definitions

| Status | Definition |
| --- | --- |
| Implemented | Measure exists in the provided Power BI inventory |
| Observed | Value is displayed in the exported dashboard |
| Arithmetic Match | Displayed ratio agrees with its displayed component counts |
| Historical Reference | Result recorded in earlier project documentation |
| Reconciled | Result independently matches the appropriate source records |
| Verification Pending | Additional dataset, configuration, or calculation review is required |

The latest dashboard observations do not constitute independent source-data reconciliation.

---

## 14. Data Quality and Reporting Limitations

The following limitations affect recruitment KPI interpretation:

1. Application counts are based on retained records rather than distinct individuals.
2. Duplicate groups containing conflicting recruitment statuses may influence hiring counts.
3. Some interview dates contain potentially invalid chronological sequences.
4. Some hired application records lack a hire date.
5. Missing later-stage dates may reflect normal recruitment-stage outcomes rather than data errors.
6. Interview-stage ratios do not independently establish verified sequential applicant progression.
7. Hiring Rate uses current recorded recruitment status rather than a verified hiring-event date.
8. Previously identified future-dated applications require review against the intended reporting cutoff.
9. Source application month labels may conflict with recorded application dates.
10. Recruitment-source effectiveness cannot be meaningfully compared without sufficient variation and completeness in source categories.
11. Low-volume recruitment groups may produce extreme hiring rates.
12. A minimum threshold of 30 applications does not independently establish statistical reliability.
13. Recruiter hiring rates may be influenced by position requirements, candidate assignments, geographic conditions, and recruitment demand.
14. Date slicers may exclude records with missing or unmatched application dates.
15. Valid DAX metadata does not establish analytical accuracy.
16. Visual-level filters and cross-filtering interactions may create differences between charts, KPI cards, and analytical summaries.
17. The actual column data types, calculated table definitions, and relationship configurations require complete model verification.
18. The removal of the fourth dashboard page does not eliminate the need for data quality assessment.

---

## 15. KPI Governance and Change Management

### 15.1 KPI Documentation Requirements

Every new or revised measure should document:

- Measure name.
- Home table.
- Business definition.
- DAX expression.
- Data type and display format.
- Numerator and denominator, where applicable.
- Source tables and columns.
- Filter behavior.
- Date basis.
- Dependencies.
- Missing-value treatment.
- Data quality limitations.
- Validation results.
- Associated dashboard visuals.
- Revision date and review status.

### 15.2 Measure Change Procedure

1. Identify the business requirement or analytical issue.
2. Review the existing measure definition.
3. Identify dependent measures and dashboard visuals.
4. Preserve the original DAX expression.
5. Implement the revised expression.
6. Validate the calculation using controlled filter conditions.
7. Reconcile results against the appropriate source records.
8. Review the effect on dashboard visuals and analytical summaries.
9. Update the KPI Reference.
10. Record the revision in the document history.

### 15.3 Unused Measure Management

The removal of a dashboard page does not automatically make its supporting measures obsolete.

Before deleting a measure or supporting table:

- Confirm that no retained visual depends on it.
- Check other DAX measure dependencies.
- Review internal validation requirements.
- Confirm that it is not required for future refresh or reconciliation activities.
- Document the reason for removal.

Data quality measures may be retained for internal validation even when they are not displayed in the final dashboard.

### 15.4 Related Project Documentation

| Document | Relationship to KPI Reference |
| --- | --- |
| 01\_FCRAI\_Project\_Charter | Defines project objectives, scope, and analytical requirements |
| 02\_FCRAI\_Initial\_Data\_Assessment\_Report | Documents original source-data observations |
| 03\_FCRAI\_Data\_Cleaning\_Transformation\_Log | Documents implemented data preparation procedures |
| 04\_FCRAI\_Data\_Quality\_Report | Documents validation findings and unresolved anomalies |
| 05\_FCRAI\_Data\_Dictionary | Defines analytical fields and data types |
| 07\_FCRAI\_Data\_Model\_Documentation | Documents semantic model structure, relationships, and model dependencies |
| FCRAI Power BI Dashboard | Implements KPI calculations and visual reporting |

---

## 16. Complete DAX Measure Inventory

| No. | Measure Name | Home Table | Category |
| --- | --- | --- | --- |
| 1 | Total Applications | Applicants\_Final | Core KPI |
| 2 | Total Hired | Applicants\_Final | Core KPI |
| 3 | Hiring Rate | Applicants\_Final | Core KPI |
| 4 | Initial Interviews | Applicants\_Final | Interview Metric |
| 5 | Second Interviews | Applicants\_Final | Interview Metric |
| 6 | Final Interviews | Applicants\_Final | Interview Metric |
| 7 | Initial Interview Coverage Rate | Applicants\_Final | Coverage Metric |
| 8 | Second to Initial Ratio | Applicants\_Final | Stage Ratio |
| 9 | Final to Second Ratio | Applicants\_Final | Stage Ratio |
| 10 | Funnel Stage Count | RecruitmentStages | Funnel Metric |
| 11 | Missing Contact Numbers | Applicants\_Final | Data Quality |
| 12 | Missing Application Dates | Applicants\_Final | Data Quality |
| 13 | Hired Without Hire Date | Applicants\_Final | Data Quality |
| 14 | Missing Contact Rate | Applicants\_Final | Data Quality |
| 15 | Initial Interview Before Application | Applicants\_Final | Data Quality |
| 16 | Missing Field Count | DataQualityFields | Data Quality |
| 17 | Minimum Volume Flag | Applicants\_Final | Performance Support |
| 18 | P1 Analytics Summary | Applicants\_Final | Dynamic Summary |
| 19 | P2 Analytics Summary | Applicants\_Final | Dynamic Summary |
| 20 | P3 Analytics Summary | Applicants\_Final | Dynamic Summary |
| 21 | P2 Funnel Stage Color | Applicants\_Final | Conditional Formatting |
| 22 | P2 Status Bar Color | Applicants\_Final | Conditional Formatting |
| 23 | P2 Feedback Bar Color | Applicants\_Final | Conditional Formatting |
| 24 | P3 Branch Bar Color | Applicants\_Final | Conditional Formatting |
| 25 | P3 Area Bar Color | Applicants\_Final | Conditional Formatting |
| 26 | P3 Position Bar Color | Applicants\_Final | Conditional Formatting |
| 27 | P3 Recruiter Bar Color | Applicants\_Final | Conditional Formatting |

**Total Implemented Measures:** 27

The complete exported DAX expressions are preserved in the accompanying DAX Expression Appendix.

---

## 17. Final KPI Validation Checklist

### Core Recruitment KPIs

- Document Total Applications.
- Document Total Hired.
- Document Hiring Rate.
- Verify displayed hiring-rate arithmetic.
- Reconcile application counts against the latest refreshed Excel dataset.
- Reconcile hired records against verified recruitment status values.
- Confirm final application eligibility rules.
- Align zero-denominator behavior with documented KPI governance.

### Recruitment Funnel

- Document initial, second, and final interview measures.
- Document recruitment-stage count calculation.
- Document interview coverage and stage-count ratios.
- Verify displayed ratio arithmetic for the selected position.
- Validate recruitment-stage chronology.
- Confirm recruitment-stage table sorting.
- Verify funnel visual configuration.
- Confirm whether funnel percentages are configured as percentages of the first stage.

### Recruitment Performance

- Document branch hiring-rate calculation.
- Document area hiring-rate calculation.
- Document position hiring-rate calculation.
- Document recruiter hiring-rate calculation.
- Document the 30-application threshold.
- Verify application volumes for compared groups.
- Review minimum-volume visual filtering.
- Verify selected-context benchmarks.
- Review branch and recruiter assignments.

### Data Quality

- Document six implemented data quality measures.
- Refresh supporting Power Query audits.
- Evaluate current data quality measure results.
- Reconcile Power BI measures with Excel audit outputs.
- Verify missing and invalid date handling.
- Review duplicate record-retention decisions.
- Document accepted data quality limitations.

### Dynamic Summaries and Conditional Formatting

- Document three analytical summary measures.
- Document seven conditional formatting measures.
- Verify Page 1 summary behavior.
- Verify Page 2 summary behavior.
- Verify Page 3 summary behavior.
- Confirm conditional formatting measure assignments.
- Review differences between exported funnel colors and defined DAX colors.
- Reconcile Page 3 summary branch-rate wording with its DAX expression.
- Verify all applicable slicer interactions.

### Final Documentation and Acceptance

- Extract and document all 27 measures.
- Identify four visible model tables.
- Align the reference with the three-page dashboard.
- Verify complete model column inventory.
- Verify calculated table definitions.
- Verify model relationships.
- Complete final KPI reconciliation.
- Update related project documents.
- Conduct final analytical review.

---

## 18. Conclusion

The FCRAI Power BI report contains 27 implemented DAX measures distributed across core recruitment KPIs, interview-stage metrics, data quality measures, performance evaluation, dynamic analytical summaries, and conditional formatting.

The analytical solution supports three dashboard pages:

1. Recruitment Overview.
2. Recruitment Funnel Analysis.
3. Recruiter & Branch Performance.

The latest exported Recruitment Overview displays 10,445 application records, 479 hired records, and an overall hiring rate of 4.59%.

The Recruitment Funnel Analysis page supports recorded interview coverage, aggregate stage-count ratios, unsuccessful recruitment outcome analysis, and screening feedback distribution.

The Recruiter & Branch Performance page uses a shared Hiring Rate measure to compare operational performance across branches, areas, positions, and recruiters.

A minimum threshold of 30 applications supports selected performance comparisons and conditional formatting.

Six data quality measures remain available for internal validation despite the removal of the fourth dashboard page.

All 27 measures have a Valid metadata state in the provided export. Final analytical acceptance remains dependent on independent data reconciliation, model configuration verification, and resolution or documented acceptance of outstanding data quality issues.

**Overall KPI Documentation Status: IMPLEMENTED AND DOCUMENTED — FINAL VALIDATION PENDING**

---

## 19. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | November 17, 2026 | Established initial recruitment KPI definitions, interview metrics, data quality measures, historical references, and analytical limitations |
| 1.1 | November 27, 2026 | Aligned the KPI Reference with the actual 27-measure inventory, four visible model tables, three-page dashboard, page-specific slicers, observed dashboard results, implemented data quality calculations, dynamic analytical summaries, conditional formatting rules, visual mapping, and final validation requirements |

---

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**KPI Reference — Version 1.1**

**November 27, 2026**

**END OF DOCUMENT**
