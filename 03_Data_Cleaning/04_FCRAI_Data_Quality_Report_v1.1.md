# 04\_FCRAI\_Data\_Quality\_Report\_v1\.1

# DATA QUALITY REPORT

**FCRAI — FastCash Recruitment Analytics & Intelligence**

| Document Information | Details |
| --- | --- |
| Document ID | 04\_FCRAI\_Data\_Quality\_Report |
| Document Version | 1.3 |
| Original Date | November 16, 2026 |
| Last Updated | November 26, 2026 |
| Prepared By | Benedict V. Policarpio |
| Project Phase | Data Quality Validation |
| Assessment Workbook | 2026\_FC\_APPLICANTS\_DATA\_BASE(1).xlsx |
| Primary Assessment Dataset | Applicants\_Final |
| Assessment Population | 10,445 Application Records |
| Document Status | Reassessed — Conditional Acceptance |

---

## 1. Executive Summary

This Data Quality Report evaluates the reliability and analytical suitability of the FastCash recruitment dataset following data cleaning, transformation, and deduplication.

The assessment was conducted through direct examination of the final Excel workbook, saved Power Query audit outputs, embedded Power Query transformation code, and independent validation of the saved analytical records.

The final dataset contains 10,445 application records and 40 columns. A total of 171 matching application records were removed from the original 10,616-record dataset.

The reassessment confirmed that no duplicate combinations remain under the implemented five-field application matching rule and that no Excel cell errors are present in the saved final dataset.

However, outstanding quality concerns remain regarding:

- Duplicate record-retention decisions.
- Invalid recruitment date sequences.
- Future-dated application records.
- Inconsistent application month labels.
- Missing recruitment information.
- Inconsistent contact-number storage types.
- Incomplete activation of intended Power Query transformations.
- Branch and area assignment consistency.

Data quality assessment remains an internal project validation activity. It is not a separate dashboard deliverable within the revised FCRAI project scope.

**Overall Data Quality Assessment: CONDITIONAL — FINAL ACCEPTANCE PENDING**

The dataset is suitable for exploratory recruitment analysis under documented limitations. Final acceptance requires appropriate verification or control of the outstanding quality issues.

---

## 2. Assessment Methodology

### 2.1 Data Quality Dimensions

| Dimension | Assessment Objective |
| --- | --- |
| Completeness | Determine whether required recruitment information is available |
| Uniqueness | Identify duplicate applications and verify retained-record suitability |
| Validity | Evaluate dates, numerical values, and data types |
| Consistency | Evaluate categorical consistency and chronological relationships |
| Accuracy | Assess whether transformed records correctly represent reliable source information |
| Integrity | Reconcile record counts and maintain dataset traceability |

### 2.2 Assessment Sources

The following sources were examined during reassessment:

- Saved Excel recruitment workbook.
- Source staging dataset.
- Cleaned recruitment dataset.
- Deduplicated recruitment dataset.
- Final analytical dataset.
- Ten saved Power Query audit outputs.
- Embedded Power Query M code.

Independent checks were performed against the saved worksheet values to verify selected audit results.

### 2.3 Audit Coverage

| Audit Query | Assessment Population | Validation Coverage |
| --- | --- | --- |
| audit\_DeduplicationSummary | Preparation stages | Record counts and duplicate removals |
| audit\_ColumnQuality | Applicants\_Clean | Column completeness and errors |
| audit\_TransformationErrors | Applicants\_Clean | Transformation errors |
| audit\_DataTypes | Applicants\_Clean | Declared column data types |
| audit\_Errors | Applicants\_Clean | Cell-level errors |
| audit\_MissingValues | Applicants\_Deduplicated | Missing and empty values |
| audit\_Duplicates | Applicants\_Clean | Potential duplicate applications |
| audit\_Dates | Applicants\_Clean | Invalid recruitment chronology |
| audit\_Numbers | Applicants\_Clean | Numerical anomalies |
| audit\_SourceComparison | Raw and cleaned datasets | Structural reconciliation |

The final dataset was independently assessed where the existing audit queries reference an earlier processing stage.

### 2.4 Assessment Limitations

The reassessment evaluates the saved workbook contents and embedded transformation definitions.

Power Query was not refreshed or re-executed in Microsoft Excel during this review.

Current Power BI calculation results and semantic model data types were not independently evaluated from the Excel workbook.

Source information that cannot be verified from the available records remains subject to further investigation.

---

## 3. Data Quality Summary

### 3.1 Verified Dataset Indicators

| Quality Indicator | Result |
| --- | --- |
| Original Application Records | 10,616 |
| Cleaned Application Records | 10,616 |
| Final Application Records | 10,445 |
| Records Removed During Deduplication | 171 |
| Duplicate Removal Rate | 1.61% |
| Record Retention Rate | 98.39% |
| Original Columns | 48 |
| Final Columns | 40 |
| Exact-Key Duplicate Groups Before Deduplication | 143 |
| Duplicate Groups with Conflicting Statuses | 8 |
| Remaining Exact-Key Duplicate Groups | 0 |
| Remaining Duplicate Groups Under Audit Matching Rules | 0 |
| Chronology-Flagged Records Before Deduplication | 258 |
| Chronology-Flagged Records in Final Dataset | 257 |
| Numerical Audit Findings | 1 |
| Saved Error-Audit Records | 0 |
| Saved Transformation-Error Records | 0 |
| Excel Cell Errors in Final Dataset | 0 |

### 3.2 Quality Dimension Assessment

| Dimension | Assessment | Primary Concern |
| --- | --- | --- |
| Completeness | Conditional | Missing recruitment and optional field information |
| Uniqueness | Conditional | No remaining exact-key duplicates; retained-record accuracy requires verification |
| Validity | Requires Improvement | Chronology anomalies and inconsistent data types |
| Consistency | Requires Improvement | Month labels, status labels, and geographic assignments |
| Accuracy | Pending Verification | Source-level value reconciliation remains incomplete |
| Integrity | Conditional | Processing counts reconcile; duplicate retention requires review |

No overall numerical quality score is assigned because formal quality weights and scoring criteria have not been established.

---

## 4. Record Count and Integrity Validation

### 4.1 Processing Stage Reconciliation

| Processing Stage | Records | Columns | Record Change |
| --- | --- | --- | --- |
| stg\_Applicants\_Raw | 10,616 | 48 | Baseline |
| Applicants\_Clean | 10,616 | 40 | 0 |
| Applicants\_Deduplicated | 10,445 | 40 | −171 |
| Applicants\_Final | 10,445 | 40 | 0 |

### 4.2 Validation Findings

The saved record counts reconcile across all four preparation stages.

The Applicants\_Deduplicated and Applicants\_Final worksheets contain identical saved record values and column structures.

The final dataset contains 10,445 distinct source serial-number values across 10,445 records.

No additional records were removed between the deduplicated and final dataset stages.

### 4.3 Validation Result

| Validation Requirement | Result |
| --- | --- |
| Original and cleaned counts reconcile | Passed |
| Duplicate removal counts reconcile | Passed |
| Deduplicated and final counts reconcile | Passed |
| Deduplicated and final saved values match | Passed |
| Final source serial numbers are unique | Passed |
| Retained-record accuracy | Pending review |

**Assessment:** Structural integrity checks passed for the uploaded workbook. Retained-record suitability remains subject to verification.

---

## 5. Duplicate Record Validation

### 5.1 Validation Results

| Indicator | Verified Result |
| --- | --- |
| Duplicate Groups Under Exact Matching | 143 |
| Actual Excess Records Removed | 171 |
| Duplicate Groups Under Audit Matching Rules | 141 |
| Potential Excess Records Identified by Audit | 169 |
| Duplicate Groups with Incomplete Matching Information | 2 |
| Duplicate Groups with Conflicting Recruitment Statuses | 8 |
| Remaining Exact-Key Duplicate Groups | 0 |
| Remaining Duplicate Groups Under Audit Matching Rules | 0 |

### 5.2 Duplicate Audit Reconciliation

| Indicator | Actual Deduplication | Duplicate Audit | Difference |
| --- | --- | --- | --- |
| Duplicate Groups | 143 | 141 | 2 |
| Excess Records | 171 | 169 | 2 |

The duplicate audit and implemented deduplication operation use different matching conditions.

The audit normalizes applicant names and contact-number values and excludes records with missing required matching information.

The actual deduplication operation uses the five stored matching field values directly.

Independent reassessment reproduced both sets of duplicate counts.

The two excluded groups contain incomplete matching information, accounting for the observed difference in this workbook.

The detailed matching rules are maintained in the Data Cleaning & Transformation Log.

### 5.3 Retained-Record Risk

Eight duplicate groups contain conflicting recruitment statuses.

Although no duplicate groups remain under the implemented matching rules, the accuracy of the retained records cannot be established solely from duplicate-removal counts.

An incorrectly retained record may affect hiring outcomes, recruitment status counts, and operational performance comparisons.

### 5.4 Required Validation

- Review the eight conflicting duplicate groups.
- Verify the suitability of retained application records.
- Confirm legitimate repeat applications were preserved.
- Reconcile or document the differing audit and deduplication eligibility rules.
- Revalidate affected recruitment counts following any corrections.

**Severity:** High for retained-record accuracy.

**Status:** Duplicate removal verified; record-retention suitability pending.

---

## 6. Completeness Assessment

**Assessment Dataset:** Applicants\_Final

**Assessment Population:** 10,445 application records

Missing values include null values and empty or whitespace-only text values.

Independent examination of the final dataset reproduced the missing-value counts recorded in audit\_MissingValues.

### 6.1 Missing-Value Results

| Column | Missing Count | Missing Percentage |
| --- | --- | --- |
| Age | 10,413 | 99.69% |
| Gender | 10,411 | 99.67% |
| EducationalAttainment | 10,411 | 99.67% |
| TrainingBatchNumber | 10,411 | 99.67% |
| ReferralSource | 10,279 | 98.41% |
| HiringTurnaroundCompliance | 10,130 | 96.98% |
| MRFDate | 10,104 | 96.74% |
| HireMonth | 9,991 | 95.65% |
| HireDate | 9,989 | 95.63% |
| WithdrawalOrDeclinedOfferReason | 9,956 | 95.32% |
| FinalInterviewDate | 9,113 | 87.25% |
| FinalInterviewFeedback | 8,195 | 78.46% |
| FinalInterviewEndorsementDate | 8,164 | 78.16% |
| SecondInterviewFeedback | 7,441 | 71.24% |
| SecondInterviewDate | 7,427 | 71.11% |
| SecondInterviewEndorsementDate | 7,389 | 70.74% |
| HiringTurnaroundTime | 6,074 | 58.15% |
| InitialInterviewFeedback | 366 | 3.50% |
| InitialInterviewDate | 333 | 3.19% |
| ContactNumber | 106 | 1.01% |
| MovementMonth | 85 | 0.81% |
| YearCovered | 39 | 0.37% |
| RecruiterEndorsementDate | 22 | 0.21% |
| FirstName | 4 | 0.04% |
| Branch | 2 | 0.02% |
| PositionCode | 1 | 0.01% |

### 6.2 Fields Without Missing Values

The following 14 fields contain no missing values in the saved final dataset.

| Field | Missing Count |
| --- | --- |
| Source Serial Number (S/N) | 0 |
| ApplicantFullName | 0 |
| ApplicationDate | 0 |
| ApplicationMonth | 0 |
| SourcingInCharge | 0 |
| RecruitmentInCharge | 0 |
| LastName | 0 |
| Position | 0 |
| Area | 0 |
| ReportingGroup | 0 |
| HiringCompany | 0 |
| Department | 0 |
| RecruitmentSource | 0 |
| RecruitmentStatus | 0 |

Completeness does not independently establish the accuracy of recorded values.

### 6.3 Completeness Interpretation

Missing values are evaluated according to their relevance to the recruitment process.

| Field Category | Quality Assessment | Required Treatment |
| --- | --- | --- |
| Later-stage interview dates | Potentially expected missingness | Preserve missing values where the applicant did not reach the stage |
| Hiring dates for non-hired records | Potentially expected missingness | Preserve missing values |
| Hiring dates for hired records | Critical for hire-date reporting | Investigate affected records |
| ContactNumber | Important for application matching | Review missing information |
| Branch | Important for geographic reporting | Review affected records |
| PositionCode | Important for duplicate identification | Verify affected records |
| Demographic attributes | Extremely high missingness | Restrict unsupported demographic analysis |
| Training attributes | Extremely high missingness | Restrict unsupported training analysis |
| Referral information | Extremely high missingness | Restrict unsupported referral analysis |
| Hiring turnaround fields | Limited completeness | Restrict unsupported duration and compliance analysis |

High missingness in recruitment-stage fields does not necessarily indicate a data error.

### 6.4 Hiring Date and Recruitment Status Consistency

| Validation Indicator | Result |
| --- | --- |
| Records Classified as HIRED | 479 |
| HIRED Records Without HireDate | 32 |
| HIRED Records with HireDate | 447 |
| Missing HireDate Among HIRED Records | 6.68% |
| Non-HIRED Records with a Recorded HireDate | 9 |

The 32 hired records without hiring dates cannot be reliably assigned to hiring-date reporting periods.

The nine records with a recorded hiring date but a non-HIRED recruitment status require investigation to establish whether the recorded status or hiring date is appropriate.

Neither condition should be corrected automatically without supporting evidence.

**Status:** Missing-value assessment verified; business-rule exceptions require review.

---

## 7. Date Validity and Chronological Consistency

### 7.1 Assessment Population Correction

The saved audit\_Dates query evaluates Applicants\_Clean, which contains 10,616 records.

To assess the quality of the final analytical dataset accurately, the same six chronological checks were independently applied to Applicants\_Final, which contains 10,445 records.

### 7.2 Chronological Validation Results

| Date Quality Issue | Before Deduplication | Final Dataset |
| --- | --- | --- |
| Initial Interview Before Application | 206 | 205 |
| Second Interview Before Application | 33 | 33 |
| Second Interview Before Initial Interview | 20 | 20 |
| Final Interview Before Application | 39 | 39 |
| Final Interview Before Second Interview | 25 | 25 |
| Hired Before Application | 14 | 14 |
| Unique Flagged Records | 258 | 257 |

A single record may violate multiple chronology rules. Individual rule counts must not be added together to calculate unique affected records.

### 7.3 Final Dataset Chronology Assessment

| Indicator | Result |
| --- | --- |
| Total Final Records | 10,445 |
| Records with at Least One Chronology Issue | 257 |
| Percentage of Final Records Flagged | 2.46% |
| Records Without the Six Tested Chronology Violations | 10,188 |

The absence of a flagged chronology violation does not establish that all recruitment dates are accurate or complete.

### 7.4 Application Date Range

| Indicator | Result |
| --- | --- |
| Earliest Application Date | April 20, 2025 |
| Latest Application Date | January 27, 2028 |
| Assessment Cutoff | November 26, 2026 |
| Application Dates After Cutoff | 80 |
| Future-Dated Application Percentage | 0.77% |
| Missing Application Dates | 0 |

The presence of application dates extending into 2028 requires source verification.

Future-dated applications should not be included in reporting intended to describe completed historical recruitment activity without an appropriate explanation or eligibility rule.

### 7.5 Application Month Consistency

| Validation Indicator | Result |
| --- | --- |
| Records with ApplicationMonth Inconsistent with ApplicationDate | 57 |
| Percentage of Final Records Affected | 0.55% |

The month consistency assessment compares the recorded ApplicationMonth label with the calendar month represented by ApplicationDate.

Application-based time reporting should rely on verified application dates rather than inconsistent source month labels.

### 7.6 Analytical Impact

Identified date anomalies may affect:

- Monthly application trends.
- Historical recruitment reporting.
- Recorded recruitment-stage progression.
- Hiring-date analysis.
- Interview-duration calculations.
- Time-to-hire calculations.

Invalid chronology does not automatically invalidate otherwise reliable application identity or recruitment status information.

### 7.7 Required Quality Controls

- Verify questionable dates against reliable source information.
- Review future-dated application records.
- Investigate inconsistent application month labels.
- Preserve unresolved dates without fabricating values.
- Exclude unreliable date intervals from affected duration calculations.
- Document reporting cutoff and date eligibility rules.

**Severity:** High for date-dependent reporting.

**Status:** Date anomalies verified; remediation or analytical exclusion controls pending.

---

## 8. Numerical Validity Assessment

### 8.1 Numerical Audit Results

The saved audit\_Numbers query contains one flagged record.

| Validation Check | Result |
| --- | --- |
| Numerical Audit Findings | 1 |
| Invalid HiringTurnaroundTime Data-Type Findings | 1 |
| Negative Numerical Turnaround-Time Values in Final Dataset | 0 |
| Recorded Age Values Outside the 18–70 Review Range | 0 |

### 8.2 Hiring Turnaround-Time Assessment

| Indicator | Result |
| --- | --- |
| Total Final Records | 10,445 |
| Numeric HiringTurnaroundTime Values | 4,371 |
| Null or Empty HiringTurnaroundTime Values | 6,074 |
| Whitespace-Only Text Values Within Missing Count | 1 |

The numerical audit finding corresponds to a whitespace-only text value stored in HiringTurnaroundTime.

The affected record remains in the final dataset.

This finding represents a data-type and missing-value consistency issue rather than a confirmed numerical calculation error.

The turnaround-time field has limited completeness, and its calculation basis and measurement unit require verification before duration-based analysis.

### 8.3 Age Assessment

| Indicator | Result |
| --- | --- |
| Recorded Numeric Age Values | 32 |
| Missing Age Values | 10,413 |
| Recorded Ages Outside the Review Range | 0 |

The provisional age range of 18–70 years is an investigation threshold, not an established recruitment eligibility requirement.

The high missingness of Age prevents representative population-wide age analysis.

**Severity:** Medium for numerical consistency.

**Status:** Numerical findings verified; type normalization and duration-field suitability require review.

---

## 9. Data Type Validation

### 9.1 Power Query Declared Type Findings

The saved audit\_DataTypes output was compared with the embedded transformation definitions.

The following fields retain types that differ from their intended analytical configuration.

| Field | Observed Power Query Type | Intended Type |
| --- | --- | --- |
| ApplicationDate | Any | Date |
| MRFDate | Any | Date |
| ContactNumber | Any | Text |
| HiringTurnaroundTime | Any | Whole Number |
| Age | Any | Whole Number |
| EducationalAttainment | Any | Text |
| Gender | Any | Text |
| TrainingBatchNumber | Any | Text |
| RecruiterEndorsementDate | DateTime | Date |
| InitialInterviewDate | DateTime | Date |
| SecondInterviewEndorsementDate | DateTime | Date |
| SecondInterviewDate | DateTime | Date |
| FinalInterviewEndorsementDate | DateTime | Date |
| FinalInterviewDate | DateTime | Date |
| HireDate | DateTime | Date |

### 9.2 Transformation Verification Finding

Direct inspection of the embedded Power Query M code confirms that the intended final data-type conversion step remains bypassed.

Consequently, the configured analytical data types are not fully applied by the returned Applicants\_Clean query output.

The technical correction is documented separately in the Data Cleaning & Transformation Log.

### 9.3 ContactNumber Storage Consistency

Independent examination of the saved final worksheet identified the following storage types.

| Stored Value Type | Records | Percentage |
| --- | --- | --- |
| Numeric | 8,302 | 79.48% |
| Text | 2,037 | 19.50% |
| Missing | 106 | 1.01% |
| Total | 10,445 | 100.00% |

Percentages may not sum exactly to 100% due to rounding.

Contact numbers are identifiers rather than numerical measurements.

Mixed storage types may affect duplicate matching, formatting consistency, and preservation of leading zeros.

The previously reported resolution of the ContactNumber conversion error in Power BI does not establish that the Excel source has a consistently applied text data type.

### 9.4 Acceptance Requirements

- Confirm that the intended Power Query type conversions are active.
- Verify that ContactNumber is consistently treated as text.
- Verify the intended date and numerical field types.
- Refresh the data-type audit.
- Reconcile actual analytical field types against the Data Dictionary.

**Severity:** High for analytical schema reliability.

**Status:** Data-type inconsistency confirmed; correction and refreshed validation pending.

---

## 10. Error Validation

### 10.1 Error Assessment Results

| Validation Source | Flagged Records or Errors |
| --- | --- |
| Saved audit\_Errors Output | 0 |
| Saved audit\_TransformationErrors Output | 0 |
| Excel Cell Errors in Applicants\_Final | 0 |

Independent inspection confirms that the saved final dataset contains no Excel cell error values.

### 10.2 Transformation Coverage Limitation

Inspection of the embedded Power Query code confirms that the intended source error-replacement step remains bypassed.

The intended final data-type conversion step also remains bypassed.

The zero-error audit results therefore apply to the currently evaluated saved output rather than all intended transformation operations.

### 10.3 Acceptance Requirements

- Verify that intended error-handling and data-type steps contribute to the returned query output.
- Refresh the preparation queries.
- Re-run the error and transformation-error audits.
- Document any newly identified errors and their analytical impact.

**Status:** Saved output error checks passed; complete transformation validation pending.

---

## 11. Categorical Consistency Assessment

### 11.1 Recruitment Status Completeness

| Indicator | Result |
| --- | --- |
| Records with a RecruitmentStatus Value | 10,445 |
| Missing RecruitmentStatus Values | 0 |
| Distinct Recorded Recruitment Status Labels | 18 |

RecruitmentStatus is complete in the final dataset.

However, completeness does not independently establish that all labels follow consistent business definitions.

### 11.2 Recruitment Status Label Inconsistency

The following two recorded values were identified.

| Recorded Status | Record Count |
| --- | --- |
| FAILED - FINAL INTERVIEW | 1,416 |
| FAILED-FINAL INTERVIEW | 2 |

The labels appear to describe the same recruitment outcome but use different spacing.

If their business meanings are confirmed to be equivalent, they should be consistently classified to avoid splitting one outcome into separate reporting categories.

### 11.3 Recruitment Source Consistency

| Recruitment Source | Record Count |
| --- | --- |
| FACEBOOK | 10,445 |

All final records contain the same recruitment source.

No missing recruitment-source values were identified.

The lack of source-category variation prevents meaningful comparative recruitment-channel analysis.

### 11.4 Branch and Area Consistency

| Validation Indicator | Result |
| --- | --- |
| Distinct Nonblank Branch Labels | 185 |
| Branch Labels Associated with Multiple Areas | 27 |
| Records with Missing Branch | 2 |
| Records with Missing Area | 0 |

Twenty-seven branch labels are associated with more than one Area value.

These associations require business-rule verification.

Multiple area assignments may represent source inconsistencies, organizational changes, shared branch names, or legitimate reporting arrangements.

They should not be automatically treated as errors without confirming the intended geographic mapping.

### 11.5 Recruiter and Position Completeness

| Field | Missing Values |
| --- | --- |
| RecruitmentInCharge | 0 |
| Position | 0 |
| PositionCode | 1 |

Recruiter and position names are complete, but category accuracy and assignment consistency require source-level verification.

**Status:** Categorical completeness verified; identified inconsistencies require business-rule review.

---

## 12. Source Accuracy and Reconciliation

### 12.1 Structural Reconciliation

| Validation Check | Original Dataset | Cleaned Dataset | Result |
| --- | --- | --- | --- |
| Record Count | 10,616 | 10,616 | Passed |
| Column Count | 48 | 40 | Consistent with documented removals |

The structural difference is consistent with the eight documented column removals.

### 12.2 Final Dataset Reconciliation

The saved values in Applicants\_Deduplicated and Applicants\_Final were compared directly.

The two datasets contain identical saved records and column structures.

**Result:** Passed.

### 12.3 Source Accuracy Limitation

The embedded audit\_SourceComparison query evaluates row and column counts.

It does not perform complete record-level or field-level reconciliation between original and cleaned recruitment information.

Matching record counts therefore do not establish that every transformed value accurately represents the original recruitment information.

### 12.4 Required Verification

Value-level checks should prioritize:

- Application identification.
- Recruitment outcome classification.
- Recruitment dates.
- Recruiter assignments.
- Geographic assignments.
- Position identification.
- Hiring outcomes.

Source comparisons must use reliable identifiers or verified matching logic.

Applicant-level personal information must remain protected during verification.

**Status:** Structural reconciliation and final-output equality checks passed; comprehensive source accuracy verification pending.

---

## 13. Analytical Suitability and Limitations

| Analysis | Suitability Assessment | Quality Limitation |
| --- | --- | --- |
| Application Volume | Conditional | Duplicate record-retention decisions require review |
| Hiring Outcome Counts | Conditional | Recruitment status and retained-record accuracy |
| Hiring Conversion | Conditional | Dependent on reliable application and hired counts |
| Recruitment Status Distribution | Conditional | Inconsistent status labels |
| Monthly Application Trends | Conditional | Future dates and month-label inconsistencies |
| Recorded Interview Coverage | Conditional | Missing dates and chronological anomalies |
| Recruiter Performance | Conditional | Assignment accuracy and application volume |
| Branch Performance | Conditional | Missing branch values and category consistency |
| Area Performance | Conditional | Multiple area associations require verification |
| Position Performance | Conditional | Position classification and missing position codes |
| Hiring-Date Trends | Limited | Missing dates and status-date inconsistencies |
| Sequential Recruitment Conversion | Not Established | Recorded stage dates do not establish individual progression |
| Time-to-Hire Analysis | Not Validated | Chronological anomalies and duration-field limitations |
| Hiring Turnaround Compliance | Highly Restricted | Extremely high missingness |
| Recruitment Source Comparison | Unsupported | Only one recorded source |
| Demographic Analysis | Highly Restricted | Extremely high missingness |
| Training and Referral Analysis | Highly Restricted | Insufficient field completeness |

Analytical suitability must be evaluated according to the requirements of each analysis.

Outstanding quality issues should restrict only the analyses they materially affect rather than automatically invalidate the entire dataset.

---

## 14. Internal Analytical Reconciliation

Data quality validation remains an internal project activity independent of the dashboard presentation.

The following verified workbook results establish the reference values for reconciliation against the current Power BI dataset.

| Validation Indicator | Verified Excel Result | Power BI Reconciliation |
| --- | --- | --- |
| Total Application Records | 10,445 | Pending |
| HIRED Records | 479 | Pending |
| Missing Contact Numbers | 106 | Pending |
| Missing Application Dates | 0 | Pending |
| Hired Without HireDate | 32 | Pending |
| Missing Initial Interview Dates | 333 | Pending |
| Missing Second Interview Dates | 7,427 | Pending |
| Missing Final Interview Dates | 9,113 | Pending |
| Missing Hire Dates | 9,989 | Pending |
| Initial Interview Before Application | 205 | Pending |

Reconciliation must use equivalent dataset populations, validation definitions, and reporting conditions.

The Power BI results should initially be evaluated without report-page filters.

The initial interview chronology comparison must use 205 as the final dataset reference count rather than the 206 records flagged before deduplication.

Detailed analytical calculation definitions are maintained in the KPI Reference.

**Status:** Excel reference values verified; Power BI result reconciliation pending.

---

## 15. Data Quality Issue Register

| ID | Data Quality Finding | Severity | Status |
| --- | --- | --- | --- |
| DQ-001 | Retained duplicate-record suitability not verified | High | Pending |
| DQ-002 | Eight duplicate groups contain conflicting statuses | High | Unresolved |
| DQ-003 | Duplicate audit differs from actual removal results | Medium | Difference reproduced and explained |
| DQ-004 | 257 final records contain chronology anomalies | High for date metrics | Verified; controls pending |
| DQ-005 | 80 application dates occur after the assessment cutoff | High for time reporting | Verified; review pending |
| DQ-006 | 57 application month inconsistencies | Medium | Verified; unresolved |
| DQ-007 | 32 HIRED records lack HireDate | High for hire-date reporting | Verified; review pending |
| DQ-008 | One whitespace-only turnaround-time value has an invalid numerical type | Medium | Verified |
| DQ-009 | Intended final data-type conversion step remains bypassed | High | Confirmed |
| DQ-010 | Intended source error-handling step remains bypassed | Medium | Confirmed |
| DQ-011 | Extremely high missingness in optional fields | Medium | Limitation documented |
| DQ-012 | Only one recruitment-source category exists | Analytical Limitation | Confirmed |
| DQ-013 | Source comparison is limited to structural counts | Medium | Confirmed |
| DQ-014 | ContactNumber contains mixed numeric and text values | High for matching reliability | Confirmed |
| DQ-015 | Excel and Power BI validation results not reconciled | High | Pending |
| DQ-016 | Nine non-HIRED records contain a HireDate | Medium | Business-rule review pending |
| DQ-017 | Two potentially equivalent final-interview failure labels | Medium | Review pending |
| DQ-018 | Twenty-seven branch labels are associated with multiple areas | Medium | Business-rule review pending |

### Severity Definitions

| Severity | Definition |
| --- | --- |
| High | May materially affect required analytical results |
| Medium | May affect selected analyses, reporting consistency, or reproducibility |
| Low | Limited impact on required analytical outputs |
| Analytical Limitation | Restricts the conclusions supported by the available data |

A verified issue is an issue confirmed by assessment evidence. Verification does not imply that the issue has been resolved.

---

## 16. Data Quality Acceptance Criteria

| ID | Acceptance Requirement | Current Status |
| --- | --- | --- |
| AC-01 | Original and final record counts reconcile | Passed |
| AC-02 | No remaining duplicates under implemented matching rules | Passed |
| AC-03 | Deduplicated and final saved values reconcile | Passed |
| AC-04 | Duplicate record-retention decisions are verified | Pending |
| AC-05 | Duplicate audit eligibility differences are documented | Passed — operational alignment pending |
| AC-06 | Missing-value audit results reconcile with the final dataset | Passed |
| AC-07 | Critical missing recruitment information is reviewed | Pending |
| AC-08 | Date anomalies are resolved or appropriately controlled | Pending |
| AC-09 | Future-dated application records are reviewed | Pending |
| AC-10 | Application month inconsistencies are reviewed | Pending |
| AC-11 | Numerical anomalies are reviewed and appropriately treated | Pending |
| AC-12 | Intended analytical data types are correctly applied | Not Yet Satisfied |
| AC-13 | Saved final dataset contains no Excel cell errors | Passed |
| AC-14 | Error audits are refreshed after technical corrections | Pending |
| AC-15 | Critical source-to-transformed values are verified | Pending |
| AC-16 | Recruitment status and hiring-date exceptions are reviewed | Pending |
| AC-17 | Branch and area assignments are verified | Pending |
| AC-18 | Excel and Power BI validation results reconcile | Pending |
| AC-19 | Remaining analytical limitations are documented and accepted | Partially Completed |

Final analytical acceptance does not require every optional field to be complete or every historical anomaly to be corrected.

Acceptance requires sufficient evidence that unresolved issues are appropriately controlled and do not invalidate the intended analyses.

---

## 17. Overall Data Quality Conclusion

Direct reassessment of the uploaded Excel workbook confirms that the final analytical dataset contains 10,445 application records and 40 columns.

The following validation checks passed:

- Processing-stage record count reconciliation.
- Duplicate removal count reconciliation.
- Final dataset exact-key uniqueness.
- Final dataset uniqueness under the duplicate audit matching rules.
- Final dataset source serial-number uniqueness.
- Saved missing-value count reconciliation.
- Deduplicated-to-final dataset equality.
- Saved Excel cell error checks.

The most significant outstanding quality concerns involve duplicate record-retention suitability, invalid recruitment chronology, future-dated applications, mixed contact-number storage types, incomplete activation of intended Power Query transformations, and categorical consistency.

The final dataset contains 257 records affected by the six evaluated chronological rules, representing 2.46% of final application records.

The reassessment establishes a more accurate quality baseline by distinguishing findings recorded before deduplication from findings affecting the final analytical dataset.

The dataset remains suitable for exploratory recruitment analysis under documented limitations.

Final reporting acceptance requires the verification or appropriate control of outstanding issues, refreshed validation evidence following technical corrections, and reconciliation against the current Power BI dataset.

**FINAL DATA QUALITY ASSESSMENT: CONDITIONAL — FINAL ACCEPTANCE PENDING**

This report represents an independent analytics portfolio case study and does not constitute formal organizational approval by FastCash.

---

## 18. Related Documentation

| Reference Document | Related Information |
| --- | --- |
| 02\_FCRAI\_Initial\_Data\_Assessment\_Report | Original dataset condition before cleaning |
| 03\_FCRAI\_Data\_Cleaning\_Transformation\_Log | Implemented transformation rules and technical remediation |
| 05\_FCRAI\_Data\_Dictionary | Field definitions and intended analytical data types |
| 06\_FCRAI\_KPI\_Reference | Analytical calculation definitions and applicable quality controls |

Detailed information maintained in the referenced documents is not reproduced in this report.

---

## 19. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | November 16, 2026 | Initial data quality assessment |
| 1.1 | November 16, 2026 | Incorporated detailed audit results and technical validation findings |
| 1.2 | November 26, 2026 | Refined documentation boundaries and established data quality as an internal supporting validation activity |
| 1.3 | November 26, 2026 | Reassessed the uploaded final Excel workbook, independently verified saved dataset values, corrected pre-deduplication and final chronology counts, confirmed unresolved transformation issues, and added categorical and contact-number consistency findings |

---

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Data Quality Report — Version 1.3**

**END OF DOCUMENT**
