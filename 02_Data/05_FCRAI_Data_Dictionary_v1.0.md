# 05\_FCRAI\_Data\_Dictionary\_v1\.0

# DATA DICTIONARY

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Document Version:** 1.0  
**Date:** November 16, 2026  
**Project Phase:** Data Preparation and Data Modeling  
**Prepared By:** Benedict V. Policarpio  
**Document Status:** Draft — Final Data Type Validation Pending

---

## 1. Purpose

The Data Dictionary defines the structure, meaning, observed data types, recommended types, and analytical usage of the final FastCash recruitment dataset.

It supports consistent interpretation of recruitment fields throughout data transformation, Power BI modeling, KPI calculation, and dashboard development.

This dictionary is based on the saved `Applicants_Final` dataset and `audit_DataTypes` query.

---

## 2. Dataset Information

| Attribute | Description |
| --- | --- |
| Dataset Name | Applicants\_Final |
| Source | 2026\_FC\_APPLICANTS\_DATA\_BASE.xlsx |
| Source Staging Query | stg\_Applicants\_Raw |
| Cleaned Query | Applicants\_Clean |
| Deduplicated Query | Applicants\_Deduplicated |
| Final Records | 10,445 |
| Final Columns | 40 |
| Intended Data Grain | One deduplicated recruitment application |
| Primary Analytical Tool | Microsoft Power BI |
| Unique Application Identifier | Not yet verified |

**Data Grain Note**

The dataset represents application records, not necessarily unique individuals.

An applicant may appear in more than one legitimate application if application dates, positions, or branches differ.

---

## 3. Field Definitions

### 3.1 Applicant and Application Identification

| Column Name | Observed Type | Target Type | Definition |
| --- | --- | --- | --- |
| `S/N` | Whole Number | Text or Whole Number | Original source serial number; not yet established as a unique identifier |
| ApplicantFullName | Text | Text | Applicant's recorded full name |
| YearCovered | Whole Number | Whole Number | Year assigned to the recruitment record |
| ApplicationDate | Any | Date | Date the application was recorded |
| ApplicationMonth | Text | Text | Recorded application month label |
| LastName | Text | Text | Applicant's surname |
| FirstName | Text | Text | Applicant's given name |
| ContactNumber | Any | Text | Applicant contact number or numbers |
| PositionCode | Text | Text | Identifier for the applied position |
| Position | Text | Text | Position or job title associated with the application |

**Validation Notes**

ContactNumber must be stored as text to preserve number formatting, leading zeros, and multiple-number representations.

ApplicationMonth should be reconciled with ApplicationDate.

The original source serial number must not be used as a stable unique application key without verification.

---

### 3.2 Recruitment Ownership and Organization

| Column Name | Observed Type | Target Type | Definition |
| --- | --- | --- | --- |
| SourcingInCharge | Text | Text | Person responsible for sourcing the applicant |
| RecruitmentInCharge | Text | Text | Person responsible for recruitment processing |
| Branch | Text | Text | Branch associated with the recruitment application |
| Area | Text | Text | Geographic or organizational area |
| ReportingGroup | Text | Text | Internal reporting group |
| HiringCompany | Text | Text | Company associated with the hiring process |
| Department | Text | Text | Department associated with the applied role |
| RecruitmentSource | Text | Text | Reported channel where the application originated |
| ReferralSource | Text | Text | Recorded referral information, where available |

**Validation Notes**

Branch and Area should be checked for consistent relationships.

RecruitmentSource currently contains only FACEBOOK in the saved final dataset, preventing cross-source performance comparison.

ReferralSource is highly incomplete and should not be assumed to represent all application origins.

---

### 3.3 Recruitment Process and Status

| Column Name | Observed Type | Target Type | Definition |
| --- | --- | --- | --- |
| MRFDate | Any | Date | Recorded date associated with a manpower request |
| RecruiterEndorsementDate | DateTime | Date | Date the applicant was endorsed to the recruiter |
| MovementMonth | Text | Text | Recorded month associated with recruitment movement |
| RecruitmentStatus | Text | Text | Recorded recruitment stage or outcome |
| InitialInterviewDate | DateTime | Date | Date of the initial interview |
| InitialInterviewFeedback | Text | Text | Recorded initial interview assessment |
| SecondInterviewEndorsementDate | DateTime | Date | Date of endorsement for second interview |
| SecondInterviewDate | DateTime | Date | Date the second interview occurred |
| SecondInterviewFeedback | Text | Text | Recorded second interview assessment |
| FinalInterviewEndorsementDate | DateTime | Date | Date of endorsement for final interview |
| FinalInterviewDate | DateTime | Date | Date the final interview occurred |
| FinalInterviewFeedback | Text | Text | Recorded final interview assessment |
| WithdrawalOrDeclinedOfferReason | Text | Text | Recorded reason for withdrawal or declined job offer |

**Validation Notes**

RecruitmentStatus requires a standardized KPI classification mapping.

Interview-stage dates may be blank when the applicant did not reach the corresponding stage.

Chronology issues must be checked before interview-duration metrics are calculated.

MRFDate has substantial missingness and is not suitable for universal time-based calculations without eligibility restrictions.

---

### 3.4 Hiring Outcome and Turnaround

| Column Name | Observed Type | Target Type | Definition |
| --- | --- | --- | --- |
| HireDate | DateTime | Date | Recorded date of hiring |
| HireMonth | Text | Text | Recorded month associated with hiring |
| HiringTurnaroundTime | Any | Whole Number | Recorded recruitment turnaround duration |
| HiringTurnaroundCompliance | Text | Text | Recorded classification of compliance with hiring turnaround expectations |

**Validation Notes**

HiringTurnaroundTime requires verification of its calculation method and unit, which may be days but is not yet formally confirmed.

Missing HireDate values are expected for many non-hired applications.

Records classified as HIRED but missing HireDate should be investigated.

HireMonth should be reconciled with HireDate before use in reporting.

---

### 3.5 Additional Applicant Attributes

| Column Name | Observed Type | Target Type | Definition |
| --- | --- | --- | --- |
| EducationalAttainment | Any | Text | Applicant's recorded educational attainment |
| Gender | Any | Text | Applicant's recorded gender |
| Age | Any | Whole Number | Applicant's recorded age |
| TrainingBatchNumber | Any | Text | Recorded training batch identifier |

**Validation Notes**

These fields have extremely high missingness in the saved final dataset.

They should not be used for population-wide demographic or training analyses without adequate coverage and appropriate data governance controls.

TrainingBatchNumber is treated as a categorical identifier rather than a numerical measure.

---

## 4. Summary of Data Types

The current saved dataset includes:

- Whole-number fields.
- Text fields.
- DateTime fields.
- Fields typed as Any.

Several fields currently typed as Any or DateTime are recommended to be converted into explicit Date, Text, or Whole Number types.

**Important:** The Target Type column represents the intended analytical schema. It does not mean the conversion has already been successfully applied.

Final types must be verified after correcting and refreshing the `Applicants_Clean` query.

---

## 5. Removed Fields

The following fields existed in the original source but are excluded from the cleaned analytical output.

| Removed Field | Reason |
| --- | --- |
| MiddleName | Redundant for initial analytical scope |
| MiddleInitial | Not necessary for core KPIs |
| NameSuffix | Not necessary for aggregated reporting |
| FacebookAccount | Personal identifier not required for analytics |
| HomeAddress | Sensitive attribute outside current reporting scope |
| CivilStatus | Not required for the initial analytical model |
| IQTestScore | Unusable for reliable IQ score analysis |
| IQTestRemarks | No usable values in the original source |

The excluded fields remain in the preserved source data where applicable.

---

## 6. Data Quality and Null-Handling Rules

| Field Group | Rule |
| --- | --- |
| Identity fields | Investigate missing values and preserve controlled access |
| ApplicationDate | Required for date-based application reporting |
| RecruitmentStatus | Must map to validated KPI classifications |
| Branch and PositionCode | Required for reliable segment analysis |
| Interview dates | Null may indicate the corresponding stage was not reached |
| HireDate | Null may be expected for non-hired applications |
| HiringTurnaroundTime | Validate the duration type, unit, and calculation |
| Demographic attributes | Avoid unsupported analysis due to high missingness |
| Source identifiers | Do not publish names or contact numbers in public dashboards |

---

## 7. Relationship and Modeling Considerations

### 7.1 Recommended Fact Table

**FactApplications**

Source: `Applicants_Final`

Grain: One deduplicated recruitment application.

### 7.2 Recommended Dimensions

| Dimension | Suggested Source |
| --- | --- |
| DimDate | Validated application and hiring dates |
| DimBranch | Unique branch and area relationships |
| DimPosition | PositionCode and Position |
| DimRecruitmentStatus | Verified recruitment status classifications |

The dimension structure is provisional and should be finalized during Power BI modeling.

### 7.3 Date Relationships

ApplicationDate is the recommended primary reporting date for application-volume trends.

HireDate may require a separate inactive relationship or appropriate DAX date handling for hiring-based trend measures.

Interview dates can be used for stage-based analysis only where reliable.

---

## 8. KPI Field Mapping

| KPI | Required Fields |
| --- | --- |
| Total Applications | Verified application records |
| Total Hired | RecruitmentStatus |
| Hiring Rate | Verified application and hired counts |
| Monthly Applications | ApplicationDate |
| Monthly Hires | HireDate and validated hired classification |
| Branch Hiring Rate | Branch, RecruitmentStatus |
| Position Hiring Rate | PositionCode, RecruitmentStatus |
| Area Performance | Area, RecruitmentStatus |
| Initial Screening Outcomes | RecruitmentStatus, InitialInterviewFeedback |
| Time to Hire | ApplicationDate, HireDate, or verified HiringTurnaroundTime definition |

The KPI Reference will provide the final formulas, eligibility rules, reporting periods, and exclusions.

---

## 9. Data Privacy and Access Classification

| Field Category | Examples | Handling |
| --- | --- | --- |
| Direct Personal Identifiers | ApplicantFullName, ContactNumber | Restricted use; exclude from public visuals |
| Applicant Attributes | Age, Gender, EducationalAttainment | Restricted and minimized |
| Recruitment Process Attributes | Interview dates, feedback, status | Controlled access |
| Organizational Attributes | Branch, Position, Area | Appropriate for aggregated reporting |
| Aggregated Metrics | Counts and rates | Suitable for portfolio use only when source privacy is protected |

Public portfolio materials should use synthetic data or information expressly authorized for disclosure.

---

## 10. Data Dictionary Validation Checklist

- Confirm all 40 final fields.
- Rename the source serial-number column consistently if needed.
- Verify final data types after correcting Applicants\_Clean.
- Confirm ContactNumber is stored as text.
- Verify all date fields are properly typed.
- Confirm HiringTurnaroundTime units and calculation.
- Document RecruitmentStatus classifications.
- Verify ApplicationMonth against ApplicationDate.
- Verify HireMonth against HireDate.
- Confirm null handling for optional recruitment-stage fields.
- Confirm removed fields are absent.
- Validate the analytical grain and duplicate-retention rule.
- Protect personal information from public dashboard publication.

---

## 11. Document Conclusion

The Data Dictionary establishes the intended structure and business meaning of the 40-column final FCRAI analytical dataset.

It reflects the saved workbook while identifying data types and definitions that still require verification.

The dictionary must be updated after the final Power Query corrections and before the Power BI model is considered complete.

**DATA DICTIONARY STATUS: PREPARED — FINAL SCHEMA VALIDATION PENDING**

---

## 12. Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | November 16, 2026 | Created from Applicants\_Final and audit\_DataTypes; included 40 final fields, intended data types, definitions, and modeling guidance |

---

**END OF DATA DICTIONARY**
