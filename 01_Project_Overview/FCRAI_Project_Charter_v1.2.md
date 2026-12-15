# 01\_FCRAI\_Project\_Charter\_v1\.1

# PROJECT CHARTER

**FCRAI — FastCash Recruitment Analytics & Intelligence Dashboard**

**Document Version:** 1.2  
**Updated:** November 26, 2026  
**Original Charter:** November 14, 2026

---

## Document Information

| Field | Details |
| --- | --- |
| Project Name | FastCash Recruitment Analytics & Intelligence |
| Project Acronym | FCRAI |
| Project Type | End-to-End Data Analytics & Business Intelligence |
| Business Domain | Human Resources / Talent Acquisition |
| Project Lead | Benedict V. Policarpio |
| Classification | Independent Analytics Portfolio Case Study |
| Project Status | Dashboard Developed; Final Validation, Refinement, and Documentation in Progress |
| Primary Data Source | 2026\_FC\_APPLICANTS\_DATA\_BASE\_1.xlsx |
| Technology Stack | Microsoft Excel, Power Query, Power BI |
| Proposed Duration | 4 Weeks |
| Primary Deliverables | Validated Recruitment Dataset, Three-Page Interactive Power BI Dashboard, Business Insights Report, and Data Quality Documentation |

---

## 1. Executive Summary

The FastCash Recruitment Analytics & Intelligence (FCRAI) project is an independent end-to-end recruitment analytics portfolio case study designed to improve visibility into recruitment outcomes, hiring conversion, screening performance, and operational recruitment performance across recruiters, branches, areas, positions, and reporting periods.

The project utilizes Microsoft Excel and Power Query for data preparation, cleaning, transformation, and validation, followed by Power BI for analytical modeling, KPI calculations, interactive reporting, and business insights.

The data preparation workflow consists of staging, cleaning, deduplication, a designated final analytical dataset, and ten supporting audit queries.

The Applicants\_Final dataset has been loaded into Power BI, and the dashboard consists of three analytical pages:

1. Recruitment Overview
2. Recruitment Status & Pipeline
3. Recruiter & Branch Performance

The dashboard incorporates Year, Month, Branch, and Recruiter slicers to support interactive analysis.

Data quality review and final analytical validation remain pending. Known limitations include missing values, potentially invalid interview chronology, date parsing concerns, and duplicate record-retention decisions.

Unverified dates will not be fabricated or silently overwritten. Analytics dependent on affected date intervals will follow documented exclusion rules.

FCRAI is an independent portfolio case study and does not imply formal organizational sponsorship, authorization, or approval.

---

## 2. Business Problem Definition

### 2.1 Primary Business Problem

Recruitment records require consistent reporting definitions and reliable data preparation to evaluate screening outcomes, application-to-hire conversion, and recruitment performance across recruiters, branches, areas, positions, and reporting periods.

Without standardized data and accessible analytics, potential operational bottlenecks and recruitment reporting inconsistencies are difficult to evaluate.

**Business Problem Statement**

FastCash recruitment records do not yet constitute a fully validated, centralized reporting model. Inconsistent labels, duplicate records, missing information, and chronology anomalies can reduce confidence in hiring conversion and screening analytics.

FCRAI aims to establish a repeatable data preparation and business intelligence workflow that transforms recruitment records into meaningful, reliable, and actionable analytical insights without asserting that the findings represent formally approved organizational conclusions.

### 2.2 Supporting Business Problems

| ID | Problem | Intended Analytical Response |
| --- | --- | --- |
| BP-01 | Limited screening outcome visibility | Analyze unsuccessful recruitment outcomes |
| BP-02 | Unclear hiring conversion | Establish standardized hiring measures and eligibility rules |
| BP-03 | Uneven recruitment performance | Compare recruiters, branches, and areas |
| BP-04 | Limited position-level insights | Evaluate recruitment outcomes by position |
| BP-05 | Inconsistent recruitment reporting | Standardize transformations and KPI definitions |
| BP-06 | Limited recruitment trend visibility | Analyze monthly application and hiring trends |

---

## 3. Core Business Questions

| ID | Business Question |
| --- | --- |
| BQ-01 | How many eligible application records result in successful hires? |
| BQ-02 | What is the overall application-to-hire conversion rate? |
| BQ-03 | Which recruitment statuses account for the largest volume of unsuccessful applications? |
| BQ-04 | Which screening feedback categories are most common, where supported by the available data and retained visuals? |
| BQ-05 | Which branches have relatively low hiring conversion rates? |
| BQ-06 | How does recruitment performance vary across regional areas? |
| BQ-07 | Which positions have the highest and lowest hiring conversion rates? |
| BQ-08 | How do application volumes and hiring outcomes change over time? |
| BQ-09 | Which observed data quality issues affect KPI reliability? |
| BQ-10 | How does hiring conversion vary across recruiters when application volumes are considered? |

Recruitment status distribution is based on recorded application statuses and does not independently establish sequential recruitment-stage progression.

Recruitment funnel analysis, interview-stage duration, time-to-hire analysis, and recruitment-source effectiveness remain conditional on reliable source data and validated metric definitions.

Data quality questions will be addressed through supporting audit documentation rather than a dedicated dashboard page.

---

## 4. Project Objectives

### 4.1 Primary Objective

Develop a reliable, interactive recruitment analytics solution that evaluates screening outcomes, hiring conversion, recruitment trends, and operational performance through a traceable data preparation and validation process.

### 4.2 Specific Objectives

| ID | Objective | Expected Result |
| --- | --- | --- |
| OBJ-01 | Prepare and validate recruitment data | Audited analytical dataset and Data Quality Report |
| OBJ-02 | Standardize recruitment KPIs | Documented KPI Reference |
| OBJ-03 | Analyze screening outcomes | Identification of unsuccessful recruitment outcomes |
| OBJ-04 | Measure hiring conversion | Application-to-hire conversion analysis |
| OBJ-05 | Compare recruiters, branches, and areas | Operational and regional performance insights |
| OBJ-06 | Evaluate recruitment performance by position | Position-level hiring analysis |
| OBJ-07 | Monitor recruitment trends | Time-based recruitment reporting |
| OBJ-08 | Develop and refine a three-page Power BI dashboard | Interactive recruitment intelligence report |
| OBJ-09 | Provide evidence-based recommendations | Business Insights and Recommendations Report |

---

## 5. Project Scope

### 5.1 In Scope

| Area | Included Activities |
| --- | --- |
| Data Understanding | Inspect source structure, field definitions, available dates, and analytical suitability |
| Data Preparation | Rename fields, clean and standardize text, correct verified issues, assign data types, and remove unnecessary fields |
| Deduplication | Identify potential duplicate applications using a documented five-field application key |
| Data Validation | Assess missing values, errors, data types, date chronology, numerical anomalies, and record counts |
| Recruitment Analytics | Analyze applications, hires, failure outcomes, and hiring conversion |
| Segment Analysis | Compare recruitment performance by recruiter, branch, area, and position |
| Time Analysis | Evaluate recruitment activity using reliable date fields |
| Business Intelligence | Develop Power BI relationships, DAX measures, interactive dashboards, slicers, and analytical summaries |
| Business Insights | Identify meaningful recruitment patterns and develop evidence-based recommendations |
| Documentation | Maintain project documentation, transformation rules, quality assessments, and analytical definitions |

### 5.2 Dashboard Scope

The FCRAI Power BI dashboard consists of three interactive analytical pages.

| Page | Dashboard Title | Primary Purpose |
| --- | --- | --- |
| Page 1 | Recruitment Overview | Monitor overall recruitment activity, application volume, hiring outcomes, and recruitment trends |
| Page 2 | Recruitment Status & Pipeline | Identify unsuccessful recruitment outcomes, status distributions, and potential recruitment bottlenecks |
| Page 3 | Recruiter & Branch Performance | Evaluate hiring performance across recruiters, branches, areas, and positions |

#### Page 1 — Recruitment Overview

**Purpose**

Provide a high-level overview of recruitment activity and overall hiring performance.

**Analytical Coverage**

- Total Applications
- Total Hired
- Overall Hiring Rate
- Application trends over time
- Hiring outcomes over time
- Overall recruitment performance
- Analytics Summary and Key Insights

**Business Questions Addressed:** BQ-01, BQ-02, and BQ-08.

#### Page 2 — Recruitment Status & Pipeline

**Purpose**

Identify major unsuccessful recruitment outcomes and potential bottlenecks within the recruitment process.

**Analytical Coverage**

- Recruitment Status Distribution
- Failed application outcomes
- Failure Rate
- Initial screening outcomes
- Supported screening feedback analysis
- Potential recruitment bottlenecks
- Analytics Summary and Key Insights

Status-based analysis will not be interpreted as verified stage-to-stage conversion without reliable recruitment-stage history.

**Business Questions Addressed:** BQ-03 and BQ-04, where supported.

#### Page 3 — Recruiter & Branch Performance

**Purpose**

Evaluate recruitment performance across operational segments and identify areas requiring further investigation.

**Analytical Coverage**

- Hiring Rate by Recruiter
- Hiring Rate by Branch
- Hiring Rate by Area
- Hiring Rate by Position
- Application-volume considerations
- Minimum-volume indicators, where applicable
- Analytics Summary and Key Insights

Performance comparisons must consider the number of eligible applications to avoid misleading conclusions from small sample sizes.

**Business Questions Addressed:** BQ-05, BQ-06, BQ-07, and BQ-10.

#### Shared Dashboard Features

All applicable dashboard pages will incorporate:

- Year slicer
- Month slicer
- Branch slicer
- Recruiter slicer
- Interactive visual filtering
- Consistent visual design and color coding
- Standardized KPI definitions
- Dynamic analytical summaries
- Documented filtering behavior

The previously developed fourth dashboard page has been removed from the project scope.

Data validation and quality assessment remain required project activities, regardless of dashboard page count.

The final visual inventory, DAX measures, and slicer interactions remain subject to verification.

### 5.3 Conditional Scope

The following analyses may be included only when supported by reliable data and validated definitions.

| Analysis | Inclusion Requirement |
| --- | --- |
| Recruitment Funnel | Verified recruitment-stage progression |
| Time-to-Hire Analysis | Reliable application and hiring dates |
| Interview Duration Analysis | Valid interview dates and chronological consistency |
| Recruitment Source Effectiveness | Sufficient variation and completeness in recruitment source data |
| Withdrawal Reason Analysis | Sufficient and interpretable candidate withdrawal information |
| Staffing Target Analysis | Reliable and authorized recruitment target data |

These analyses are not mandatory requirements for the three-page dashboard release.

### 5.4 Out of Scope

| Activity | Exclusion Reason |
| --- | --- |
| Applicant Tracking System Development | Outside the business intelligence scope |
| Automated Applicant Selection | Outside the project objectives |
| Predictive Recruitment Modeling | Outside the current analytical scope |
| Payroll, Compensation, and Retention Analysis | Not supported by the available recruitment data |
| Recruitment Cost Analysis | Reliable expenditure data not established |
| Live External System Integrations | Not required for the current case study |
| Recruitment Policy Implementation | Requires formal organizational authorization |
| Additional Dashboard Pages | Outside the current three-page dashboard scope |

---

## 6. Key Stakeholders and Responsibilities

| Stakeholder | Intended Responsibility |
| --- | --- |
| HR Management | Review overall recruitment performance |
| Talent Acquisition Team | Interpret screening and hiring outcomes |
| Recruitment Operations | Provide recruitment process context |
| Area Management | Review regional recruitment performance |
| Branch Management | Evaluate branch-level recruitment outcomes |
| Recruiters and Recruitment Leads | Review recruiter-level performance with application-volume context |
| Data Custodian | Govern recruitment data access and confidentiality |
| Project Lead / Data Analyst | Prepare and validate data, develop dashboards, analyze findings, and maintain documentation |

These stakeholder roles represent intended business users of the analytical solution and do not constitute confirmed organizational participation or approval.

---

## 7. Key Performance Indicators

### 7.1 Core KPIs

| KPI | Working Operational Definition |
| --- | --- |
| Total Applications | Count of eligible deduplicated application records |
| Total Hired | Count of eligible application records classified as hired |
| Hiring Rate | Total Hired divided by Total Applications × 100 |
| Total Failed | Count of eligible application records mapped to verified failure statuses |
| Failure Rate | Total Failed divided by Total Applications × 100 |
| Initial Screening Failure Rate | Failed initial screening applications divided by eligible applications × 100 |
| Recruiter Hiring Rate | Recruiter hires divided by eligible applications attributed to that recruiter × 100 |
| Branch Hiring Rate | Branch hires divided by eligible branch applications × 100 |
| Area Hiring Rate | Area hires divided by eligible area applications × 100 |
| Position Hiring Rate | Position hires divided by eligible position applications × 100 |
| Monthly Applications | Eligible applications grouped by ApplicationDate month |
| Monthly Hires | Eligible hires grouped according to an explicitly documented reporting-date basis |

### 7.2 KPI Governance

The following principles apply to recruitment KPI calculations:

- Application counts represent eligible application records and do not necessarily represent distinct individuals.
- All recruitment KPIs must use consistent eligibility and status classification rules.
- Deduplication must follow the documented application-level key.
- Legitimate repeat applications must not be incorrectly removed.
- Duplicate groups containing inconsistent outcomes require documented record-retention decisions.
- Automatic Table.Distinct selection alone does not establish that the most appropriate record was retained.
- Pending, withdrawn, declined, failed, and hired statuses must remain distinguishable.
- Invalid interview chronology must not automatically exclude otherwise eligible application records from general application counts.
- Records with unreliable dates must be excluded from affected duration calculations.
- Hiring rates must be interpreted alongside eligible application counts.
- Rates with zero eligible applications should return blank.
- Low-volume hiring rates must not be interpreted as definitive performance rankings.
- KPI calculations must respond appropriately to applicable Year, Month, Branch, and Recruiter filters.
- Measures based on the active ApplicationDate relationship represent application cohorts unless another date basis is explicitly implemented.
- Measures associated exclusively with the removed dashboard page must be reviewed before removal.

Detailed DAX formulas, numerator and denominator definitions, exclusions, date basis, and reconciliation methods will be documented separately in the FCRAI KPI Reference.

---

## 8. Data Sources and Technical Architecture

### 8.1 Primary Data Source

| Attribute | Details |
| --- | --- |
| File Name | 2026\_FC\_APPLICANTS\_DATA\_BASE\_1.xlsx |
| Source Format | Microsoft Excel workbook |
| Data Domain | Recruitment Application Records |
| Source Preservation | Original recruitment workbook preserved |
| Analytical Dataset | Applicants\_Final |
| Current Readiness | Loaded into Power BI; final validation and record-retention review pending |

### 8.2 Technology Architecture

| Layer | Technology | Purpose |
| --- | --- | --- |
| Source Data | Microsoft Excel | Preserve original recruitment records |
| Data Preparation | Power Query in Excel | Clean, transform, standardize, and deduplicate records |
| Data Validation | Power Query / Excel | Generate data quality checks and audit evidence |
| Analytical Modeling | Power BI | Establish analytical tables and relationships |
| KPI Calculation | Power BI DAX | Calculate standardized recruitment metrics |
| Business Intelligence | Power BI | Deliver three interactive analytical dashboard pages |
| Documentation | Project Documentation | Record assumptions, definitions, transformations, and findings |

### 8.3 Implemented Power Query Structure

The documented Power Query architecture consists of 14 queries, including four preparation queries and ten supporting audit queries.

| Layer | Query | Purpose |
| --- | --- | --- |
| Staging | stg\_Applicants\_Raw | Reference original recruitment data |
| Cleaning | Applicants\_Clean | Store cleaned and standardized records |
| Deduplication | Applicants\_Deduplicated | Apply documented duplicate treatment |
| Final Output | Applicants\_Final | Provide the analytical dataset for Power BI |
| Audit | audit\_DeduplicationSummary | Validate duplicate-removal statistics |
| Audit | audit\_ColumnQuality | Evaluate column-level data quality |
| Audit | audit\_TransformationErrors | Identify transformation-related errors |
| Audit | audit\_DataTypes | Validate analytical data types |
| Audit | audit\_Errors | Identify remaining error values |
| Audit | audit\_MissingValues | Assess missing and null values |
| Audit | audit\_Duplicates | Identify potential duplicate application records |
| Audit | audit\_Dates | Identify invalid date sequences |
| Audit | audit\_Numbers | Identify numerical anomalies |
| Audit | audit\_SourceComparison | Compare original and transformed records |

**Current Data Pipeline**

1. Original Recruitment Dataset
2. Source Staging
3. Data Cleaning and Transformation
4. Data Type Validation
5. Deduplication
6. Applicants\_Final
7. Power BI Data Model
8. DAX Measures and KPIs
9. Three-Page Power BI Dashboard
10. Business Insights and Recommendations

The ten audit queries provide supporting validation evidence and are not intended to function as fact tables in the Power BI analytical model.

### 8.4 Power BI Data Model

The Applicants\_Final dataset serves as the primary analytical table within Power BI.

A DimDate table has been established to support consistent date-based reporting.

| Table | Role |
| --- | --- |
| Applicants\_Final | Primary recruitment application analytical table |
| DimDate | Date dimension for time-based filtering and reporting |

**Reported Relationship**

DimDate\[Date\] (1) → Applicants\_Final\[ApplicationDate\] (\*)

The relationship supports filtering recruitment records by application year and month.

Final relationship settings, date filtering behavior, DAX measures, and model dependencies must be verified and documented in the FCRAI Data Model Documentation.

### 8.5 Transformation and Quality Treatment

**Column Renaming and Removal**

Source headers were standardized using analysis-friendly column names. Unnecessary fields were removed from the intended analytical dataset, including IQ test score and IQ test remarks.

**Text Cleaning and Standardization**

Whitespace and nonprintable characters were cleaned. Selected categorical values were standardized, and known spelling inconsistencies were addressed.

**Date Cleaning**

Non-date placeholders, including BUFFER, were treated as missing values where documented. Malformed dates were corrected only when a trustworthy correction could be established.

**Date Sequence Validation**

Identified chronology warnings include:

- SECOND INTERVIEW BEFORE APPLICATION
- SECOND INTERVIEW BEFORE INITIAL

Unverified dates remain flagged rather than automatically corrected.

**Missing Values**

Missing hiring dates and later-interview dates may be expected for candidates who did not reach the corresponding recruitment stages.

Critical missing values require investigation before affected KPI calculations.

**Deduplication**

Potential duplicate applications are identified using the following five-field application key:

- ApplicantFullName
- ContactNumber
- ApplicationDate
- PositionCode
- Branch

Record-retention decisions must be reviewed when duplicate groups contain different recruitment outcomes or interview information.

**Source Validation**

Original and transformed records must be reconciled using reliable identifiers or verified row-order preservation.

Row-position comparisons alone are insufficient when records have been reordered.

---

## 9. Project Deliverables

| ID | Deliverable | Current Status |
| --- | --- | --- |
| D-01 | Project Charter | Updated to Version 1.2 |
| D-02 | Business Problem Statement | Defined within Project Charter |
| D-03 | Initial Data Assessment Report | Final status requires verification |
| D-04 | Data Dictionary | Requires final alignment with Applicants\_Final |
| D-05 | Data Cleaning and Transformation Log | Requires final review |
| D-06 | Clean Analytical Dataset | Developed and loaded into Power BI; validation pending |
| D-07 | Power BI Data Model | Developed; final model verification pending |
| D-08 | KPI Reference | Requires alignment with retained dashboard measures |
| D-09 | Interactive Recruitment Analytics Dashboard | Three pages developed; final refinement and validation pending |
| D-10 | Business Insights and Recommendations Report | Final status requires verification |
| D-11 | Final Project Documentation | Pending alignment with revised project scope |
| D-12 | Privacy-Safe Portfolio Presentation | Pending |
| D-13 | Data Quality Report | Final audit results and validation required |

These statuses reflect available project information as of November 26, 2026, and do not constitute formal validation sign-off.

---

## 10. Project Timeline and Milestones

| Phase | Target | Primary Activities | Acceptance Milestone |
| --- | --- | --- | --- |
| Business Understanding and Data Assessment | Week 1 | Define business problems, questions, and assess source data | Business requirements and limitations documented |
| Data Preparation and Validation | Week 2 | Clean, transform, deduplicate, validate, and reconcile records | Reviewed analytical dataset and quality documentation |
| Modeling and Dashboard Development | Week 3 | Develop Power BI model, DAX measures, and three dashboard pages | Reconciled KPIs and functional dashboard |
| Insights and Finalization | Week 4 | Interpret results, develop recommendations, and complete documentation | Evidence-supported insights and privacy-safe portfolio presentation |

### 10.1 Current Milestone Status

The project has progressed to dashboard refinement, analytical validation, and final documentation.

Reported completed development activities include:

- Data preparation query architecture
- Data cleaning and transformation workflow
- Deduplication workflow
- Supporting audit queries
- Applicants\_Final dataset creation
- Power BI data import
- DimDate table creation
- Date relationship implementation
- Recruitment KPI development
- Three-page Power BI dashboard development

### 10.2 Remaining Activities

- Final data quality validation
- Review of duplicate record-retention rules
- KPI reconciliation
- Dashboard visual refinement
- Slicer and filter interaction validation
- Analytics Summary and Key Insights verification
- KPI Reference update
- Data Model Documentation update
- Business Insights and Recommendations Report
- Final project documentation
- Privacy-safe portfolio presentation

The four-week timeline represents a planning target rather than a verified delivery schedule.

---

## 11. Risks, Assumptions, and Dependencies

### 11.1 Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Missing applicant information | Distinguish expected and critical missing values |
| Inconsistent recruitment statuses | Verify status classifications and standardize mappings |
| Duplicate records and arbitrary record retention | Review duplicate groups and establish appropriate retention rules |
| Invalid interview chronology | Flag affected records and exclude them from unreliable duration calculations |
| Date parsing and type-conversion errors | Verify source values and refresh validation audits |
| Incomplete recruitment-stage histories | Avoid unsupported funnel and stage-conversion calculations |
| Limited recruitment-source variation | Restrict source comparisons to meaningful categories |
| Small application volumes | Evaluate hiring rates alongside application counts |
| Misleading performance comparisons | Apply documented minimum-volume treatment where appropriate |
| Sensitive applicant information | Restrict access and remove identifiers from public reporting |
| Unverified KPI calculations | Reconcile measures against eligible application records |
| Dependencies from the removed dashboard page | Review unused measures, bookmarks, navigation, and report filters before removal |

### 11.2 Assumptions and Dependencies

| Item | Requirement |
| --- | --- |
| Source Availability | Recruitment workbook remains accessible for controlled refresh |
| Application Counting | Five-field deduplication key and retention rules are reviewed |
| Status Definitions | Hired, failed, withdrawn, declined, and pending statuses are appropriately classified |
| Data Quality | Critical issues are resolved or documented |
| Tool Availability | Microsoft Excel and Power BI remain available |
| Dashboard Functionality | Three retained pages and applicable slicers function correctly |
| Business Assumptions | Unverified assumptions are documented rather than presented as facts |

---

## 12. Data Privacy and Governance

Recruitment information must be handled consistently with applicable confidentiality and privacy obligations, including the Philippine Data Privacy Act of 2012 (Republic Act No. 10173).

This charter does not independently establish legal compliance.

| Governance Area | Requirement |
| --- | --- |
| Source Access | Restrict access to original applicant-level data |
| Data Minimization | Retain only fields necessary for analysis and validation |
| Personal Identifiers | Protect applicant names, contact numbers, and other identifying information |
| Data Preservation | Maintain original source records and an auditable transformation history |
| Reporting | Present aggregated recruitment metrics and avoid unnecessary personal information |
| Portfolio Publication | Use synthetic or demonstrably authorized non-sensitive data only |
| Documentation | Exclude confidential applicant records, personal identifiers, and credentials |

Public portfolio materials must not expose unauthorized recruitment records or confidential organizational information.

---

## 13. Project Success Criteria

| ID | Success Criterion | Acceptance Measure |
| --- | --- | --- |
| SC-01 | Business Alignment | Dashboard addresses business questions supported by available data |
| SC-02 | Data Quality | Critical issues reviewed and unresolved anomalies documented |
| SC-03 | KPI Reliability | Application counts, hires, and conversion rates reconcile to verified records |
| SC-04 | Dashboard Completion | All three dashboard pages function as intended |
| SC-05 | Interactivity and Reproducibility | Slicers, filters, transformation rules, and refresh procedures are validated and documented |
| SC-06 | Analytical Findings | At least three defensible, evidence-supported business insights |
| SC-07 | Recommendations | Proposed actions are supported by analytical findings |
| SC-08 | Documentation | Required project documentation is completed and aligned with the final dashboard scope |
| SC-09 | Data Protection | No unauthorized applicant information is published |

The project will be considered complete when the analytical solution, supporting validation, business findings, and project documentation satisfy the defined acceptance criteria.

---

## 14. Expected Business Value

| Benefit | Expected Value |
| --- | --- |
| Recruitment Visibility | Centralized monitoring of recruitment activities and outcomes |
| Screening Outcome Understanding | Improved visibility into unsuccessful recruitment outcomes |
| Hiring Conversion Analysis | Consistent measurement of application-to-hire performance |
| Recruiter Performance Analysis | Identification of recruiter-level performance patterns |
| Branch Performance Comparison | Evidence for investigating branch-level recruitment differences |
| Regional Performance Analysis | Improved understanding of hiring outcomes across areas |
| Position Performance Analysis | Comparison of recruitment outcomes across job positions |
| Reporting Consistency | Standardized KPI definitions and data preparation procedures |
| Reporting Efficiency | Repeatable data transformation and dashboard refresh workflow |
| Decision Support | Evidence-based recruitment insights and recommendations |

These benefits represent intended analytical value. Actual improvements in organizational hiring outcomes have not been demonstrated by this independent portfolio project.

---

## 15. Project Review and Sign-Off

### 15.1 Project Ownership

| Role | Status |
| --- | --- |
| Project Lead | Benedict V. Policarpio |
| Business Sponsor | Not Formally Assigned |
| Intended Stakeholders | HR Management and Recruitment Operations |
| Project Classification | Independent Analytics Portfolio Case Study |
| Formal Organizational Approval | Not Claimed |

### 15.2 Project Authorization Status

This charter establishes the project scope, analytical objectives, methodology, quality controls, deliverables, and acceptance criteria.

It does not constitute formal authorization, sponsorship, or approval by FastCash.

### 15.3 Final Project Goal

Develop an end-to-end recruitment analytics solution using Microsoft Excel, Power Query, and Power BI that transforms protected recruitment records into reliable analytical datasets, standardized KPIs, interactive three-page dashboard reporting, and evidence-supported business recommendations.

---

## Appendix A. Revision Summary

| Version | Date | Key Changes |
| --- | --- | --- |
| 1.0 | November 14, 2026 | Original planning-stage Project Charter |
| 1.1 | November 16, 2026 | Updated project status, documented Power Query architecture, clarified deduplication, data validation, chronology anomalies, privacy controls, and data quality deliverables |
| 1.2 | November 26, 2026 | Revised dashboard scope to three pages, incorporated recruiter-level analysis, documented shared slicers, updated Power BI development status, and aligned objectives, deliverables, milestones, and success criteria with the revised dashboard scope |

---

## Appendix B. Final Validation and Sign-Off Checklist

### Data Preparation and Validation

- Reconcile original, cleaned, deduplicated, and final application record counts.
- Record the actual number of duplicate records removed.
- Review duplicate groups containing inconsistent recruitment information.
- Verify duplicate record-retention rules.
- Refresh and review all ten audit queries.
- Document unresolved data quality issues.
- Document KPI-specific exclusions.
- Finalize the Data Cleaning and Transformation Log.
- Complete the Data Quality Report.
- Align the Data Dictionary with Applicants\_Final.

### Power BI Model and KPI Validation

- Verify Applicants\_Final table structure.
- Verify the DimDate relationship.
- Validate date-filtering behavior.
- Reconcile application counts and hiring outcomes.
- Verify hiring rate calculations.
- Review failure status classifications.
- Verify minimum-volume treatment.
- Review measures associated with the removed dashboard page.
- Finalize the KPI Reference.
- Finalize the Data Model Documentation.

### Dashboard Validation

- Review Page 1 — Recruitment Overview.
- Review Page 2 — Recruitment Status & Pipeline.
- Review Page 3 — Recruiter & Branch Performance.
- Verify Year slicer interactions.
- Verify Month slicer interactions.
- Verify Branch slicer interactions.
- Verify Recruiter slicer interactions.
- Review chart titles, labels, and visual formatting.
- Validate dynamic analytical summaries.
- Review obsolete navigation buttons and bookmarks.
- Confirm consistent dashboard design and color coding.

### Project Finalization

- Complete the Business Insights and Recommendations Report.
- Verify that recommendations are supported by analytical findings.
- Complete final project documentation.
- Prepare privacy-safe dashboard screenshots.
- Prepare portfolio presentation and README documentation.
- Conduct final project review.

---

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Project Charter — Version 1.2**

**November 26, 2026**
