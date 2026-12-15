# 07\_FCRAI\_Data\_Model\_Documentation

# FCRAI — DATA MODEL DOCUMENTATION

**Document ID:** 07\_FCRAI\_Data\_Model\_Documentation  
**Project:** FastCash Recruitment Analytics & Intelligence (FCRAI)  
**Platform:** Microsoft Power BI Desktop  
**Model Type:** Central Application Fact Table with Date Dimension and Analytical Helper Tables  
**Document Version:** 1.1  
**Original Date:** November 17, 2026  
**Last Updated:** November 27, 2026  
**Prepared By:** Benedict V. Policarpio  
**Document Status:** Implemented Model Documented — Final Model Verification Pending

---

## 1. Purpose

This document describes the implemented Power BI data model, analytical tables, model relationships, filtering behavior, DAX measure organization, and data-modeling decisions used in the FastCash Recruitment Analytics & Intelligence project.

The data model supports recruitment volume analysis, interview-stage coverage, recruitment outcome analysis, hiring conversion, operational performance comparisons, and internal data quality monitoring.

The objectives of this document are to:

- Document the Power BI semantic model architecture.
- Establish the analytical grain of the recruitment dataset.
- Define the purpose and structure of each model table.
- Document relationships and filter propagation.
- Establish traceability between Power Query and Power BI.
- Document DAX measure organization and dependencies.
- Map model objects to the three implemented dashboard pages.
- Identify data-model limitations and validation requirements.
- Support reproducibility, maintainability, and future analytical enhancements.

Detailed recruitment KPI definitions and DAX expressions are maintained separately in the FCRAI KPI Reference.

---

## 2. Model Overview

### 2.1 Model Architecture

The FCRAI Power BI model consists of one central recruitment fact table, one date dimension, and two analytical helper tables.

The model follows a simplified fact-and-dimension architecture with helper tables that are documented as disconnected.

Recruiter, branch, area, position, and recruitment status attributes are currently maintained within the central Applicants\_Final table rather than separate dimension tables.

### 2.2 Model Inventory

| Attribute | Result |
| --- | --- |
| Primary Analytical Table | Applicants\_Final |
| Date Dimension | DimDate |
| Recruitment Helper Table | RecruitmentStages |
| Data Quality Helper Table | DataQualityFields |
| Visible Model Tables | 4 |
| Fact Tables | 1 |
| Date Dimensions | 1 |
| Analytical Helper Tables | 2 |
| DAX Measures | 27 |
| Documented Primary Relationship | 1 |
| Historical Fact Table Records | 10,445 |
| Historical Fact Table Columns | 40 |
| Identified Supporting Table Columns | 9 |
| Expected Total Business Columns | 49 |
| Dashboard Pages | 3 |
| Primary Reporting Date | ApplicationDate |
| Data Preparation Platform | Microsoft Excel Power Query |
| Analytical Platform | Microsoft Power BI Desktop |

The four visible tables and 27 measures are supported by the provided model screenshot and exported measure inventory.

The expected 49-column count assumes that Applicants\_Final retains the previously documented 40-column schema. Hidden or automatically generated model objects are not included in this estimate.

The complete column inventory and relationship configuration remain subject to verification.

### 2.3 Table Classification

| Table | Classification | Primary Purpose |
| --- | --- | --- |
| Applicants\_Final | Central Fact Table | Store application-level recruitment records |
| DimDate | Date Dimension | Support chronological reporting and date-based filtering |
| RecruitmentStages | Disconnected Analytical Helper | Provide ordered recruitment-stage categories |
| DataQualityFields | Disconnected Data Quality Helper | Provide categories for missing-value analysis |

### 2.4 Analytical Grain

The grain of Applicants\_Final is:

**One retained recruitment application record after the documented data preparation and deduplication process.**

An individual may appear in multiple records when submitting legitimate applications for different positions, branches, or application dates.

Application counts must therefore not be interpreted automatically as counts of unique individuals.

---

## 3. Data Model Structure

### 3.1 Logical Model Diagram

```
                  DimDate
              (Date Dimension)
                     |
                     | Date
                     | 1
                     |
                     | Active Relationship*
                     | Single Direction*
                     |
                     | *
              ApplicationDate
                     |
              Applicants_Final
              (Central Fact Table)
                     |
               25 DAX Measures


           RecruitmentStages
          (Disconnected Helper*)
                     |
              Funnel Stage Count
                     |
           DAX Measure Dependencies


            DataQualityFields
          (Disconnected Helper*)
                     |
              Missing Field Count
                     |
           DAX Measure Dependencies
```

*Relationship settings and disconnected-table configurations are based on the previously documented model and reported implementation. Final verification requires the current relationship inventory.*

The helper tables use DAX expressions to evaluate recruitment measures from Applicants\_Final rather than relying on physical relationships for their intended behavior.

### 3.2 Architecture Classification

The current model is not a fully normalized star schema because operational attributes remain within Applicants\_Final.

However, the separation of the date dimension from the central fact table provides a practical dimensional modeling foundation for the current recruitment analytics scope.

The model is suitable for the current Excel and Power BI portfolio case study, subject to validation.

### 3.3 Data Flow Architecture

```
Original Excel Recruitment Dataset
               |
               v
       stg_Applicants_Raw
               |
               v
        Applicants_Clean
               |
               v
    Applicants_Deduplicated
               |
               v
        Applicants_Final
               |
               v
       Power BI Data Model
               |
               v
      DAX Measures and KPIs
               |
               v
   Three-Page Power BI Dashboard
               |
               v
 Business Insights and Recommendations
```

The supporting audit queries remain part of the Excel Power Query data validation workflow.

They provide evidence for assessing the reliability of Applicants\_Final and are not identified as visible analytical tables in the current Power BI model.

---

## 4. Applicants\_Final — Central Fact Table

### 4.1 Table Description

Applicants\_Final serves as the primary recruitment analytical table.

It contains recruitment application records resulting from the documented data cleaning, standardization, column removal, date handling, and deduplication processes.

| Attribute | Description |
| --- | --- |
| Table Name | Applicants\_Final |
| Table Classification | Central Fact Table |
| Original Source | 2026\_FC\_APPLICANTS\_DATA\_BASE\_1.xlsx |
| Source Worksheet | rfaaw |
| Final Preparation Query | Applicants\_Final |
| Historical Record Count | 10,445 |
| Historical Column Count | 40 |
| Associated DAX Measures | 25 |
| Analytical Grain | One retained application record |
| Primary Reporting Date | ApplicationDate |

The latest dashboard displays 10,445 application records, consistent with the previously documented analytical dataset count.

The underlying refreshed table row count and complete schema still require independent verification.

### 4.2 Source Lineage

| Stage | Query or Source | Purpose |
| --- | --- | --- |
| Source | Original Excel recruitment workbook | Preserve original recruitment records |
| Staging | stg\_Applicants\_Raw | Reference original source data |
| Cleaning | Applicants\_Clean | Apply data cleaning and transformation |
| Deduplication | Applicants\_Deduplicated | Remove matching application combinations |
| Final Output | Applicants\_Final | Provide the analytical dataset |
| Semantic Model | Applicants\_Final in Power BI | Support recruitment calculations and reporting |

### 4.3 Key Analytical Fields

| Column | Intended Data Type | Analytical Purpose |
| --- | --- | --- |
| ApplicantFullName | Text | Applicant identification and duplicate review |
| ApplicationDate | Date | Application trends and date filtering |
| ApplicationMonth | Text | Original application month classification |
| RecruitmentStatus | Text | Recruitment outcome classification |
| RecruitmentInCharge | Text | Recruiter-level performance |
| SourcingInCharge | Text | Sourcing personnel analysis |
| Branch | Text | Branch-level analysis |
| Area | Text | Regional recruitment analysis |
| PositionCode | Text | Position identification and deduplication |
| Position | Text | Recruitment role analysis |
| InitialInterviewDate | Date | Initial interview coverage |
| InitialInterviewFeedback | Text | Screening feedback analysis |
| SecondInterviewDate | Date | Second interview coverage |
| FinalInterviewDate | Date | Final interview coverage |
| HireDate | Date | Hiring-date analysis |
| ContactNumber | Text | Contact completeness and duplicate review |
| RecruitmentSource | Text | Recruitment source classification |
| ReferralSource | Text | Referral source classification |
| HiringTurnaroundTime | Whole Number — Target | Hiring duration analysis, pending validation |

These fields represent documented key analytical attributes rather than a complete verified column inventory.

The exact current column names and data types must be reconciled against INFO.VIEW.COLUMNS() before final model acceptance.

### 4.4 Data Modeling Considerations

- ApplicationDate serves as the primary reporting-date field.
- RecruitmentStatus determines whether an application is classified as hired.
- ContactNumber is treated as Text rather than a numerical measurement.
- Missing interview dates are preserved when unresolved.
- Missing hiring dates do not automatically invalidate a HIRED status.
- Unverified dates must not be fabricated.
- Recruiter, branch, area, and position fields are used directly for analytical grouping.
- Application records may contain incomplete or inconsistent information requiring supporting validation.

### 4.5 Application Record Identification

The documented deduplication key consists of:

1. ApplicantFullName
2. ContactNumber
3. ApplicationDate
4. PositionCode
5. Branch

This combination identifies potentially duplicated application records.

It is not a permanent unique-person identifier or a separately implemented surrogate primary key.

### 4.6 Fact Table Measures

Applicants\_Final contains 25 of the 27 exported DAX measures.

These measures support:

- Recruitment KPIs.
- Interview coverage.
- Recruitment-stage ratios.
- Data quality assessment.
- Minimum-volume evaluation.
- Dynamic analytical summaries.
- Conditional formatting.

Detailed measure organization is provided in Section 9.

---

## 5. DimDate — Date Dimension

### 5.1 Table Description

DimDate provides a consistent reporting calendar for recruitment analysis.

| Attribute | Description |
| --- | --- |
| Table Name | DimDate |
| Classification | Date Dimension |
| Documented Creation Method | DAX Calculated Table |
| Visible Columns | 6 |
| Associated Measures | 0 |
| Primary Date Column | Date |
| Previously Documented Calendar | January 1–December 31, 2026 |
| Expected Calendar Rows | 365, if the original definition remains unchanged |

### 5.2 Previously Documented DAX Definition

```
DimDate =
ADDCOLUMNS(
    CALENDAR(
        DATE(2026, 1, 1),
        DATE(2026, 12, 31)
    ),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMMM"),
    "Year Month", FORMAT([Date], "yyyy-MM"),
    "Quarter", "Q" & QUARTER([Date])
)
```

This expression is preserved from the original Data Model Documentation.

The latest model screenshot confirms the six resulting visible columns but does not independently confirm that the calculated-table expression or calendar boundaries remain unchanged.

### 5.3 Date Dimension Columns

| Column | Intended Data Type | Purpose |
| --- | --- | --- |
| Date | Date | Unique calendar date and relationship key |
| Year | Whole Number | Annual reporting |
| Month Number | Whole Number | Chronological month sorting |
| Month Name | Text | Month slicer and month labels |
| Year Month | Text | Monthly trend reporting |
| Quarter | Text | Quarterly reporting |

### 5.4 Configuration Requirements

| Configuration | Intended Setting |
| --- | --- |
| Date Table | Mark DimDate as a date table |
| Date Column | DimDate\[Date\] |
| Month Name Sorting | Sort by Month Number |
| Monthly Trend Axis | DimDate\[Year Month\] |
| Year Slicer | DimDate\[Year\] |
| Month Slicer | DimDate\[Month Name\] |
| Relationship Target | Applicants\_Final\[ApplicationDate\] |

The date-table marking and sort-by-column settings must be verified in the current Power BI model.

### 5.5 Reporting Date Behavior

The date dimension supports analysis based on the month and year in which applications were recorded.

For example, selecting July 2026 filters application records associated with July 2026.

Total Hired then counts the records within that application cohort currently classified as hired.

It does not necessarily count hiring events that occurred during July 2026.

### 5.6 Date Coverage Limitations

The previously documented calendar covers only 2026.

Potential limitations include:

- Applications recorded outside 2026.
- Missing ApplicationDate values.
- Invalid or unverified application dates.
- DateTime values containing unmatched time components.
- Future-dated applications relative to the reporting cutoff.
- Differences between source ApplicationMonth and ApplicationDate.

A date dimension does not automatically correct these source-data issues.

Unmatched application records may remain in unfiltered fact-table totals while being excluded from selected calendar periods or appearing under a blank date category.

The calendar range must be reviewed when additional reporting periods are introduced.

---

## 6. Model Relationship Definition

### 6.1 REL-001 — DimDate to Applicants\_Final

The following relationship represents the previously documented primary model configuration.

| Property | Documented Configuration |
| --- | --- |
| Relationship ID | REL-001 |
| Primary Table | DimDate |
| Primary Column | Date |
| Related Table | Applicants\_Final |
| Related Column | ApplicationDate |
| Cardinality | One-to-Many (1:\*) |
| Cross-Filter Direction | Single |
| Filter Propagation | DimDate to Applicants\_Final |
| Relationship Status | Active |
| Analytical Purpose | Application-date-based reporting |

**Verification Status:** Relationship creation was reported as completed. The current cardinality, active status, and cross-filter configuration require confirmation through the relationship inventory.

### 6.2 Relationship Logic

Each calendar date is intended to appear once in DimDate.

Multiple application records in Applicants\_Final may share the same ApplicationDate.

The one-to-many relationship allows date filters from DimDate to propagate to the corresponding application records.

### 6.3 Relationship Example

Selecting June 2026 applies a date filter to DimDate.

The intended relationship then filters Applicants\_Final to recruitment records with an ApplicationDate in June 2026.

The following measures evaluate the resulting application cohort:

- Total Applications.
- Total Hired.
- Hiring Rate.
- Interview counts.
- Recruitment status distributions.
- Recruiter and branch performance measures.

### 6.4 Helper Table Relationships

| Table | Documented Relationship Behavior |
| --- | --- |
| RecruitmentStages | Disconnected from Applicants\_Final |
| DataQualityFields | Disconnected from Applicants\_Final |

The helper tables are intended to remain disconnected because their measures use selected category values to determine which calculation to return.

Creating unnecessary physical relationships may interfere with their intended analytical behavior.

### 6.5 Relationship Validation Requirements

- Verify DimDate\[Date\] contains unique, nonblank dates.
- Verify compatible relationship-column data types.
- Verify the ApplicationDate relationship is active.
- Verify One-to-Many cardinality.
- Verify single-direction filtering.
- Review unmatched application dates.
- Confirm that helper tables remain disconnected.
- Verify date slicer behavior across applicable dashboard pages.

---

## 7. RecruitmentStages — Recruitment Helper Table

### 7.1 Table Description

RecruitmentStages provides a fixed set of ordered categories for the Recruitment Funnel visual.

| Attribute | Description |
| --- | --- |
| Table Name | RecruitmentStages |
| Classification | Analytical Helper Table |
| Documented Creation Method | DAX DATATABLE |
| Visible Columns | 2 |
| Expected Category Rows | 5 |
| Associated Measures | 1 |
| Associated Measure | Funnel Stage Count |
| Applicable Dashboard Page | Page 2 — Recruitment Funnel Analysis |

### 7.2 Previously Documented DAX Definition

```
RecruitmentStages =
DATATABLE(
    "Stage", STRING,
    "StageOrder", INTEGER,
    {
        {"Applications", 1},
        {"Initial Interview", 2},
        {"Second Interview", 3},
        {"Final Interview", 4},
        {"Hired", 5}
    }
)
```

The current model screenshot confirms Stage and StageOrder.

The exact current calculated-table expression remains subject to verification.

### 7.3 Table Columns

| Column | Intended Data Type | Purpose |
| --- | --- | --- |
| Stage | Text | Recruitment-stage category |
| StageOrder | Whole Number | Logical recruitment-stage display sequence |

### 7.4 Recruitment Stage Structure

| StageOrder | Stage | Supporting Measure |
| --- | --- | --- |
| 1 | Applications | Total Applications |
| 2 | Initial Interview | Initial Interviews |
| 3 | Second Interview | Second Interviews |
| 4 | Final Interview | Final Interviews |
| 5 | Hired | Total Hired |

### 7.5 Associated DAX Measure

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

The measure dynamically selects the appropriate application, interview, or hiring count based on the current Stage category.

### 7.6 Supporting Conditional Formatting

The P2 Funnel Stage Color measure is stored in Applicants\_Final.

It uses RecruitmentStages\[Stage\] to return a designated color for each recruitment stage.

The exported dashboard colors differ from the documented DAX color mapping. The actual assignment of the conditional formatting measure requires verification.

### 7.7 Model Behavior

- RecruitmentStages is intended to remain disconnected.
- Stage labels should be sorted using StageOrder.
- Funnel Stage Count determines the displayed stage counts.
- Applicable filters on Applicants\_Final affect the underlying recruitment measures.
- StageOrder controls logical presentation when the visual is configured to use that order.

### 7.8 Analytical Limitation

The funnel is based on independently recorded interview dates and recruitment outcomes.

It does not independently verify that every application progressed through all recruitment stages in the correct chronological order.

The funnel must therefore be interpreted as a recorded stage-coverage representation rather than a validated sequential applicant progression model.

---

## 8. DataQualityFields — Data Quality Helper Table

### 8.1 Table Description

DataQualityFields provides field categories for dynamic missing-value calculations.

| Attribute | Description |
| --- | --- |
| Table Name | DataQualityFields |
| Classification | Data Quality Helper Table |
| Documented Creation Method | DAX DATATABLE |
| Visible Columns | 1 |
| Expected Category Rows | 6 |
| Associated Measures | 1 |
| Associated Measure | Missing Field Count |
| Current Reporting Role | Internal Data Quality Validation |

### 8.2 Previously Documented DAX Definition

```
DataQualityFields =
DATATABLE(
    "Field", STRING,
    {
        {"Contact Number"},
        {"Application Date"},
        {"Initial Interview Date"},
        {"Second Interview Date"},
        {"Final Interview Date"},
        {"Hire Date"}
    }
)
```

The current model screenshot confirms the Field column and Missing Field Count measure.

The exact current calculated-table definition must be verified separately.

### 8.3 Table Column

| Column | Intended Data Type | Purpose |
| --- | --- | --- |
| Field | Text | Identify the recruitment field evaluated for missing values |

### 8.4 Associated DAX Measure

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

### 8.5 Supported Field Evaluations

| Field Category | Calculation Source |
| --- | --- |
| Contact Number | Missing Contact Numbers |
| Application Date | Missing Application Dates |
| Initial Interview Date | Blank InitialInterviewDate count |
| Second Interview Date | Blank SecondInterviewDate count |
| Final Interview Date | Blank FinalInterviewDate count |
| Hire Date | Blank HireDate count |

### 8.6 Revised Dashboard Scope

The previously developed Page 4 — Data Quality & Monitoring has been removed from the dashboard.

However, DataQualityFields and its associated measure remain present in the Power BI model.

The table may continue to support:

- Internal data completeness checks.
- Data quality reconciliation.
- Temporary diagnostic visuals.
- DAX Query View validation.
- Supporting data quality documentation.

Removing a report page does not automatically remove its semantic model objects.

No supporting table or data quality measure should be deleted without reviewing its dependencies and validation purpose.

### 8.7 Analytical Limitation

Missing interview dates and hiring dates may be expected when candidates have not reached the corresponding recruitment stages.

Consequently, missing-value counts must be distinguished from confirmed data quality errors.

The total number of missing HireDate values also differs from the number of HIRED records with missing HireDate values.

---

## 9. DAX Measure Organization

### 9.1 Measure Inventory Summary

The exported model inventory contains 27 DAX measures.

| Home Table | Number of Measures |
| --- | --- |
| Applicants\_Final | 25 |
| DimDate | 0 |
| RecruitmentStages | 1 |
| DataQualityFields | 1 |
| Total | 27 |

All 27 measures have a Valid metadata state in the provided export.

The measure state confirms their reported model metadata status but does not establish calculation accuracy or source-data reconciliation.

### 9.2 Measure Classification

| Category | Number of Measures |
| --- | --- |
| Core Recruitment KPIs | 3 |
| Interview and Recruitment Funnel Metrics | 7 |
| Data Quality Measures | 6 |
| Performance Evaluation | 1 |
| Dynamic Analytical Summaries | 3 |
| Conditional Formatting | 7 |
| Total | 27 |

### 9.3 Complete Measure Inventory

| ID | Measure Name | Home Table | Category |
| --- | --- | --- | --- |
| M-001 | Total Applications | Applicants\_Final | Core KPI |
| M-002 | Total Hired | Applicants\_Final | Core KPI |
| M-003 | Hiring Rate | Applicants\_Final | Core KPI |
| M-004 | Initial Interviews | Applicants\_Final | Interview Metric |
| M-005 | Second Interviews | Applicants\_Final | Interview Metric |
| M-006 | Final Interviews | Applicants\_Final | Interview Metric |
| M-007 | Initial Interview Coverage Rate | Applicants\_Final | Coverage Metric |
| M-008 | Second to Initial Ratio | Applicants\_Final | Stage Ratio |
| M-009 | Final to Second Ratio | Applicants\_Final | Stage Ratio |
| M-010 | Funnel Stage Count | RecruitmentStages | Funnel Metric |
| M-011 | Missing Contact Numbers | Applicants\_Final | Data Quality |
| M-012 | Missing Application Dates | Applicants\_Final | Data Quality |
| M-013 | Hired Without Hire Date | Applicants\_Final | Data Quality |
| M-014 | Missing Contact Rate | Applicants\_Final | Data Quality |
| M-015 | Initial Interview Before Application | Applicants\_Final | Data Quality |
| M-016 | Missing Field Count | DataQualityFields | Data Quality |
| M-017 | Minimum Volume Flag | Applicants\_Final | Performance Support |
| M-018 | P1 Analytics Summary | Applicants\_Final | Dynamic Summary |
| M-019 | P2 Analytics Summary | Applicants\_Final | Dynamic Summary |
| M-020 | P3 Analytics Summary | Applicants\_Final | Dynamic Summary |
| M-021 | P2 Funnel Stage Color | Applicants\_Final | Conditional Formatting |
| M-022 | P2 Status Bar Color | Applicants\_Final | Conditional Formatting |
| M-023 | P2 Feedback Bar Color | Applicants\_Final | Conditional Formatting |
| M-024 | P3 Branch Bar Color | Applicants\_Final | Conditional Formatting |
| M-025 | P3 Area Bar Color | Applicants\_Final | Conditional Formatting |
| M-026 | P3 Position Bar Color | Applicants\_Final | Conditional Formatting |
| M-027 | P3 Recruiter Bar Color | Applicants\_Final | Conditional Formatting |

The identifiers above are documentation references, not Power BI internal object IDs.

### 9.4 Measure Data Type Summary

| Measure Data Type | Count | Purpose |
| --- | --- | --- |
| Integer | 12 | Counts and numerical flags |
| Decimal Number | 5 | Rates and ratios |
| Text | 10 | Analytical narratives and color codes |
| Total | 27 | All exported measures |

### 9.5 Core Measure Dependencies

| Measure | Primary Dependencies |
| --- | --- |
| Total Applications | Applicants\_Final |
| Total Hired | Applicants\_Final, RecruitmentStatus |
| Hiring Rate | Total Applications, Total Hired |
| Initial Interviews | InitialInterviewDate |
| Second Interviews | SecondInterviewDate |
| Final Interviews | FinalInterviewDate |
| Initial Interview Coverage Rate | Initial Interviews, Total Applications |
| Second to Initial Ratio | Second Interviews, Initial Interviews |
| Final to Second Ratio | Final Interviews, Second Interviews |
| Funnel Stage Count | RecruitmentStages\[Stage\], application counts, interview counts, hired count |
| Missing Contact Rate | Missing Contact Numbers, Total Applications |
| Minimum Volume Flag | Total Applications |

### 9.6 Dynamic Summary Dependencies

| Measure | Primary Dependencies |
| --- | --- |
| P1 Analytics Summary | Total Applications, Total Hired, Hiring Rate, DimDate, Branch, RecruitmentStatus |
| P2 Analytics Summary | Total Applications, DimDate, Branch, Position, RecruitmentStatus, InitialInterviewFeedback |
| P3 Analytics Summary | Total Applications, Hiring Rate, DimDate, Branch, Area, Position, RecruitmentInCharge |

### 9.7 Conditional Formatting Dependencies

| Measure | Primary Dependencies |
| --- | --- |
| P2 Funnel Stage Color | RecruitmentStages\[Stage\] |
| P2 Status Bar Color | Total Applications, RecruitmentStatus |
| P2 Feedback Bar Color | Total Applications, InitialInterviewFeedback |
| P3 Branch Bar Color | Total Applications, Hiring Rate, Branch |
| P3 Area Bar Color | Total Applications, Hiring Rate, Area |
| P3 Position Bar Color | Total Applications, Hiring Rate, Position |
| P3 Recruiter Bar Color | Total Applications, Hiring Rate, RecruitmentInCharge |

### 9.8 Measure Organization Principles

A measure's home table determines its organizational location in the Power BI Data pane.

The home table does not independently determine its filter context or calculation results.

The current model maintains most measures in Applicants\_Final, with specialized helper measures assigned to their associated helper tables.

A dedicated measures table may be introduced in a future model revision if needed to improve maintainability.

No dedicated measures table is identified in the current visible model.

### 9.9 Detailed Measure Documentation

Complete DAX expressions, business definitions, calculation limitations, historical references, and validation requirements are maintained in:

**06\_FCRAI\_KPI\_Reference\_v1.1**

---

## 10. Report Architecture

The current FCRAI Power BI report consists of three analytical dashboard pages.

### 10.1 Page 1 — Recruitment Overview

**Purpose:** Provide a high-level summary of recruitment activity, application volumes, hiring outcomes, and recruitment trends.

#### KPI Cards

| KPI Card | DAX Measure |
| --- | --- |
| Total Applications | Total Applications |
| Total Hired | Total Hired |
| Hiring Rate | Hiring Rate |

#### Analytical Visuals

| Visual | Measure | Supporting Field |
| --- | --- | --- |
| Monthly Applications Trend and Hiring Outcomes | Total Applications, Total Hired | DimDate\[Year Month\] |
| Recruitment Status Distribution | Total Applications | RecruitmentStatus |
| Applications by Branch | Total Applications | Branch |
| Analytics Summary & Key Insights | P1 Analytics Summary | Multiple date and recruitment attributes |

#### Slicers

| Slicer | Model Field |
| --- | --- |
| Year | DimDate\[Year\] |
| Month | DimDate\[Month Name\] |
| Branch | Applicants\_Final\[Branch\] |

#### Observed Dashboard Results

| Metric | Observed Value |
| --- | --- |
| Total Applications | 10,445 |
| Total Hired | 479 |
| Hiring Rate | 4.59% |
| Highest Application Month | July 2026 |
| Highest Monthly Application Volume | 1,976 |

The displayed slicers are set to All in the latest dashboard export.

### 10.2 Page 2 — Recruitment Funnel Analysis

**Purpose:** Evaluate recorded interview-stage coverage, unsuccessful recruitment outcomes, and screening feedback.

#### KPI Cards

| KPI Card | DAX Measure |
| --- | --- |
| Initial Interview | Initial Interviews |
| Second Interview | Second Interviews |
| Final Interview | Final Interviews |
| Initial Interview Coverage Rate | Initial Interview Coverage Rate |
| Second-to-Initial Ratio | Second to Initial Ratio |
| Final-to-Second Ratio | Final to Second Ratio |

#### Analytical Visuals

| Visual | Measure | Supporting Field |
| --- | --- | --- |
| Recruitment Funnel | Funnel Stage Count | RecruitmentStages\[Stage\] |
| Unsuccessful Applications by Status | Total Applications | RecruitmentStatus |
| Screening Feedback Distribution | Total Applications | InitialInterviewFeedback |
| Analytics Summary & Key Insights | P2 Analytics Summary | Date, branch, position, status, and feedback attributes |

#### Supporting Conditional Formatting

- P2 Funnel Stage Color.
- P2 Status Bar Color.
- P2 Feedback Bar Color.

#### Slicers

| Slicer | Model Field |
| --- | --- |
| Year | DimDate\[Year\] |
| Month | DimDate\[Month Name\] |
| Branch | Applicants\_Final\[Branch\] |
| Position | Applicants\_Final\[Position\] |

#### Observed Dashboard Results

| Metric | Observed Value |
| --- | --- |
| Applications | 523 |
| Initial Interviews | 519 |
| Second Interviews | 152 |
| Final Interviews | 77 |
| Hired | 26 |
| Initial Interview Coverage Rate | 99.2% |
| Second-to-Initial Ratio | 29.3% |
| Final-to-Second Ratio | 50.7% |

**Observed Filter Context:** Position = BRANCH OIC2; Year, Month, and Branch set to All.

These values represent the selected position rather than the entire recruitment dataset.

### 10.3 Page 3 — Recruiter & Branch Performance

**Purpose:** Compare hiring outcomes across recruiters, branches, areas, and positions.

#### KPI Cards

| KPI Card | DAX Measure |
| --- | --- |
| Total Applications | Total Applications |
| Total Hired | Total Hired |
| Hiring Rate | Hiring Rate |

#### Analytical Visuals

| Visual | DAX Measure | Grouping Field |
| --- | --- | --- |
| Hiring Rate by Branch | Hiring Rate | Branch |
| Hiring Rate by Area | Hiring Rate | Area |
| Hiring Rate by Position | Hiring Rate | Position |
| Hiring Rate by Recruiter | Hiring Rate | RecruitmentInCharge |
| Analytics Summary & Key Insights | P3 Analytics Summary | Multiple operational attributes |

#### Supporting Measures

- Minimum Volume Flag.
- P3 Branch Bar Color.
- P3 Area Bar Color.
- P3 Position Bar Color.
- P3 Recruiter Bar Color.

#### Slicers

| Slicer | Model Field |
| --- | --- |
| Year | DimDate\[Year\] |
| Month | DimDate\[Month Name\] |
| Branch | Applicants\_Final\[Branch\] |
| Recruiter | Applicants\_Final\[RecruitmentInCharge\] |

#### Minimum-Volume Treatment

The implemented model uses a minimum threshold of 30 applications for selected performance comparisons.

```
Minimum Volume Flag =
IF(
    [Total Applications] >= 30,
    1,
    0
)
```

The threshold is also implemented within selected conditional formatting measures and the P3 Analytics Summary.

It supports the interpretation of low-volume groups but does not establish statistical significance.

#### Performance Color Rules

| Condition | Color | Hex Code |
| --- | --- | --- |
| Fewer than 30 applications | Gray | #94A3B8 |
| Hiring rate below the selected benchmark | Yellow | #FFB321 |
| Hiring rate at or above the selected benchmark | Blue | #1769D2 |

The benchmark is calculated using the applicable selected-context hiring rate.

Actual visual-level filter settings and conditional formatting assignments require verification.

### 10.4 Removed Dashboard Page

The previously developed Page 4 — Data Quality & Monitoring is no longer included in the dashboard scope.

The following supporting measures remain available within the model:

- Missing Contact Numbers.
- Missing Application Dates.
- Hired Without Hire Date.
- Missing Contact Rate.
- Initial Interview Before Application.
- Missing Field Count.

These measures may continue to support internal validation and the Data Quality Report.

### 10.5 Dashboard Architecture Summary

| Page | KPI Cards | Analytical Charts | Dynamic Summary | Slicers |
| --- | --- | --- | --- | --- |
| Recruitment Overview | 3 | 3 | 1 | 3 |
| Recruitment Funnel Analysis | 6 | 3 | 1 | 4 |
| Recruiter & Branch Performance | 3 | 4 | 1 | 4 |
| Total | 12 | 10 | 3 | 11 |

The counts represent analytical components visible in the latest dashboard PDF.

Navigation buttons, decorative shapes, logos, headings, and background design elements are excluded.

The KPI cards and slicers represent visual instances rather than unique DAX measures or model fields.

---

## 11. Filter Context and Visual Interactions

### 11.1 Slicer Configuration Matrix

| Slicer | Page 1 | Page 2 | Page 3 |
| --- | --- | --- | --- |
| Year | Yes | Yes | Yes |
| Month | Yes | Yes | Yes |
| Branch | Yes | Yes | Yes |
| Position | No | Yes | No |
| Recruiter | No | No | Yes |

### 11.2 Date Filtering

Year and Month slicers are intended to use DimDate attributes.

The documented ApplicationDate relationship propagates these filters to Applicants\_Final.

Date filtering supports recruitment cohort analysis rather than hiring-event-date analysis.

### 11.3 Branch Filtering

Branch slicers filter Applicants\_Final directly through the Branch column.

Application counts, interview counts, hiring rates, and dynamic summaries should respond to the selected branch according to their DAX definitions and visual interaction settings.

### 11.4 Position Filtering

The Position slicer on Page 2 supports position-specific recruitment funnel and screening analysis.

For example, selecting BRANCH OIC2 limits applicable recruitment calculations to records associated with that position.

### 11.5 Recruiter Filtering

The Recruiter slicer on Page 3 uses Applicants\_Final\[RecruitmentInCharge\].

It supports selected-recruiter analysis across branches, areas, positions, and hiring outcomes.

Recruiter-level hiring rates must be interpreted alongside application volumes and recruitment assignments.

### 11.6 Disconnected Helper Table Behavior

RecruitmentStages and DataQualityFields are intended to remain disconnected from Applicants\_Final.

Their category values control which DAX calculation is returned.

Other applicable filters on the fact table affect the underlying calculations.

### 11.7 DAX Filter Behavior

Certain measures modify the existing filter context.

Examples include:

| DAX Function | Purpose in Current Model |
| --- | --- |
| CALCULATE | Evaluate recruitment calculations under modified filters |
| FILTER | Identify records meeting analytical conditions |
| ALLSELECTED | Calculate selected-context comparisons |
| SELECTEDVALUE | Identify selected category values |
| SWITCH | Select a calculation or formatting result |
| DIVIDE | Safely calculate ratios |
| TOPN | Identify highest or lowest analytical categories |
| COALESCE | Replace selected blank results with an alternate value |

Total Hired explicitly applies a HIRED status filter and can replace an existing direct filter on RecruitmentStatus.

Measures must therefore be tested within their intended visual and report contexts.

### 11.8 Selected-Context Benchmark

The Page 3 color measures use ALLSELECTED on the relevant comparison field.

For example, the branch benchmark is calculated using:

```
CALCULATE(
    [Hiring Rate],
    ALLSELECTED(Applicants_Final[Branch])
)
```

This produces a combined hiring rate within the applicable selected context while preserving other relevant filters.

It is not a simple arithmetic average of individual branch hiring rates.

### 11.9 Full-Dataset Data Quality Evaluation

Date, branch, position, and recruiter filters may exclude records containing missing or unmatched values.

Full-dataset quality checks must be evaluated without unintended report filters.

The current data quality measures do not universally remove report filter context automatically.

### 11.10 Interaction Verification

The following settings remain subject to final inspection:

- Slicer-to-visual interactions.
- Cross-filtering and cross-highlighting.
- Slicer synchronization between pages.
- Visual-level filters.
- Page-level filters.
- Report-level filters.
- Minimum-volume filtering.
- Navigation buttons and bookmarks.
- Conditional formatting measure assignments.

---

## 12. Data Quality and Model Limitations

### 12.1 Deduplication Results

The previously documented transformation workflow produced the following results.

| Metric | Result |
| --- | --- |
| Original Application Records | 10,616 |
| Cleaned Application Records | 10,616 |
| Deduplicated Application Records | 10,445 |
| Records Removed | 171 |
| Deduplication Removal Rate | 1.61% |
| Original Columns | 48 |
| Final Columns | 40 |
| Columns Removed | 8 |

Eight duplicate groups were previously identified as containing conflicting recruitment statuses.

These groups require review because retained-record selection may influence recruitment outcome calculations.

### 12.2 Date Anomalies

The earlier Data Model Documentation identified 258 unique records with one or more suspicious date sequences.

Documented examples include:

- Initial interview before application.
- Second interview before application.
- Second interview before initial interview.
- Final interview before application.
- Final interview before second interview.
- Hire date before application.

The historical count must be refreshed before it is presented as the current number of affected records.

Records with unverified date anomalies may remain eligible for application and recruitment status counts but should not contribute to unreliable duration calculations.

### 12.3 Historical Data Quality References

| Data Quality Issue | Historical Reference |
| --- | --- |
| Missing Contact Numbers | 106 |
| Missing Application Dates | 0 |
| Hired Records Without HireDate | 32 |
| Initial Interview Before Application | 206 |
| Unique Records with Date Sequence Anomalies | 258 |
| Application Month and Date Mismatches | 57 |
| Future-Dated Applications in Earlier Snapshot | 80 |
| Duplicate Groups with Conflicting Statuses | 8 |

These historical findings may overlap and must not be added together to calculate a total number of affected records.

They are preserved for traceability and require refreshed verification.

### 12.4 Missing Hiring Dates

Application records classified as HIRED may contribute to Total Hired even when HireDate is missing.

Such records should not contribute to hiring-duration calculations that require valid application and hiring dates.

### 12.5 Recruitment Funnel Limitations

The recruitment funnel uses independent interview-date counts.

The current model does not establish a verified event-level recruitment process history.

Accordingly, the following analyses require additional validation:

- True stage-to-stage conversion.
- Candidate dropout rates.
- Recruitment-stage durations.
- Sequential applicant progression.
- Time-to-hire calculations.

### 12.6 Recruitment Source Limitations

Previously documented recruitment source values have limited variation.

Recruitment source effectiveness should not be compared without meaningful source-category variation and sufficient completeness.

### 12.7 Low-Volume Performance Groups

Hiring rates calculated from small application populations may produce extreme results.

The minimum-volume threshold of 30 applications supports interpretation but does not independently establish statistical reliability.

### 12.8 Unresolved Transformation Issues

Previously documented Power Query findings include:

- Bypassed source error-replacement steps.
- Bypassed intended data-type conversions.
- Duplicate record-retention concerns.
- Differences between duplicate audit eligibility and implemented deduplication logic.

The latest DAX inventory does not independently confirm that these upstream issues have been corrected.

### 12.9 Privacy and Data Governance

The model may retain applicant names and contact numbers for controlled data preparation and deduplication.

Public portfolio materials must not expose unauthorized personal information.

Published reports should use aggregated, synthetic, or demonstrably authorized non-sensitive data.

---

## 13. Model Validation Checklist

### 13.1 Table and Schema Validation

- Identify Applicants\_Final.
- Identify DimDate.
- Identify RecruitmentStages.
- Identify DataQualityFields.
- Confirm four visible model tables.
- Identify nine visible supporting-table columns.
- Verify the complete Applicants\_Final column inventory.
- Verify the actual total model column count.
- Verify all critical column data types.
- Confirm ContactNumber remains Text throughout the workflow.
- Verify table storage modes and source connections.
- Review hidden and automatically generated model objects.

### 13.2 Date Dimension and Relationship Validation

- Establish DimDate.
- Identify six visible date-dimension columns.
- Document the reported ApplicationDate relationship.
- Verify the current DimDate DAX definition.
- Verify the actual calendar range.
- Confirm unique and nonblank Date values.
- Confirm DimDate is marked as a date table.
- Verify Month Name sorting.
- Confirm the active relationship configuration.
- Confirm One-to-Many cardinality.
- Confirm single-direction filtering.
- Review unmatched and blank application dates.

### 13.3 Helper Table Validation

- Identify RecruitmentStages columns.
- Identify Funnel Stage Count.
- Identify DataQualityFields column.
- Identify Missing Field Count.
- Verify both calculated-table DAX definitions.
- Confirm helper-table category values.
- Confirm Stage sorting by StageOrder.
- Confirm both helper tables remain disconnected.

### 13.4 DAX Measure Validation

- Export all 27 documented measures.
- Identify measure home tables.
- Classify measures by analytical purpose.
- Identify core measure dependencies.
- Document three dynamic analytical summaries.
- Document seven conditional formatting measures.
- Document six data quality measures.
- Document the minimum application-volume threshold.
- Reconcile evaluated KPI results.
- Verify percentage display formats.
- Verify blank and zero-denominator behavior.
- Verify measure dependencies before removing unused objects.

### 13.5 Dashboard Validation

- Confirm three retained dashboard pages.
- Identify visible KPI cards and analytical charts.
- Document page-specific slicers.
- Document visible dynamic summaries.
- Remove the dedicated data quality page from report scope.
- Verify slicer interactions.
- Verify visual-level filtering.
- Verify conditional formatting assignments.
- Review differences between visual and narrative rankings.
- Verify navigation buttons and bookmarks.

### 13.6 Data Quality and Final Acceptance

- Refresh the analytical dataset.
- Refresh supporting Power Query audits.
- Reconcile final application counts.
- Review conflicting duplicate records.
- Verify missing-value counts.
- Validate interview-date chronology.
- Review future-dated applications.
- Verify all date-based reporting limitations.
- Complete the Data Quality Report.
- Finalize the Data Dictionary.
- Confirm privacy-safe portfolio presentation.
- Conduct final model acceptance review.

---

## 14. Future Model Enhancements

The following improvements may be considered after the existing model has been validated.

| Enhancement | Purpose | Priority |
| --- | --- | --- |
| Dedicated Branch Dimension | Standardize branch and area classifications | Medium |
| Dedicated Recruiter Dimension | Improve recruiter identification and grouping | Medium |
| Dedicated Position Dimension | Standardize position names and codes | Medium |
| Role-Playing Date Dimensions or Relationships | Support separate application-date and hire-date analysis | Medium |
| Extended Date Calendar | Support additional reporting years | Medium |
| Validated Recruitment Funnel | Establish reliable sequential stage conversion | Conditional |
| Time-to-Hire Measures | Support recruitment duration analysis | Conditional |
| Centralized Measures Table | Improve measure organization | Optional |
| Display Folders | Group measures by analytical purpose | Optional |
| Explicit Application Identifier | Improve record identification and reconciliation | Conditional |
| Internal Data Quality Reporting | Support ongoing analytical validation | Optional |
| Reporting Cutoff Policy | Prevent unintended future-date reporting | High |
| Model Metadata Documentation | Improve reproducibility and maintenance | High |

These enhancements are recommendations rather than implemented model components.

The current project remains limited to Microsoft Excel, Power Query, and Power BI.

---

## 15. Model Readiness Assessment

### 15.1 Current Model Status

**Functional Analytical Model — Final Validation Pending**

The FCRAI model has been developed to support three interactive recruitment analytics dashboard pages.

The available evidence confirms the existence of four visible tables, 27 DAX measures, recruitment KPIs, analytical helper tables, dynamic summaries, and conditional formatting calculations.

### 15.2 Implemented Model Strengths

- Centralized application-level recruitment dataset.
- Documented Power Query source lineage.
- Dedicated date dimension.
- Reusable recruitment KPI measures.
- Structured recruitment-stage reporting.
- Recruiter, branch, area, and position comparisons.
- Dynamic analytical summaries.
- Selected-context conditional formatting.
- Minimum-volume performance treatment.
- Retained internal data quality measures.
- Page-specific interactive filtering.

### 15.3 Outstanding Verification Requirements

| Verification Area | Status |
| --- | --- |
| Complete Column Inventory | Pending |
| Calculated Table Definitions | Pending current export |
| Relationship Configuration | Pending current export |
| Storage Modes | Pending |
| Final Record Reconciliation | Pending |
| Data Quality Audit Reconciliation | Pending |
| KPI Calculation Verification | Partially checked against displayed results |
| Visual Interaction Verification | Pending |
| Privacy-Safe Publication | Pending |
| Final Model Acceptance | Pending |

### 15.4 Observed Analytical Baseline

| Metric | Observed Result |
| --- | --- |
| Application Records | 10,445 |
| Hired Application Records | 479 |
| Hiring Rate | 4.59% |
| Visible Model Tables | 4 |
| Exported DAX Measures | 27 |
| Measures with Valid Metadata State | 27 |
| Retained Dashboard Pages | 3 |

The displayed hiring rate agrees arithmetically with the observed application and hired counts.

This does not independently establish that all source records, classifications, and transformations have been validated.

---

## 16. Model Maintenance and Governance

### 16.1 Model Change Procedure

Any modification to the Power BI model should follow a controlled process.

1. Identify the required analytical or technical change.
2. Review affected source queries.
3. Identify dependent tables and columns.
4. Review dependent DAX measures.
5. Identify affected dashboard visuals.
6. Preserve the previous model definition.
7. Implement the required change.
8. Refresh and validate the model.
9. Reconcile affected KPI results.
10. Update the relevant project documentation.

### 16.2 Model Object Removal

Before deleting a table, column, or measure:

- Verify Power Query dependencies.
- Verify relationship dependencies.
- Verify DAX dependencies.
- Verify visual dependencies.
- Review internal data quality requirements.
- Confirm the object is no longer required.
- Record the reason for removal.

The removal of the fourth dashboard page does not independently justify deleting DataQualityFields or its supporting measures.

### 16.3 Related Project Documentation

| Document | Purpose |
| --- | --- |
| 01\_FCRAI\_Project\_Charter | Defines project scope, objectives, and acceptance criteria |
| 02\_FCRAI\_Initial\_Data\_Assessment\_Report | Documents original source-data findings |
| 03\_FCRAI\_Data\_Cleaning\_Transformation\_Log | Documents implemented data preparation procedures |
| 04\_FCRAI\_Data\_Quality\_Report | Documents quality findings and validation results |
| 05\_FCRAI\_Data\_Dictionary | Defines individual analytical fields and data types |
| 06\_FCRAI\_KPI\_Reference | Defines DAX measures, calculations, and analytical interpretation |
| 07\_FCRAI\_Data\_Model\_Documentation | Documents model structure, relationships, dependencies, and report architecture |

All project documents should remain consistent with the latest verified Power BI implementation.

---

## 17. Model Metadata Extraction

The following read-only DAX queries support future model verification and documentation updates.

### 17.1 Table Inventory

```
EVALUATE
INFO.VIEW.TABLES()
```

**Purpose:** Verify model tables, available calculated-table expressions, storage modes, descriptions, and hidden status.

### 17.2 Column Inventory

```
EVALUATE
INFO.VIEW.COLUMNS()
```

**Purpose:** Verify complete column names, actual data types, calculated column expressions, sorting configurations, and hidden status.

### 17.3 Measure Inventory

```
EVALUATE
INFO.VIEW.MEASURES()
```

**Purpose:** Extract DAX measures, expressions, home tables, data types, and available measure properties.

### 17.4 Relationship Inventory

```
EVALUATE
INFO.VIEW.RELATIONSHIPS()
```

**Purpose:** Verify connected tables, relationship columns, cardinality, active status, and cross-filter direction.

### 17.5 Model Inventory Summary

```
EVALUATE
ROW(
    "Total Tables",
        COUNTROWS(INFO.VIEW.TABLES()),
    "Total Columns",
        COUNTROWS(INFO.VIEW.COLUMNS()),
    "Total Measures",
        COUNTROWS(INFO.VIEW.MEASURES()),
    "Total Relationships",
        COUNTROWS(INFO.VIEW.RELATIONSHIPS())
)
```

The resulting counts may include hidden or automatically generated objects returned by the metadata functions.

The outputs should be retained as supporting model documentation and updated whenever the model structure changes.

---

## 18. Conclusion

The FastCash Recruitment Analytics & Intelligence Power BI model provides a centralized analytical foundation for recruitment reporting using Microsoft Excel, Power Query, and Power BI.

The current documented architecture consists of:

- One central recruitment application fact table.
- One date dimension.
- Two analytical helper tables.
- Four visible model tables.
- Twenty-seven DAX measures.
- Three dynamic analytical summaries.
- Seven conditional formatting measures.
- Six internal data quality measures.
- Three interactive analytical dashboard pages.

The central Applicants\_Final table supports application-level reporting, while DimDate provides chronological filtering.

RecruitmentStages enables recorded recruitment-stage analysis, and DataQualityFields supports internal completeness validation.

The three retained dashboard pages are:

1. Recruitment Overview.
2. Recruitment Funnel Analysis.
3. Recruiter & Branch Performance.

The latest dashboard displays 10,445 application records, 479 hired records, and an overall hiring rate of 4.59%.

The removal of the dedicated Data Quality & Monitoring page does not invalidate the supporting model objects, Power Query audits, or data quality validation requirements.

Final analytical acceptance remains dependent on complete metadata verification, relationship inspection, KPI reconciliation, and resolution or documented acceptance of outstanding data quality issues.

**Overall Model Status: IMPLEMENTED AND DOCUMENTED — FINAL MODEL VALIDATION PENDING**

---

## 19. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | November 17, 2026 | Established the initial model architecture, fact table, date dimension, helper tables, relationship configuration, report architecture, and data quality considerations |
| 1.1 | November 27, 2026 | Aligned the documentation with four visible model tables, 27 exported DAX measures, three retained dashboard pages, actual visual inventory, page-specific slicers, measure dependencies, conditional formatting, internal data quality measures, observed dashboard results, and updated model validation requirements |

---

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Data Model Documentation — Version 1.1**

**November 27, 2026**

**END OF DOCUMENT**
