# 02\_FCRAI\_Initial\_Data\_Assessment\_Report\_v1\.0

# INITIAL DATA ASSESSMENT REPORT

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Document Version:** 1.0  
**Assessment Date:** November 16, 2026  
**Assessment Type:** Retrospective Baseline Assessment  
**Project Phase:** Data Understanding and Assessment  
**Prepared By:** Benedict V. Policarpio  
**Document Status:** Completed Initial Assessment; Issues Requiring Validation Identified

---

## 1. Executive Summary

The Initial Data Assessment Report evaluates the structure, completeness, consistency, validity, and analytical suitability of the original recruitment dataset used in the FastCash Recruitment Analytics & Intelligence (FCRAI) project.

The purpose of this assessment is to identify potential data quality issues before their treatment in the data cleaning and transformation process.

The original recruitment dataset contains **10,616 records and 48 columns**, covering applicant information, application dates, screening outcomes, interview stages, hiring results, and organizational attributes.

The assessment identified several potential data quality concerns, including:

- Missing recruitment information.
- Repeated application records.
- Inconsistent text formatting.
- Missing or unexpected recruitment dates.
- Conflicting application month labels.
- Highly incomplete optional demographic fields.
- Limited recruitment-source variation.
- Irrelevant fields with little or no analytical value.

The original source workbook is retained to preserve data lineage and support subsequent validation.

**Overall Initial Assessment:** The dataset is suitable for a recruitment analytics project but requires cleaning, validation, deduplication, and documented KPI eligibility rules before reliable business intelligence reporting.

---

## 2. Dataset Overview

| Attribute | Description |
| --- | --- |
| Project | FastCash Recruitment Analytics & Intelligence |
| Primary Source | 2026\_FC\_APPLICANTS\_DATA\_BASE.xlsx |
| Original Worksheet | APPLICANT DATABASE (raw) |
| Power Query Staging Query | stg\_Applicants\_Raw |
| Original Records | 10,616 |
| Original Columns | 48 |
| Business Domain | Human Resources / Recruitment |
| Data Format | Microsoft Excel Workbook |
| Assessment Tool | Microsoft Excel |
| Intended Reporting Platform | Microsoft Power BI |

The dataset contains recruitment application records rather than a verified one-row-per-person master list.

A person may have applied more than once. Therefore, distinct individuals and application records must not automatically be treated as equivalent.

---

## 3. Assessment Objectives

| ID | Objective |
| --- | --- |
| DA-01 | Understand the structure and content of the recruitment dataset |
| DA-02 | Identify missing or incomplete information |
| DA-03 | Detect potential duplicate applications |
| DA-04 | Review inconsistent formatting and category labels |
| DA-05 | Assess date and numerical validity |
| DA-06 | Identify irrelevant or sensitive analytical fields |
| DA-07 | Evaluate the feasibility of proposed recruitment KPIs |
| DA-08 | Establish cleaning and transformation requirements |

---

## 4. Initial Data Profiling Results

### 4.1 Dataset Structure

| Metric | Initial Result |
| --- | --- |
| Total Source Records | 10,616 |
| Total Source Columns | 48 |
| Data Source | Excel table |
| Primary Analytical Grain | Recruitment application record |
| Verified Unique Application Identifier | Not established |
| Duplicate Review Required | Yes |
| Data Cleaning Required | Yes |

The source contains a serial-number column, but its uniqueness and stability as an application identifier have not been established.

### 4.2 Raw Data Completeness

The following results were calculated from the original source worksheet.

| Field | Missing Records | Missing % |
| --- | --- | --- |
| Applicant Full Name | 0 | 0.00% |
| Date Applied | 0 | 0.00% |
| Recruitment Status | 0 | 0.00% |
| Contact Number | 108 | 1.02% |
| Branch | 2 | 0.02% |
| Position Code | 1 | 0.01% |
| MRF Date | 10,269 | 96.73% |
| Initial Interview Date | 348 | 3.28% |
| Second Interview Date | 7,573 | 71.34% |
| Final Interview Date | 9,272 | 87.34% |
| Hiring Date | 10,153 | 95.64% |
| Age | 10,584 | 99.70% |
| IQ Test Remarks | 10,616 | 100.00% |
| FB Account | 10,614 | 99.98% |

**Interpretation**

High missingness in second interviews, final interviews, and hiring dates may be expected because many applicants do not progress through every recruitment stage.

However, missing contact information, branch identifiers, and position codes can affect deduplication and segment-based reporting.

Optional fields with nearly 100% missingness offer little analytical value.

Missing values must be evaluated according to their business meaning rather than automatically removed.

---

## 5. Initial Data Quality Findings

### 5.1 Duplicate Applications

Repeated combinations of applicant-related fields were identified as a potential data quality concern.

An application may be a genuine duplicate when multiple records share the same applicant identity, contact information, application date, position, and branch.

However, repeated names and positions alone do not establish duplication.

**Required Action:** Establish a consistent duplicate-identification rule and review repeated records before removal.

### 5.2 Inconsistent Text Formatting

Source fields contain inconsistent capitalization and whitespace, including trailing spaces in some month values and source column headers.

Examples include original month labels with trailing whitespace such as `MARCH`and `APRIL`.

These inconsistencies may create separate categories during aggregation.

**Required Action:** Trim whitespace, clean nonprintable characters, standardize relevant categorical fields, and verify the final categories.

### 5.3 Date Quality Issues

Application dates, interview dates, and hiring dates require validation.

Two additional baseline findings were identified:

| Finding | Count | Interpretation |
| --- | --- | --- |
| Application dates after November 16, 2026 | 80 | Future-dated records require verification |
| Application month inconsistent with ApplicationDate | 57 | Month label does not match the recorded date |

Future-dated application records may indicate data-entry errors, planned records, or reporting-date problems. They should not automatically be corrected without verification.

**Required Action:** Verify date fields, review reporting-period boundaries, and reconcile month labels with the underlying application dates.

### 5.4 Recruitment Source Limitations

All **10,616 original records** have `FACEBOOK` as their recorded recruitment source.

This limits the feasibility of comparing recruitment performance across multiple sourcing channels.

**Required Action:** Document recruitment-source effectiveness as unsupported unless additional verified source categories become available.

### 5.5 Irrelevant or Highly Incomplete Fields

The initial assessment identified fields with minimal relevance or limited usable information, including:

- IQ Test Score.
- IQ Test Remarks.
- Facebook Account.
- Home Address.
- Certain personal-name components.
- Highly incomplete demographic attributes.

**Required Action:** Remove unnecessary fields from the analytical dataset where appropriate, while preserving the protected original source.

### 5.6 Recruitment Status Validity

The dataset includes different recruitment-stage and outcome categories.

These require a standardized classification framework to distinguish hired, failed, withdrawn, declined, pending, and other statuses.

**Required Action:** Validate status definitions before calculating hiring rates, failure rates, and screening conversion metrics.

---

## 6. Data Quality Issue Register

| Issue ID | Initial Finding | Priority | Recommended Action |
| --- | --- | --- | --- |
| IA-001 | Potential duplicate applications | High | Review matching application records |
| IA-002 | Missing contact information | Medium | Verify available source information |
| IA-003 | Missing branch or position identifiers | Medium | Investigate before segment analysis |
| IA-004 | Inconsistent capitalization and whitespace | Medium | Standardize categorical text |
| IA-005 | Unexpected or future application dates | High | Verify dates and reporting periods |
| IA-006 | Inconsistent application month labels | Medium | Reconcile with ApplicationDate |
| IA-007 | Incomplete interview and hiring dates | Conditional | Distinguish expected from critical missingness |
| IA-008 | Irrelevant or highly incomplete fields | Low | Exclude from analytical scope as appropriate |
| IA-009 | Single recorded recruitment source | Analytical Limitation | Do not claim cross-source effectiveness |
| IA-010 | Unverified recruitment status classification | High | Establish KPI status mapping |

---

## 7. Initial Analytical Feasibility Assessment

| Proposed Analysis | Initial Feasibility | Conditions |
| --- | --- | --- |
| Total Applications | Feasible after deduplication | Verify application counting rules |
| Total Hires | Feasible after status validation | Confirm hired classification |
| Hiring Rate | Conditional | Validate numerator and denominator |
| Recruitment Trends | Conditional | Verify application date quality |
| Branch Performance | Feasible with limitations | Resolve missing and inconsistent branch fields |
| Position Performance | Feasible with limitations | Verify position codes and definitions |
| Screening Outcomes | Conditional | Validate recruitment statuses |
| Interview Stage Durations | Conditional | Verify chronology |
| Time to Hire | Conditional | Verify hire dates, duration rules, and units |
| Recruitment Source Effectiveness | Not supported for comparison | Only one source is represented |
| Demographic Analysis | Not recommended | Very high missingness |

---

## 8. Recommended Data Preparation Plan

| Phase | Required Action | Intended Output |
| --- | --- | --- |
| Source Preservation | Maintain original Excel source | Protected raw dataset |
| Column Preparation | Standardize headers and remove irrelevant fields | Consistent analytical schema |
| Text Cleaning | Trim, clean, and standardize categories | Consistent categorical values |
| Date Preparation | Validate and correct verified date issues | Reliable date fields |
| Numerical Preparation | Assign correct numeric types and investigate anomalies | Valid numerical attributes |
| Deduplication | Identify and review matching application records | Deduplicated dataset |
| Quality Validation | Run automated audit queries | Data Quality Report |
| Final Preparation | Confirm analytical schema and eligibility rules | Applicants\_Final |

---

## 9. Initial Assessment Conclusion

The initial data assessment identified meaningful opportunities to improve the accuracy, completeness, consistency, and analytical usefulness of the source recruitment dataset.

The dataset contains sufficient information to support several recruitment analytics objectives, including application counts, hiring outcomes, and branch-level comparisons.

However, analytical reliability depends on verified duplicate handling, accurate status classification, appropriate date validation, and documented treatment of missing information.

**Initial Data Assessment Decision: PROCEED TO DATA CLEANING AND TRANSFORMATION**

This report reconstructs the pre-cleaning baseline from the preserved source data. It does not claim that all assessment findings were documented before the cleaning work began.

---

## 10. Review and Approval

| Field | Value |
| --- | --- |
| Prepared By | Benedict V. Policarpio |
| Document Version | 1.0 |
| Assessment Reference Date | November 16, 2026 |
| Assessment Status | Initial Baseline Completed |
| Next Project Phase | Data Cleaning and Transformation |
| Formal Organizational Approval | Not Claimed |

---

**END OF INITIAL DATA ASSESSMENT REPORT**
