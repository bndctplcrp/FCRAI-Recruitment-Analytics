# 03\_FCRAI\_Data\_Cleaning\_Transformation\_Log\_v1\.0

# DATA CLEANING & TRANSFORMATION LOG

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Document Version:** 1.2  
**Original Date:** November 16, 2026  
**Last Updated:** November 26, 2026  
**Prepared By:** Benedict V. Policarpio  
**Project Phase:** Data Preparation, Transformation, and Analytical Validation  
**Document Status:** Implemented and Integrated with Power BI — Final Validation Pending  
**Related Document:** 01\_FCRAI\_Project\_Charter\_v1.2

---

## 1. Purpose

This document records the data cleaning and transformation operations applied to the FastCash recruitment dataset using Microsoft Excel and Power Query.

It establishes traceability between the original recruitment dataset, implemented transformation rules, data quality treatments, deduplication procedures, final analytical dataset, and Power BI integration.

The document serves the following purposes:

- Document implemented data cleaning and transformation procedures.
- Preserve the original dataset and maintain transformation traceability.
- Establish consistent field names, data types, and categorical values.
- Document unnecessary column removal and duplicate-record treatment.
- Record identified technical issues and outstanding corrective actions.
- Support reproducible data preparation and validation.
- Establish a reliable analytical dataset for recruitment reporting.
- Maintain alignment with the final three-page Power BI dashboard.

This document focuses primarily on data preparation and transformation. Detailed DAX expressions, model relationships, and analytical calculations are maintained separately in the KPI Reference and Data Model Documentation.

---

## 2. Data Transformation Overview

### 2.1 Dataset Summary

| Attribute | Result |
| --- | --- |
| Primary Data Source | 2026\_FC\_APPLICANTS\_DATA\_BASE\_1.xlsx |
| Source Query | stg\_Applicants\_Raw |
| Cleaning Query | Applicants\_Clean |
| Deduplication Query | Applicants\_Deduplicated |
| Final Analytical Query | Applicants\_Final |
| Original Records | 10,616 |
| Cleaned Records | 10,616 |
| Deduplicated Records | 10,445 |
| Final Records | 10,445 |
| Records Removed | 171 |
| Deduplication Removal Rate | 1.61% |
| Original Columns | 48 |
| Removed Columns | 8 |
| Final Analytical Columns | 40 |
| Preparation Queries | 4 |
| Audit Queries | 10 |
| Total Documented Power Query Queries | 14 |
| Power BI Model Tables | 4 |
| Power BI DAX Measures | 27 |
| Power BI Dashboard Pages | 3 |
| Data Preparation Tools | Microsoft Excel and Power Query |
| Analytical Reporting Tool | Power BI |

The record counts and column counts represent the previously documented Power Query output. The latest Power BI table and measure inventories establish downstream model development but do not independently verify refreshed source counts.

### 2.2 Data Preparation Pipeline

Original Excel Recruitment Dataset  
↓  
stg\_Applicants\_Raw  
↓  
Applicants\_Clean  
↓  
Applicants\_Deduplicated  
↓  
Applicants\_Final  
↓  
Power BI Data Model  
↓  
DAX Measures and Analytical Calculations  
↓  
Three-Page Recruitment Analytics Dashboard  
↓  
Business Insights and Recommendations

Supporting audit queries operate alongside the preparation workflow to evaluate data quality, transformation accuracy, duplicate removal, and final dataset reliability.

### 2.3 Power Query Architecture

| Layer | Query | Purpose |
| --- | --- | --- |
| Staging | stg\_Applicants\_Raw | Reference original recruitment records |
| Cleaning | Applicants\_Clean | Apply cleaning and standardization procedures |
| Deduplication | Applicants\_Deduplicated | Remove matching application combinations |
| Final Output | Applicants\_Final | Provide the final analytical dataset |
| Audit | audit\_DeduplicationSummary | Reconcile record counts and duplicate removals |
| Audit | audit\_ColumnQuality | Evaluate column-level data quality |
| Audit | audit\_TransformationErrors | Identify transformation-related errors |
| Audit | audit\_DataTypes | Verify analytical field data types |
| Audit | audit\_Errors | Identify remaining error values |
| Audit | audit\_MissingValues | Evaluate missing and null values |
| Audit | audit\_Duplicates | Identify potential duplicate applications |
| Audit | audit\_Dates | Identify invalid recruitment date sequences |
| Audit | audit\_Numbers | Identify numerical anomalies |
| Audit | audit\_SourceComparison | Compare original and transformed dataset outputs |

The ten audit queries are maintained as supporting validation evidence and are separate from the four visible Power BI model tables.

---

## 3. Detailed Transformation Register

### 3.1 Excel Power Query Transformations

| ID | Transformation | Applied Rule | Purpose | Status |
| --- | --- | --- | --- | --- |
| TR-001 | Source Staging | Read Excel Table1 using Excel.CurrentWorkbook | Establish the source connection | Implemented |
| TR-002 | Initial Data Types | Apply initial source-type declarations | Support source loading | Implemented |
| TR-003 | Source Error Handling | Define replacement of source errors with null | Prevent error propagation | Previously bypassed; verification pending |
| TR-004 | Header Normalization | Correct selected header differences and trailing spaces | Standardize field headers | Implemented |
| TR-005 | Column Renaming | Convert source headers into analytical field names | Improve readability and consistency | Implemented |
| TR-006 | Column Removal | Remove eight unnecessary fields | Reduce irrelevant and sensitive information | Implemented |
| TR-007 | Text Trimming | Apply Text.Trim | Remove leading and trailing whitespace | Implemented |
| TR-008 | Text Cleaning | Apply Text.Clean | Remove nonprintable characters | Implemented |
| TR-009 | Capitalization | Apply Text.Upper to selected categorical fields | Improve grouping consistency | Implemented |
| TR-010 | Personnel Name Formatting | Apply Text.Proper to selected personnel fields | Standardize name presentation | Implemented |
| TR-011 | Month Spelling Correction | Apply configured month spelling replacements | Resolve inconsistent month labels | Implemented |
| TR-012 | Recruitment Source Standardization | Replace FACE BOOK with FACEBOOK | Standardize recruitment source categories | Implemented |
| TR-013 | MRF Placeholder Handling | Replace BUFFER with null where encountered | Prevent invalid MRF date values | Implemented |
| TR-014 | Data Type Conversion | Define intended date, text, and numerical types | Establish analytical field types | Previously bypassed; verification pending |
| TR-015 | Malformed Date Correction | Apply documented ApplicationDate text replacement | Correct an identified date representation | Implemented; interpretation requires verification |
| TR-016 | Deduplication | Apply Table.Distinct using five matching fields | Remove duplicate application combinations | Implemented; retention review pending |
| TR-017 | Record Sorting | Sort records by source serial number | Establish consistent record order | Implemented |
| TR-018 | Final Dataset Reference | Reference Applicants\_Deduplicated | Establish final analytical output | Implemented |

### 3.2 Downstream Power BI Integration Register

The following activities were implemented or reported during analytical model development. These activities are separate from the original Excel Power Query transformation workflow.

| ID | Activity | Description | Status |
| --- | --- | --- | --- |
| BI-001 | Final Dataset Import | Load Applicants\_Final into Power BI | Implemented |
| BI-002 | Contact Number Data Type | Maintain ContactNumber as Text | Error resolution reported |
| BI-003 | Date Dimension | Establish DimDate for consistent time-based reporting | Confirmed |
| BI-004 | Date Attributes | Establish Date, Month Name, Month Number, Quarter, Year, and Year Month | Confirmed |
| BI-005 | Date Relationship | Connect DimDate to Applicants\_Final using ApplicationDate | Reported implemented; settings require verification |
| BI-006 | Recruitment Stage Table | Establish RecruitmentStages for recorded interview-stage analysis | Confirmed |
| BI-007 | Data Quality Fields Table | Establish DataQualityFields for missing-value analysis | Confirmed |
| BI-008 | Recruitment KPI Development | Create application, hiring, and interview measures | Confirmed |
| BI-009 | Data Quality Measures | Create missing-value and chronology measures | Confirmed |
| BI-010 | Minimum Volume Treatment | Establish a 30-application threshold for selected comparisons | Confirmed in DAX |
| BI-011 | Conditional Formatting | Create dynamic color measures for recruitment visuals | Confirmed |
| BI-012 | Analytical Summaries | Create dynamic summaries for Pages 1, 2, and 3 | Confirmed |
| BI-013 | Dashboard Scope Revision | Remove the fourth dashboard page | Completed as reported |
| BI-014 | Model Inventory Review | Review 27 DAX measures and four visible model tables | Completed |

The existence of valid DAX measures confirms model object development but does not independently establish calculation accuracy or final data quality acceptance.

---

## 4. Column Removal Log

### 4.1 Removed Fields

The following eight fields were removed from Applicants\_Clean.

| Removed Column | Reason for Removal |
| --- | --- |
| MiddleName | Redundant separate name component for aggregated analytics |
| MiddleInitial | Not required for recruitment performance reporting |
| NameSuffix | Not required for core recruitment KPIs |
| FacebookAccount | Personal identifier unnecessary for analytical reporting |
| HomeAddress | Sensitive personal information outside the analytical scope |
| CivilStatus | Outside the current recruitment analytics objectives |
| IQTestScore | Source values do not represent reliable usable numerical scores |
| IQTestRemarks | Original field contains no usable recorded values |

### 4.2 Column Reduction Summary

| Metric | Result |
| --- | --- |
| Original Columns | 48 |
| Removed Columns | 8 |
| Final Analytical Columns | 40 |
| Column Reduction Rate | 16.67% |

The original source workbook retains the removed fields for controlled traceability.

### 4.3 Data Minimization

Applicant-level identifiers retained for deduplication and record reconciliation must be protected.

These fields include:

- ApplicantFullName
- ContactNumber
- Other identifying recruitment information

Personal identifiers must not be unnecessarily displayed in public dashboard visuals, portfolio screenshots, or published analytical datasets.

The removal of eight fields reduces unnecessary information but does not independently establish that the remaining dataset is anonymous.

### 4.4 Dashboard Scope Considerations

The removal of the fourth dashboard page does not automatically require additional source columns to be deleted.

Further column removal must consider:

- Power Query dependencies.
- Deduplication requirements.
- Data quality audit requirements.
- DAX measure dependencies.
- Model relationships.
- Calculated columns and tables.
- Requirements of the three retained dashboard pages.

The previously documented 40-column Applicants\_Final output remains the baseline until the latest complete column inventory is verified.

---

## 5. Text Standardization Rules

### 5.1 Text Trimming and Cleaning

Power Query applies Text.Trim and Text.Clean to selected recruitment fields to remove unnecessary whitespace and nonprintable characters.

Documented fields include:

- PositionCode
- Position
- Branch
- Area
- ReportingGroup
- RecruitmentStatus
- RecruitmentSource
- ReferralSource
- RecruitmentInCharge
- Sourcing personnel fields
- Interview feedback fields
- Hiring-related classification fields

The previously reviewed explicit text-cleaning list did not include ApplicantFullName.

Additional name normalization may be required to improve duplicate detection. Any changes must be reviewed because they may affect the five-field deduplication key and final record counts.

### 5.2 Capitalization Standardization

| Field or Category | Standardization Rule |
| --- | --- |
| RecruitmentStatus | Uppercase |
| RecruitmentSource | Uppercase |
| ReferralSource | Uppercase |
| Branch | Uppercase |
| Area | Uppercase |
| ReportingGroup | Uppercase |
| HiringCompany | Uppercase |
| Department | Uppercase |
| PositionCode | Uppercase |
| Position | Uppercase |
| Recruitment Personnel | Proper Case |
| Sourcing Personnel | Proper Case |

### 5.3 Known Text Replacements

| Original Value | Standardized Value | Purpose |
| --- | --- | --- |
| SEPTEMEBR | SEPTEMBER | Correct month spelling |
| FEBUARY | FEBRUARY | Correct month spelling |
| JANUARRY | JANUARY | Correct month spelling |
| FACE BOOK | FACEBOOK | Standardize recruitment source |

These are configured transformation rules and do not independently establish that every listed incorrect value occurred in the source dataset.

### 5.4 Recruitment Status Standardization

Recruitment status values are standardized to support consistent recruitment outcome reporting.

Standardized status classifications must distinguish:

- Hired applications.
- Failed applications.
- Declined job offers.
- Withdrawn applications.
- Pending applications.
- New applications.
- Other recorded outcomes.

The current Power BI Total Hired measure identifies records where RecruitmentStatus equals HIRED.

The P2 Analytics Summary identifies unsuccessful outcomes using the following conditions:

- RecruitmentStatus begins with FAILED.
- RecruitmentStatus contains DECLINED.
- RecruitmentStatus contains WITHDRAW.

These conditions support the current analytical summary but do not constitute a separately validated comprehensive status-mapping table.

The final recruitment status definitions must be documented in the KPI Reference.

### 5.5 Recruiter, Branch, Area, and Position Standardization

The following fields support Page 3 — Recruiter & Branch Performance.

| Field | Analytical Purpose |
| --- | --- |
| RecruitmentInCharge | Recruiter-level hiring analysis |
| Branch | Branch-level performance analysis |
| Area | Geographic recruitment performance analysis |
| Position | Position-level hiring analysis |
| PositionCode | Position identification and deduplication |

Recruiter-name variations, inconsistent branch-area mappings, and position naming inconsistencies require review to ensure that equivalent categories are grouped correctly.

Distinct recruiters, branches, areas, or positions must not be merged without supporting evidence.

---

## 6. Date, Numerical, and Data Type Transformations

### 6.1 Date Cleaning

| Identified Issue | Treatment | Status |
| --- | --- | --- |
| BUFFER in MRFDate | Replace with null where encountered | Implemented rule |
| Malformed ApplicationDate | Apply configured text replacement | Date interpretation requires verification |
| Missing ApplicationDate | Preserve null values | Reported treatment |
| Missing HireDate | Preserve null unless reliable source evidence is available | Requires final validation |
| Invalid Interview Chronology | Identify and flag affected records | Requires final review |
| Future-Dated Applications | Review against the applicable reporting cutoff | Pending |

The previously documented malformed date correction is:

| Original Value | Replacement Value |
| --- | --- |
| 02/032026 | 02/03/2026 |

The intended date and applicable date locale must be verified before the replacement is accepted as a confirmed correction.

Missing or unverified recruitment dates must not be fabricated.

### 6.2 Intended Data Type Configuration

| Field | Intended Data Type | Analytical Purpose |
| --- | --- | --- |
| ApplicationDate | Date | Application-based reporting |
| HireDate | Date | Hiring outcome analysis |
| InitialInterviewDate | Date | Initial interview analysis |
| SecondInterviewDate | Date | Second interview analysis |
| FinalInterviewDate | Date | Final interview analysis |
| ContactNumber | Text | Preserve contact identifiers |
| RecruitmentStatus | Text | Recruitment outcome classification |
| RecruitmentInCharge | Text | Recruiter performance analysis |
| Branch | Text | Branch-level grouping |
| Area | Text | Regional grouping |
| Position | Text | Position-level grouping |
| PositionCode | Text | Position identification |
| HiringTurnaroundTime | Whole Number | Numerical turnaround-time validation |
| Age | Whole Number | Numerical field validation |

The exact latest column names and data types must be reconciled against the complete Applicants\_Final schema.

### 6.3 Previously Identified Power Query Data Type Issue

The previously reviewed Applicants\_Clean query returned the following step:

`#"Corrected Invalid Dates"`

Instead of the intended final data type conversion step:

`#"Fixed Data Types"`

Consequently, the intended final type conversion did not contribute to the returned query output.

The previously saved audit\_DataTypes results indicated that several columns retained Any or DateTime types rather than their intended analytical data types.

**Required Corrective Action**

- Review the latest Applicants\_Clean M code.
- Verify that all intended transformation steps are connected.
- Confirm the returned final step.
- Refresh all dependent queries.
- Revalidate the final analytical data types.

**Status:** Verification pending.

### 6.4 Contact Number Data Type Treatment

During Power BI integration, a data conversion error was encountered because some ContactNumber values contained multiple telephone numbers within a single field.

Contact numbers are identifiers rather than numerical measurements.

The appropriate data type is Text.

This treatment supports:

- Preservation of leading zeros.
- Retention of telephone number formatting.
- Prevention of numerical conversion errors.
- Consistent duplicate-record identification.

The Power BI ContactNumber conversion error was reported as resolved.

The current Missing Contact Numbers measure also uses text-based blank and whitespace checks.

Successful Power BI loading does not independently establish that all previously bypassed Excel Power Query data-type transformations have been corrected.

**Status:** Power BI error resolution reported; upstream verification pending.

### 6.5 Source Error Handling

The previously reviewed query contained the step:

`#"Replaced All Source Errors"`

However, the subsequent header-renaming operation referenced Source directly.

The error-replacement step therefore did not contribute to the active transformation chain.

Relevant source error values may include:

- \#NAME?
- \#SPILL!
- \#REF!
- \#VALUE!

The intended treatment is to replace applicable invalid source cell errors with null while maintaining traceability through supporting audit queries.

Replacing an error with null does not establish that the underlying information has been recovered.

**Required Corrective Action**

Verify the active transformation chain and refresh audit\_Errors and audit\_TransformationErrors.

**Status:** Verification pending.

### 6.6 Missing Value Treatment

| Field | Treatment |
| --- | --- |
| ContactNumber | Preserve missing values and identify through validation measures |
| ApplicationDate | Retain null when unresolved; document date-filtering implications |
| InitialInterviewDate | Retain missing values |
| SecondInterviewDate | Retain missing values |
| FinalInterviewDate | Retain missing values |
| HireDate | Retain missing values unless reliable evidence establishes the correct date |
| RecruitmentStatus | Investigate before assigning unsupported classifications |
| RecruitmentInCharge | Evaluate impact on recruiter performance reporting |
| Branch | Evaluate impact on branch-level reporting |
| Area | Evaluate impact on geographic analysis |

Missing later-interview dates or hire dates may be expected for candidates who did not reach the corresponding recruitment stages.

Missing values must therefore be distinguished between expected process-related gaps and critical data quality issues.

### 6.7 Date Sequence Validation

Previously identified chronology warnings include:

- SECOND INTERVIEW BEFORE APPLICATION
- SECOND INTERVIEW BEFORE INITIAL

The current Power BI model also contains a measure named Initial Interview Before Application.

This measure counts application records where both ApplicationDate and InitialInterviewDate are available and InitialInterviewDate occurs before ApplicationDate.

The existence of this measure confirms that a chronology-checking calculation has been implemented. It does not independently establish the number of affected records.

Records containing chronology anomalies may remain eligible for general application and recruitment status counts.

They must be excluded from affected duration calculations when the relevant dates are unreliable.

### 6.8 Numerical Anomaly Treatment

Negative recruitment turnaround-time values were previously identified as a data quality concern.

The following rules apply:

- Investigate negative values against source dates.
- Do not automatically replace negative values with zero.
- Do not fabricate replacement values.
- Preserve traceability for any verified correction.
- Exclude unreliable values from affected duration calculations.
- Document unresolved anomalies in the Data Quality Report.

Time-to-hire and interview-duration analysis are not mandatory components of the current three-page dashboard scope.

### 6.9 Reporting Date Standardization

The current Power BI model includes a DimDate table containing six visible columns.

| Column | Purpose |
| --- | --- |
| Date | Date-level filtering |
| Month Name | Month-based reporting |
| Month Number | Chronological month sorting |
| Quarter | Quarterly analysis |
| Year | Annual reporting |
| Year Month | Combined monthly reporting period |

The reported model relationship is:

`DimDate[Date] (1) → Applicants_Final[ApplicationDate] (*)`

This relationship supports application-based time filtering.

The relationship configuration and Month Name sorting behavior remain subject to verification.

Previously documented date-related findings include:

| Finding | Historical Count |
| --- | --- |
| Source ApplicationMonth and ApplicationDate mismatches | 57 |
| Future-dated applications in the original snapshot | 80 |

These findings require refreshed validation before they can be presented as current anomaly counts.

---

## 7. Deduplication Log

### 7.1 Deduplication Rule

Potential duplicate applications are identified using a five-field application-level matching combination.

| Field | Matching Requirement |
| --- | --- |
| ApplicantFullName | Exact stored applicant-name value |
| ContactNumber | Exact stored contact-number value |
| ApplicationDate | Same application-date value |
| PositionCode | Same position code |
| Branch | Same branch |

The five-field key identifies matching application combinations rather than permanently identifying unique individuals.

The same individual may legitimately apply for different positions, branches, or recruitment periods.

### 7.2 Deduplication Method

The documented Power Query workflow uses Table.Distinct to remove records matching the five-field application key.

The remaining records are sorted using the source serial number.

Because sorting occurs after deduplication, it does not determine which record is retained within a matching duplicate group.

### 7.3 Deduplication Results

| Metric | Result |
| --- | --- |
| Original Records | 10,616 |
| Cleaned Records | 10,616 |
| Deduplicated Records | 10,445 |
| Records Removed | 171 |
| Removal Rate | 1.61% |
| Duplicate Groups Under Exact Matching | 143 |

**Removal Rate Calculation**

Removal Rate = Removed Records ÷ Cleaned Records × 100

Removal Rate = 171 ÷ 10,616 × 100

Removal Rate = 1.61%

These results represent the previously saved transformation output.

### 7.4 Duplicate Record-Retention Review

Eight duplicate groups were previously identified as containing conflicting recruitment statuses.

Automatically retaining one record may discard important recruitment information.

Relevant fields for retained-record review include:

- RecruitmentStatus
- HireDate
- Interview dates
- Interview feedback
- RecruitmentInCharge
- Other recruitment outcome information

The retained record should be supported by an appropriate, documented selection rule.

A proposed review procedure is to determine:

1. Whether matching records represent the same application.
2. Whether one record is a verified update of another.
3. Whether the records contain conflicting recruitment outcomes.
4. Whether one record contains more complete and reliable information.
5. Whether source evidence supports retaining a particular record.

This review procedure has not been confirmed as completed.

### 7.5 Duplicate Audit Reconciliation

The previously saved audit\_Duplicates output reported:

| Measure | Audit Result |
| --- | --- |
| Duplicate Groups | 141 |
| Potential Excess Records | 169 |

Comparison against the implemented deduplication output:

| Metric | Actual Deduplication | Duplicate Audit | Difference |
| --- | --- | --- | --- |
| Duplicate Groups | 143 | 141 | 2 |
| Removed or Excess Records | 171 | 169 | 2 |

The previously documented explanation is that audit\_Duplicates excludes records with missing required matching fields, while the actual deduplication query does not apply the same exclusion.

The audit and deduplication procedures must either use consistent eligibility rules or explicitly document their methodological differences.

**Status:** Final reconciliation pending.

### 7.6 Impact on Recruitment KPIs

Changes to duplicate identification or record-retention rules may affect:

- Total Applications.
- Total Hired.
- Hiring Rate.
- Interview counts.
- Recruitment status distributions.
- Recruiter hiring rates.
- Branch hiring rates.
- Area hiring rates.
- Position hiring rates.
- Data quality counts.
- Dynamic analytical summaries.

Any changes to the deduplication procedure require affected DAX measures and dashboard results to be refreshed and reconciled.

---

## 8. Final Analytical Dataset and Power BI Integration

### 8.1 Final Query

Applicants\_Final is defined as a reference to Applicants\_Deduplicated.

The previously reviewed query contains no additional transformation operations.

| Attribute | Result |
| --- | --- |
| Final Query | Applicants\_Final |
| Source Query | Applicants\_Deduplicated |
| Previously Documented Records | 10,445 |
| Previously Documented Columns | 40 |
| Analytical Grain | Application-level record after deduplication |
| Power BI Integration | Implemented |
| Final Data Quality Acceptance | Pending |

The 10,445 application records do not necessarily represent 10,445 distinct individuals.

### 8.2 Actual Power BI Table Inventory

The current Power BI model contains four visible tables.

| Table | Classification | Purpose | Measures |
| --- | --- | --- | --- |
| Applicants\_Final | Primary analytical table | Store recruitment application records and primary analytical measures | 25 |
| DimDate | Date dimension | Support date filtering and reporting | 0 |
| RecruitmentStages | Supporting analytical table | Support recorded recruitment-stage analysis | 1 |
| DataQualityFields | Supporting validation table | Support missing-field analysis | 1 |
| Total |  |  | 27 |

### 8.3 Power BI Column Inventory Summary

| Table | Identified Columns | Verification Status |
| --- | --- | --- |
| Applicants\_Final | 40 | Previously documented Power Query output; complete Power BI column inventory pending |
| DimDate | 6 | Confirmed in model screenshot |
| RecruitmentStages | 2 | Confirmed in model screenshot |
| DataQualityFields | 1 | Confirmed in model screenshot |
| Expected Total | 49 | Subject to complete model inventory verification |

The expected total excludes measures and assumes that the Applicants\_Final column count remains unchanged.

### 8.4 RecruitmentStages Table

| Column | Purpose |
| --- | --- |
| Stage | Recruitment-stage category |
| StageOrder | Recruitment-stage display order |

Associated measure:

- Funnel Stage Count

The Funnel Stage Count measure selects the appropriate application, interview, or hiring count according to the current Stage category.

These counts describe recorded interview coverage and hiring outcomes. They do not independently establish verified sequential stage progression or stage-to-stage conversion.

### 8.5 DataQualityFields Table

| Column | Purpose |
| --- | --- |
| Field | Recruitment field category used for missing-value analysis |

Associated measure:

- Missing Field Count

The Missing Field Count measure evaluates missing values for selected recruitment field categories.

The table remains present in the Power BI model despite the removal of the fourth dashboard page.

It may be retained for internal validation purposes, subject to dependency review.

### 8.6 DAX Measure Inventory

The exported Power BI measure inventory contains 27 measures.

| Measure Category | Count |
| --- | --- |
| Core Recruitment KPIs | 3 |
| Interview and Pipeline Metrics | 7 |
| Data Quality Metrics | 6 |
| Minimum Volume Flag | 1 |
| Dynamic Analytical Summaries | 3 |
| Conditional Formatting Measures | 7 |
| Total | 27 |

All 27 measures have a Valid metadata state in the provided export.

This indicates their reported model state but does not independently establish that their calculation results have been reconciled against source records.

Detailed measure definitions and expressions are maintained in:

`06_FCRAI_KPI_Reference`

### 8.7 Implemented Data Quality Measures

The following six measures support internal analytical validation.

| Measure | Home Table | Implemented Purpose |
| --- | --- | --- |
| Missing Contact Numbers | Applicants\_Final | Count blank or empty contact-number values |
| Missing Application Dates | Applicants\_Final | Count records with missing application dates |
| Hired Without Hire Date | Applicants\_Final | Count HIRED records with missing HireDate |
| Missing Contact Rate | Applicants\_Final | Calculate the proportion of records with missing contact numbers |
| Initial Interview Before Application | Applicants\_Final | Count records with initial interviews occurring before application dates |
| Missing Field Count | DataQualityFields | Return the missing-value count for the selected field category |

These measures remain available for data quality assessment even without a dedicated data quality dashboard page.

The actual evaluated results must be recorded separately in the Data Quality Report.

### 8.8 Core Recruitment Measure Implementation

| Measure | Implemented Calculation |
| --- | --- |
| Total Applications | Count rows in Applicants\_Final under the applicable filter context |
| Total Hired | Count Applicants\_Final rows with RecruitmentStatus equal to HIRED |
| Hiring Rate | Divide Total Hired by Total Applications, returning zero when division cannot be performed |

The implemented Total Applications measure does not contain an additional eligibility filter beyond the current model filter context.

The reliability of this measure therefore depends on the suitability of records retained in Applicants\_Final.

The current Hiring Rate measure returns zero rather than blank when its denominator is zero. This behavior must be reconciled with the documented KPI governance requirements.

### 8.9 Performance Comparison Treatment

The Power BI model contains a Minimum Volume Flag measure using a threshold of 30 applications.

| Application Volume | Flag |
| --- | --- |
| At least 30 applications | 1 |
| Fewer than 30 applications | 0 |

The threshold is also used in selected Page 3 conditional formatting measures and its analytical summary.

This rule supports the interpretation of low-volume performance comparisons but does not independently establish statistical significance.

### 8.10 Final Dashboard Scope

Applicants\_Final supports the following three dashboard pages.

| Page | Dashboard Title | Analytical Coverage |
| --- | --- | --- |
| Page 1 | Recruitment Overview | Overall recruitment volume, hiring outcomes, hiring rates, and recruitment trends |
| Page 2 | Recruitment Status & Pipeline | Recruitment status distribution, unsuccessful outcomes, and recorded interview feedback |
| Page 3 | Recruiter & Branch Performance | Hiring performance across recruiters, branches, areas, and positions |

Applicable dashboard slicers include:

- Year
- Month
- Branch
- Recruiter

The following dynamic analytical summary measures are available:

- P1 Analytics Summary
- P2 Analytics Summary
- P3 Analytics Summary

The removal of the fourth dashboard page does not change the original data cleaning and transformation methodology.

---

## 9. Transformation Validation Findings

### 9.1 Validation Register

| ID | Validation Area | Recorded Finding | Current Status |
| --- | --- | --- | --- |
| VF-01 | Record Counts | 10,616 original records reduced to 10,445 | Historical baseline |
| VF-02 | Column Reduction | 48 columns reduced to 40 | Historical baseline |
| VF-03 | Duplicate Removal | 171 matching records removed | Historical baseline |
| VF-04 | Data Types | Intended type-conversion step previously bypassed | Verification pending |
| VF-05 | Source Error Handling | Error-replacement step previously bypassed | Verification pending |
| VF-06 | ContactNumber | Power BI numerical conversion error | Resolution reported |
| VF-07 | Duplicate Retention | Eight groups contain conflicting statuses | Review pending |
| VF-08 | Duplicate Audit | 169 flagged excess records versus 171 actual removals | Reconciliation pending |
| VF-09 | Date Chronology | Invalid interview date sequences identified | Review pending |
| VF-10 | Application Month | 57 historical month/date mismatches | Refresh required |
| VF-11 | Future Dates | 80 future-dated applications in original snapshot | Refresh required |
| VF-12 | Source Comparison | Audit compares row and column counts | Additional validation recommended |
| VF-13 | Power BI Integration | Applicants\_Final loaded successfully | Implemented |
| VF-14 | Power BI Tables | Four visible model tables identified | Confirmed |
| VF-15 | DAX Measures | 27 measures with Valid metadata state | Confirmed |
| VF-16 | Data Quality Measures | Six data quality measures implemented | Confirmed |
| VF-17 | Dashboard Scope | Three dashboard pages retained | Confirmed as reported |
| VF-18 | KPI Eligibility | Total Applications counts all rows within filter context | Eligibility review pending |
| VF-19 | Zero-Denominator Treatment | Hiring Rate returns zero | Documentation alignment required |

### 9.2 Validation Status Definitions

| Status | Definition |
| --- | --- |
| Implemented | Operation exists in the documented workflow |
| Confirmed | Model object or expression is supported by available evidence |
| Historical Baseline | Previously recorded result requiring refresh before final acceptance |
| Reported Resolved | Resolution reported but not independently verified |
| Verification Pending | Latest code, configuration, or output requires inspection |
| Reconciliation Pending | Differences between documented results require investigation |
| Accepted Limitation | Unresolved issue documented with an appropriate analytical treatment |

### 9.3 Validation Principles

- A successful Power BI refresh does not independently establish data quality.
- Valid DAX metadata does not establish business calculation accuracy.
- Historical record counts must be reconciled against current dataset outputs.
- Missing values must be evaluated according to recruitment process context.
- Unsupported analytical assumptions must not be presented as verified facts.
- Changes to the dashboard scope must not invalidate existing audit evidence.

Detailed anomaly counts, affected fields, remediation results, and final quality acceptance must be documented in:

`04_FCRAI_Data_Quality_Report`

---

## 10. Pending Corrective Actions

### 10.1 Corrective Action Register

| ID | Priority | Required Action | Status |
| --- | --- | --- | --- |
| CA-01 | High | Verify the active Applicants\_Clean transformation chain | Pending |
| CA-02 | High | Confirm intended data-type conversions are active | Pending |
| CA-03 | High | Confirm source error replacement is connected to the active query | Pending |
| CA-04 | High | Review eight duplicate groups with conflicting recruitment statuses | Pending |
| CA-05 | High | Reconcile duplicate audit eligibility with actual removals | Pending |
| CA-06 | High | Review future-dated application records | Pending |
| CA-07 | High | Verify recruitment status classifications | Pending |
| CA-08 | High | Verify application eligibility and retained-record suitability | Pending |
| CA-09 | Medium | Reconcile ApplicationMonth with ApplicationDate | Pending |
| CA-10 | Medium | Refresh all ten supporting audit queries | Pending |
| CA-11 | Medium | Verify the latest Applicants\_Final column names and data types | Pending |
| CA-12 | Medium | Reconcile original, cleaned, deduplicated, and final record counts | Pending |
| CA-13 | Medium | Confirm ContactNumber remains Text throughout the workflow | Resolution reported; verification pending |
| CA-14 | Medium | Review applicant-name normalization | Pending |
| CA-15 | Medium | Validate date relationship and blank-date behavior | Pending |
| CA-16 | Medium | Review model dependencies associated with the removed dashboard page | Pending |
| CA-17 | Medium | Complete Power BI measure inventory extraction | Completed |
| CA-18 | Medium | Identify visible Power BI model tables | Completed |
| CA-19 | Medium | Extract complete Power BI column inventory | Pending |
| CA-20 | Medium | Extract calculated table definitions | Pending |
| CA-21 | Medium | Extract complete relationship inventory | Pending |
| CA-22 | Medium | Reconcile Power BI data quality measures against Excel audit results | Pending |
| CA-23 | Medium | Align Hiring Rate zero-denominator behavior with KPI governance | Pending |
| CA-24 | Medium | Review negative turnaround-time values | Pending |

### 10.2 Final Data Preparation Checklist

#### Source and Query Validation

- Confirm original source workbook preservation.
- Verify source staging.
- Review the latest Applicants\_Clean M code.
- Confirm all intended transformations are connected.
- Verify source error treatment.
- Verify final data-type conversions.
- Confirm unnecessary field removal.

#### Text and Category Validation

- Verify text trimming and cleaning.
- Verify capitalization standardization.
- Review recruitment status values.
- Review recruiter-name consistency.
- Verify branch-area mappings.
- Verify position and position-code consistency.
- Verify recruitment source standardization.

#### Date and Numerical Validation

- Verify malformed date replacements.
- Review missing application dates.
- Review missing hiring dates.
- Review invalid interview chronology.
- Review application month/date mismatches.
- Review future-dated applications.
- Review negative recruitment turnaround-time values.
- Document accepted date-related limitations.

#### Deduplication Validation

- Establish five-field deduplication key.
- Implement deduplication workflow.
- Document previously saved removal counts.
- Verify applicant-name and contact-number normalization.
- Review conflicting duplicate groups.
- Verify retained-record selection rules.
- Reconcile duplicate audit results.
- Confirm legitimate repeat applications are preserved.

#### Power BI Integration

- Load Applicants\_Final.
- Establish DimDate.
- Establish RecruitmentStages.
- Establish DataQualityFields.
- Develop core recruitment measures.
- Develop data quality measures.
- Establish minimum-volume treatment.
- Develop conditional formatting measures.
- Develop dynamic analytical summaries.
- Extract measure inventory.
- Identify four visible model tables.
- Revise dashboard scope to three pages.
- Verify complete column inventory.
- Verify calculated table definitions.
- Verify relationship configuration.
- Reconcile calculated KPI results.
- Review dependencies of unused model objects.

#### Final Data Quality Acceptance

- Refresh all preparation queries.
- Refresh all ten audit queries.
- Reconcile final record counts.
- Verify final analytical columns.
- Reconcile Excel audit results with Power BI data quality measures.
- Document unresolved anomalies.
- Complete the Data Quality Report.
- Finalize the Data Dictionary.
- Finalize the KPI Reference.
- Finalize the Data Model Documentation.
- Verify privacy-safe analytical reporting.

### 10.3 Transformation Acceptance Criteria

The data preparation and transformation phase will be considered complete when:

- All intended transformation steps contribute to the correct final query output.
- Record counts and column counts are reconciled.
- Data types are verified against the intended analytical schema.
- Duplicate-record selection rules are reviewed and documented.
- Critical anomalies are resolved or accepted with documented limitations.
- Missing and invalid value treatments are traceable.
- Power BI refreshes the intended analytical dataset successfully.
- Data quality measures reconcile with supporting audit results.
- Recruitment KPI definitions align with the actual implementation.
- Required project documentation is completed.

---

## 11. Transformation Conclusion

The FCRAI project has implemented a structured data cleaning and transformation workflow using Microsoft Excel and Power Query.

The workflow includes source staging, field standardization, unnecessary column removal, text normalization, date handling, deduplication, and preparation of a designated final analytical dataset.

The previously documented transformation results are summarized below.

| Metric | Result |
| --- | --- |
| Original Records | 10,616 |
| Final Records | 10,445 |
| Duplicate Records Removed | 171 |
| Record Removal Rate | 1.61% |
| Original Columns | 48 |
| Final Columns | 40 |
| Columns Removed | 8 |
| Column Reduction Rate | 16.67% |
| Documented Preparation Queries | 4 |
| Documented Audit Queries | 10 |

The final analytical dataset has subsequently been integrated into Power BI.

The current Power BI implementation includes:

- Four visible model tables.
- Twenty-seven DAX measures.
- Six data quality measures.
- Three core recruitment KPI measures.
- Three dynamic analytical summary measures.
- Seven conditional formatting measures.
- A minimum-volume threshold of 30 applications.
- Three interactive analytical dashboard pages.

The three retained dashboard pages are:

1. Recruitment Overview.
2. Recruitment Status & Pipeline.
3. Recruiter & Branch Performance.

The removal of the fourth dashboard page does not invalidate the existing data cleaning workflow, supporting audit queries, or internal data quality measures.

However, previously identified technical findings involving bypassed transformation steps, duplicate-record selection, audit reconciliation, date inconsistencies, and final schema verification remain subject to confirmation.

The existence of a functioning analytical dashboard and valid DAX measures does not independently establish final data quality acceptance.

**Overall Transformation Status: IMPLEMENTED AND INTEGRATED WITH POWER BI — FINAL VALIDATION PENDING**

The original source workbook, Power Query transformation logic, audit evidence, and documentation revision history must remain preserved to support project traceability and reproducibility.

---

## 12. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | November 16, 2026 | Documented implemented Power Query workflow, column removal, text standardization, date handling, deduplication results, and technical findings |
| 1.1 | November 26, 2026 | Aligned the transformation log with Project Charter v1.2, incorporated reported Power BI integration, ContactNumber error resolution, DimDate implementation, and revised three-page dashboard scope |
| 1.2 | November 26, 2026 | Incorporated actual Power BI measure inventory, four visible model tables, supporting table structures, six data quality measures, minimum-volume treatment, implemented KPI behavior, updated validation findings, and revised corrective action register |

---

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Data Cleaning & Transformation Log — Version 1.2**

**November 26, 2026**

**END OF DOCUMENT**
