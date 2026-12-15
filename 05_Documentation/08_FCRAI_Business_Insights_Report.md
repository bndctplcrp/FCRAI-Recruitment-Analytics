# 08\_FCRAI\_Business\_Insights\_Report

# BUSINESS INSIGHTS AND RECOMMENDATIONS REPORT

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Document ID:** 08\_FCRAI\_Business\_Insights\_and\_Recommendations\_Report  
**Document Version:** 1.0  
**Prepared By:** Benedict V. Policarpio  
**Date:** November 27, 2026  
**Business Domain:** Human Resources / Talent Acquisition  
**Project Classification:** Independent Analytics Portfolio Case Study  
**Technology Stack:** Microsoft Excel, Power Query, and Power BI  
**Document Status:** Analytical Findings Documented — Final Validation Pending

---

## 1. Executive Summary

The FastCash Recruitment Analytics & Intelligence (FCRAI) project was developed to provide a centralized analytical view of recruitment activity, screening outcomes, hiring conversion, and operational recruitment performance.

The project utilizes a cleaned and deduplicated recruitment dataset, standardized DAX measures, and an interactive three-page Power BI dashboard to identify recruitment patterns and potential opportunities for process improvement.

The latest dashboard displays 10,445 application records and 479 hired application records, resulting in an overall hiring rate of 4.59%.

Initial screening represents the largest recorded unsuccessful recruitment outcome, accounting for 6,857 application records or 65.65% of the analytical dataset. This suggests that initial screening is a priority area for further investigation and recruitment process improvement.

Recruitment activity varies considerably across reporting months, geographic areas, positions, branches, and recruiters. July 2026 recorded the highest application volume, while hiring rates differ substantially across operational segments.

The analysis identifies five primary improvement opportunities:

- Improve the relevance and quality of incoming applications.
- Investigate recurring screening failures and candidate communication issues.
- Improve recruitment workload and resource planning.
- Investigate differences in hiring outcomes across operational segments.
- Strengthen recruitment data quality and reporting governance.

These findings provide a foundation for evidence-based recruitment decisions. However, final business conclusions remain subject to data reconciliation, validation of recruitment-stage chronology, and review of outstanding data quality limitations.

This report represents an independent analytics portfolio case study and does not constitute formally approved organizational findings.

---

## 2. Report Purpose and Objectives

### 2.1 Purpose

This report translates the analytical results of the FCRAI Power BI dashboard into understandable business findings, operational implications, and actionable recommendations for recruitment management.

Unlike technical project documentation, this report focuses on interpreting recruitment outcomes and identifying opportunities to improve recruitment processes.

### 2.2 Objectives

| ID | Objective |
| --- | --- |
| INS-OBJ-01 | Evaluate overall recruitment volume and hiring outcomes |
| INS-OBJ-02 | Identify the largest recorded unsuccessful recruitment outcomes |
| INS-OBJ-03 | Evaluate recorded interview-stage coverage |
| INS-OBJ-04 | Identify recurring initial screening feedback |
| INS-OBJ-05 | Compare recruitment performance across operational segments |
| INS-OBJ-06 | Identify potential recruitment improvement opportunities |
| INS-OBJ-07 | Evaluate limitations affecting recruitment decisions |
| INS-OBJ-08 | Develop prioritized, evidence-based business recommendations |

### 2.3 Intended Audience

| Stakeholder | Intended Use |
| --- | --- |
| HR Management | Evaluate overall recruitment outcomes and improvement priorities |
| Talent Acquisition Team | Investigate screening and candidate engagement issues |
| Recruitment Leads | Review recruiter workload and hiring outcomes |
| Area Management | Evaluate geographic recruitment differences |
| Branch Management | Investigate branch-level hiring performance |
| Data Analyst | Maintain reliable recruitment reporting and monitor analytical trends |
| Data Custodian | Support recruitment data quality and governance |

---

## 3. Analytical Scope and Methodology

### 3.1 Data Sources

| Attribute | Description |
| --- | --- |
| Original Data Source | 2026\_FC\_APPLICANTS\_DATA\_BASE\_1.xlsx |
| Source Worksheet | rfaaw |
| Analytical Dataset | Applicants\_Final |
| Original Application Records | 10,616 |
| Previously Documented Duplicate Removals | 171 |
| Final Application Records | 10,445 |
| Previously Documented Analytical Columns | 40 |
| Power BI Model Tables | 4 visible tables |
| DAX Measures | 27 |
| Dashboard Pages | 3 |

### 3.2 Dashboard Scope

| Page | Dashboard Title | Analytical Focus |
| --- | --- | --- |
| 1 | Recruitment Overview | Overall recruitment activity, hiring outcomes, status distribution, and monthly trends |
| 2 | Recruitment Funnel Analysis | Recorded interview coverage, unsuccessful applications, and screening feedback |
| 3 | Recruiter & Branch Performance | Hiring-rate comparisons across recruiters, branches, areas, and positions |

### 3.3 Analytical Approach

The following analytical methods were applied through the Power BI report:

- Descriptive analysis.
- Recruitment outcome distribution analysis.
- Application-to-hire rate calculation.
- Monthly recruitment trend analysis.
- Recorded interview-stage coverage analysis.
- Screening feedback analysis.
- Comparative operational performance analysis.
- Minimum-volume-based performance evaluation.
- Supporting data quality assessment.

### 3.4 Interpretation Principles

The analytical unit is one retained application record rather than one unique individual.

Hiring Rate represents the proportion of application records currently classified as hired.

Time-based recruitment reporting uses ApplicationDate as its primary date basis.

Interview-stage counts are based on populated interview dates rather than independently verified interview attendance or sequential applicant progression.

The report distinguishes observed dashboard values from historical audit references, calculated insights, proposed explanations, and recommendations.

### 3.5 Report Filter Context

| Dashboard Page | Visible Slicer Selection in Export |
| --- | --- |
| Recruitment Overview | Year, Month, and Branch set to All |
| Recruitment Funnel Analysis | Year, Month, and Branch set to All; Position set to BRANCH OIC2 |
| Recruiter & Branch Performance | Year, Month, Branch, and Recruiter set to All |

The Page 2 results are position-specific and must not be directly presented as company-wide recruitment totals.

Additional visual-level, page-level, or report-level filters require verification in Power BI.

---

## 4. Overall Recruitment Performance

### 4.1 Key Performance Indicators

| KPI | Observed Result |
| --- | --- |
| Total Applications | 10,445 |
| Total Hired | 479 |
| Hiring Rate | 4.59% |
| Applications Not Currently Classified as Hired | 9,966 |
| Proportion Not Currently Classified as Hired | 95.41% |

### 4.2 Key Insight 01 — Overall Application-to-Hire Conversion

**Finding**

The recruitment dataset contains 10,445 application records, of which 479 are currently classified as hired.

This produces an overall hiring rate of 4.59%, equivalent to approximately one hired record for every 22 application records.

**Business Implication**

A considerable volume of applications is processed relative to the number of successful hiring outcomes.

This may indicate a need to investigate application relevance, screening requirements, candidate availability, recruitment demand, and recruitment process effectiveness.

However, the overall hiring rate cannot independently establish that recruitment performance is below expectations because an approved hiring target, industry benchmark, and vacancy requirement have not been established within the available analytical evidence.

**Recommendation**

Establish a validated recruitment performance baseline and compare hiring outcomes against approved staffing requirements and recruitment objectives.

Prioritize application quality and recruitment effectiveness rather than increasing application volume alone.

---

## 5. Recruitment Status and Screening Outcomes

### 5.1 Recruitment Status Distribution

The Recruitment Overview dashboard identifies the following major recruitment outcomes.

| Recruitment Status | Application Records | Share of Total Applications |
| --- | --- | --- |
| FAILED - INITIAL SCREENING | 6,857 | 65.65% |
| FAILED - FINAL INTERVIEW | 1,416 | 13.56% |
| FAILED IN 2ND INTERVIEW | 618 | 5.92% |
| HIRED | 479 | 4.59% |
| Other Recorded Statuses | 1,075 | 10.29% |
| Total | 10,445 | 100.00% |

Other Recorded Statuses represents the residual count after subtracting the four individually identified categories.

Percentages may not sum exactly to 100% because of rounding.

### 5.2 Key Insight 02 — Initial Screening Is the Largest Recorded Unsuccessful Outcome

**Finding**

A total of 6,857 application records are classified as FAILED - INITIAL SCREENING, representing 65.65% of all retained application records.

This is the largest recorded recruitment status in the dataset.

**Business Implication**

Initial screening is the most prominent area of unsuccessful recruitment outcomes.

A large number of applications failing initial screening may consume recruitment personnel time and reduce the efficiency of subsequent recruitment activities.

Potential contributing factors requiring investigation include:

- Applicants not meeting minimum qualifications.
- Unclear or incomplete job advertisements.
- Differences between applicant expectations and position requirements.
- Inadequate applicant prequalification.
- Candidate availability and communication issues.
- Differences in how recruitment personnel apply screening criteria.

These are potential explanations, not verified root causes.

**Recommendation**

Review initial screening requirements and applicant qualification procedures.

Improve job advertisements by clearly communicating:

- Minimum qualifications.
- Relevant experience requirements.
- Job responsibilities.
- Work location.
- Compensation information where authorized.
- Employment conditions.
- Required application documents.

Introduce a standardized pre-screening questionnaire or qualification checklist to identify suitable applicants earlier in the recruitment process.

### 5.3 Key Insight 03 — Unsuccessful Outcomes Remain Substantial at Later Recruitment Stages

**Finding**

The dashboard records:

- 1,416 applications classified as FAILED - FINAL INTERVIEW.
- 618 applications classified as FAILED IN 2ND INTERVIEW.

Together, these two recorded outcomes account for 2,034 application records or approximately 19.47% of the analytical dataset.

The three identified failed-status categories collectively account for 8,891 records, equivalent to 85.12% of all application records.

**Business Implication**

Unsuccessful recruitment outcomes are not limited to initial screening.

Applications that fail at later stages may require additional recruiter coordination, interview scheduling, and management involvement.

The analysis suggests an opportunity to review whether early screening and interview assessments adequately reflect final selection requirements.

The data does not establish the amount of time, cost, or resources consumed by these applications.

**Recommendation**

Improve alignment between initial screening criteria, second-interview assessments, and final-interview evaluation standards.

Review recurring feedback from later-stage unsuccessful applications and identify whether earlier assessments could detect relevant qualification gaps.

Introduce consistent interview evaluation criteria across recruitment personnel and hiring managers.

---

## 6. Recruitment Trend Analysis

### 6.1 Monthly Application and Hiring Outcomes

The Recruitment Overview dashboard displays the following labeled monthly results.

| Application Month | Applications | Records Classified as Hired |
| --- | --- | --- |
| January 2026 | 1,138 | 85 |
| February 2026 | 1,054 | 63 |
| March 2026 | 832 | 34 |
| April 2026 | 655 | 22 |
| May 2026 | 601 | 33 |
| June 2026 | 838 | 53 |
| July 2026 | 1,976 | 78 |
| August 2026 | 1,383 | 48 |
| September 2026 | 1,858 | 38 |

These values represent readable labels in the exported chart rather than a complete monthly reconciliation.

The chart also contains a December 2026 category displaying one hired record. This future reporting period requires investigation against the intended reporting cutoff.

### 6.2 Key Insight 04 — Recruitment Activity Is Uneven Across Months

**Finding**

July 2026 recorded the highest application volume, with 1,976 applications.

May 2026 recorded 601 applications, while September 2026 recorded 1,858 applications.

July application volume was approximately 3.29 times the May application volume.

**Business Implication**

Recruitment activity varies substantially across reporting months.

Periods with higher application volumes may require increased screening capacity, candidate communication, and interview coordination.

Periods with lower application volumes may require different sourcing or staffing strategies.

The available data does not establish whether these variations result from recruitment campaigns, staffing demand, seasonal patterns, or source-data completeness.

**Recommendation**

Develop a monthly recruitment monitoring process that evaluates application volume alongside:

- Approved staffing requirements.
- Recruiter workload.
- Screening outcomes.
- Hiring conversion.
- Pending applications.
- Recruitment campaign activity.

Adjust recruitment resources according to verified operational demand rather than application volume alone.

### 6.3 Key Insight 05 — Higher Application Volume Does Not Necessarily Produce More Hires

**Finding**

January recorded 1,138 applications and 85 hired records, while July recorded 1,976 applications and 78 hired records.

September recorded 1,858 applications but only 38 records currently classified as hired.

| Application Month | Applications | Hired Records | Derived Hiring Rate |
| --- | --- | --- | --- |
| January | 1,138 | 85 | 7.47% |
| July | 1,976 | 78 | 3.95% |
| September | 1,858 | 38 | 2.05% |

**Business Implication**

Higher application volume does not automatically translate into a higher hiring count or hiring rate.

Application relevance, recruitment requirements, screening effectiveness, and the time available for applications to progress may influence the observed differences.

More recent application cohorts may also have had less time to reach successful hiring outcomes.

**Recommendation**

Evaluate application quality and hiring conversion alongside application volume.

When comparing monthly performance, use application cohorts with comparable opportunities to complete the recruitment process.

Consider introducing separate hire-date-based reporting in a future analytical enhancement after validating HireDate completeness.

---

## 7. Recruitment Funnel Analysis

### 7.1 Analytical Filter Context

The exported Recruitment Funnel Analysis page is filtered to:

**Position: BRANCH OIC2**

Year, Month, and Branch are displayed as All.

The following results apply specifically to the selected position.

### 7.2 Recorded Recruitment Stage Coverage

| Recruitment Stage | Recorded Count | Percentage of Applications |
| --- | --- | --- |
| Applications | 523 | 100.0% |
| Initial Interview | 519 | 99.2% |
| Second Interview | 152 | 29.1% |
| Final Interview | 77 | 14.7% |
| Hired | 26 | 5.0% |

### 7.3 Interview Coverage and Stage Ratios

| Metric | Observed Result |
| --- | --- |
| Initial Interview Coverage Rate | 99.2% |
| Second-to-Initial Ratio | 29.3% |
| Final-to-Second Ratio | 50.7% |
| Derived Application-to-Hire Rate | 4.97% |

### 7.4 Key Insight 06 — Recorded Interview Counts Decline Across Recruitment Stages

**Finding**

For BRANCH OIC2, 519 application records contain an initial interview date, compared with 152 containing a second interview date and 77 containing a final interview date.

Only 26 application records are currently classified as hired.

**Business Implication**

Although initial interview-date coverage is high, substantially fewer records contain later-stage interview dates.

This pattern indicates that later-stage interview coverage is significantly lower than initial interview coverage.

However, the current funnel uses independently recorded stage counts. It does not establish that every candidate progressed through the same sequence or that the differences between stage counts represent confirmed candidate drop-offs.

**Recommendation**

Review recruitment-stage tracking practices and standardize the recording of:

- Interview endorsement dates.
- Interview completion dates.
- Interview feedback.
- Recruitment-stage decisions.
- Candidate withdrawal or nonresponse.
- Final recruitment outcomes.

Develop validated stage-transition measures in a future project enhancement if reliable application-level progression data becomes available.

### 7.5 Unsuccessful Applications by Status

For the selected BRANCH OIC2 position, the dashboard displays the following unsuccessful recruitment outcomes.

| Recruitment Status | Applications |
| --- | --- |
| FAILED - INITIAL SCREENING | 323 |
| FAILED - FINAL INTERVIEW | 77 |
| WITHDRAWN | 14 |
| DECLINED JOB OFFER | 11 |
| FAILED IN 2ND INTERVIEW | 5 |

### 7.6 Key Insight 07 — Initial Screening Is Also the Largest Unsuccessful Outcome for BRANCH OIC2

**Finding**

The selected BRANCH OIC2 position contains 323 applications classified as FAILED - INITIAL SCREENING.

This represents approximately 61.76% of the 523 application records associated with the selected position.

**Business Implication**

The prominence of initial screening failures at both the overall dataset level and the selected position level supports prioritizing a review of screening requirements.

However, additional position-level comparisons are necessary before determining whether the same pattern exists consistently across all recruitment roles.

**Recommendation**

Review BRANCH OIC2 qualification requirements, applicant sourcing criteria, and initial screening procedures.

Compare unsuccessful outcomes across positions using equivalent reporting periods and documented application eligibility rules.

---

## 8. Screening Feedback Analysis

### 8.1 Observed Screening Feedback

The Recruitment Funnel Analysis dashboard displays the following readable initial interview feedback categories for BRANCH OIC2.

| Screening Feedback | Application Records |
| --- | --- |
| Passed | 149 |
| Not Responding | 115 |
| Not enough relate... | 102 |
| High Salary Demand | 62 |
| Not interested | 28 |
| Currently employed | 14 |
| Not good commun... | 12 |

Some feedback labels are truncated in the dashboard export. Their complete descriptions require verification before formal classification.

### 8.2 Key Insight 08 — Candidate Communication Is a Potential Recruitment Improvement Area

**Finding**

Not Responding appears in 115 application records and is one of the most frequently recorded screening feedback categories for the selected position.

This represents approximately 21.99% of the 523 BRANCH OIC2 application records.

**Business Implication**

Candidate responsiveness may influence recruitment coordination and the ability to move suitable applications through subsequent recruitment activities.

Potential explanations include unavailable contact information, delayed communication, candidate disengagement, unsuitable employment conditions, or changes in candidate availability.

The available data does not establish which explanation is responsible.

**Recommendation**

Establish a standardized candidate communication process covering:

- Initial contact attempts.
- Interview invitations.
- Interview confirmation.
- Follow-up communication.
- Candidate response recording.
- Appropriate closure of inactive applications.

Review contact-information completeness and accuracy before interpreting nonresponse as candidate disengagement.

### 8.3 Key Insight 09 — Compensation Expectations May Affect Candidate Suitability or Interest

**Finding**

High Salary Demand appears in 62 screening feedback records for BRANCH OIC2.

**Business Implication**

Compensation expectations may represent a point of misalignment between applicants and the position being offered.

However, the analytical dataset does not contain sufficiently validated salary benchmarks or compensation details to determine whether offered compensation is competitive.

**Recommendation**

Where organizational policy permits, communicate approved compensation ranges and employment conditions earlier in the recruitment process.

Review recurring compensation-related feedback with HR Management.

Conduct a separate compensation assessment if reliable salary and market information becomes available.

### 8.4 Feedback Classification Limitation

Passed is the most frequently recorded screening feedback category, with 149 records.

This demonstrates that screening feedback contains both positive and potentially unsuccessful outcomes.

The entire feedback distribution must not be interpreted as a distribution of rejection reasons.

A standardized feedback classification framework should distinguish successful screening outcomes, qualification concerns, communication issues, compensation expectations, and candidate availability.

---

## 9. Branch Recruitment Performance

### 9.1 Observed Application Volume by Branch

| Branch | Applications |
| --- | --- |
| LUCENA | 265 |
| TARLAC | 252 |
| CALAMBA | 250 |
| LEGASPI | 217 |

These are the branch entries visible in the Recruitment Overview export and do not represent the complete branch inventory.

### 9.2 Observed Branch Hiring Rates

| Branch | Hiring Rate |
| --- | --- |
| GUIGUINTO | 0.70% |
| SOLANO | 0.78% |
| STA.ROSA | 0.78% |
| CABANATUAN | 1.04% |
| BUSTOS | 1.16% |

### 9.3 Key Insight 10 — Branch-Level Hiring Outcomes Require Targeted Investigation

**Finding**

Several visible branches have hiring rates below the observed overall hiring rate of 4.59%.

The Page 3 analytical summary also identifies PUERTO PRINCESA as the lowest hiring-rate branch under its implemented comparison logic.

However, the exported summary does not display the numerical hiring rate for that branch.

**Business Implication**

Recruitment outcomes differ across branches, suggesting that branch-specific recruitment conditions may require further investigation.

Potential factors include:

- Local candidate availability.
- Position requirements.
- Recruitment demand.
- Geographic accessibility.
- Candidate employment expectations.
- Recruiter assignments.
- Application cohort maturity.

Differences in hiring rates do not independently establish that a branch is underperforming against its staffing requirements.

**Recommendation**

Conduct targeted recruitment reviews for branches with relatively low hiring rates and sufficient application volumes.

Include application counts, open vacancies, position requirements, candidate feedback, and hiring targets in the assessment.

Verify consistency between chart-level filters and the dynamic analytical summary before establishing branch rankings.

---

## 10. Regional Recruitment Performance

### 10.1 Observed Hiring Rate by Area

| Area | Hiring Rate |
| --- | --- |
| CENTRAL LUZON | 3.07% |
| SOUTH LUZON | 3.12% |
| NORTH LUZON | 4.01% |
| VISAYAS | 9.20% |
| MINDANAO | 9.28% |

### 10.2 Key Insight 11 — Hiring Rates Differ Across Geographic Areas

**Finding**

MINDANAO recorded the highest displayed area hiring rate of 9.28%, while CENTRAL LUZON recorded the lowest displayed rate of 3.07%.

The difference between these observed rates is 6.21 percentage points.

VISAYAS also recorded a relatively high hiring rate of 9.20%.

**Business Implication**

Recruitment conversion differs substantially across geographic areas.

Regional differences may reflect local labor-market conditions, position distribution, recruitment requirements, applicant profiles, or recruitment process differences.

Areas with relatively high observed hiring rates may provide useful opportunities for identifying recruitment practices that could be adapted elsewhere.

However, differences in application volumes and recruitment requirements must be considered before interpreting regional performance.

**Recommendation**

Conduct a comparative review of regional recruitment practices.

Investigate whether sourcing methods, screening criteria, recruitment communication, and candidate engagement differ across areas.

Evaluate successful practices in higher-conversion areas for potential application in other locations, subject to comparable operational conditions.

---

## 11. Position-Level Recruitment Performance

### 11.1 Observed Hiring Rate by Position

| Position | Hiring Rate |
| --- | --- |
| MARKETING REPRESENTATIVE | 4.39% |
| BRANCH OIC2 | 4.97% |
| BRANCH OIC1 | 5.56% |
| CUSTOMER SERVICE REPRESENTATIVE | 15.05% |

### 11.2 Key Insight 12 — Hiring Conversion Varies Considerably by Position

**Finding**

CUSTOMER SERVICE REPRESENTATIVE recorded the highest displayed position hiring rate at 15.05%.

MARKETING REPRESENTATIVE recorded the lowest displayed position hiring rate at 4.39%.

The difference between these two displayed rates is 10.66 percentage points.

**Business Implication**

Different recruitment positions may require different sourcing approaches, qualification criteria, and candidate engagement strategies.

A standardized recruitment strategy applied uniformly to all positions may not sufficiently address their distinct requirements.

The higher conversion rate for CUSTOMER SERVICE REPRESENTATIVE does not independently establish greater recruitment efficiency because application volumes, vacancy requirements, and selection criteria may differ.

**Recommendation**

Develop position-specific recruitment strategies.

For positions with relatively low hiring conversion:

- Review minimum qualification requirements.
- Evaluate applicant sourcing relevance.
- Review recurring screening feedback.
- Identify common qualification gaps.
- Review employment expectations and candidate availability.

For positions with relatively high hiring conversion, investigate practices that may be transferable to other recruitment roles.

---

## 12. Recruiter Performance Analysis

### 12.1 Observed Recruitment Performance Variation

The Recruiter & Branch Performance dashboard displays different hiring rates across recruitment personnel.

Among the visible recruiter chart entries, hiring rates range from 1.05% to 9.11%.

Additional recruiter categories may exist outside the visible chart area.

Individual recruiter identifiers are omitted from this report's summary to support privacy-conscious performance reporting.

### 12.2 Key Insight 13 — Recruiter-Level Results Require Workload and Assignment Context

**Finding**

Observed recruiter hiring rates vary substantially.

The model uses a minimum application threshold of 30 for selected performance comparisons and analytical summaries.

**Business Implication**

Hiring rates may identify recruitment performance patterns, but they are influenced by factors beyond individual recruiter activity.

Relevant factors include:

- Number of assigned applications.
- Difficulty of assigned positions.
- Geographic recruitment conditions.
- Applicant qualification levels.
- Number of available vacancies.
- Completeness of recruitment outcomes.
- Recruitment process responsibilities.

Recruiter hiring rates should therefore not be used as the sole basis for performance evaluation.

**Recommendation**

Develop a balanced recruiter performance assessment incorporating:

- Assigned application volume.
- Successful hiring outcomes.
- Hiring rate.
- Position and branch assignments.
- Candidate communication performance, where reliably recorded.
- Recruitment workload.
- Data completeness.

Use comparable assignments and sufficient application volumes when evaluating recruiter performance.

Avoid punitive performance decisions based solely on dashboard rankings.

### 12.3 Minimum-Volume Governance

| Application Volume | Interpretation |
| --- | --- |
| Fewer than 30 applications | Low-volume result requiring caution |
| At least 30 applications | Meets the implemented minimum-volume convention |

The minimum-volume threshold is an analytical convention rather than proof of statistical significance.

---

## 13. Data Quality Insights

### 13.1 Historical Data Quality Findings

The following findings originate from earlier project documentation and require refreshed validation.

| Data Quality Issue | Historical Result |
| --- | --- |
| Original Application Records | 10,616 |
| Removed Duplicate Records | 171 |
| Missing Contact Numbers | 106 |
| Missing Application Dates | 0 |
| Hired Records Without Hire Date | 32 |
| Initial Interview Before Application | 206 |
| Unique Records with Suspicious Date Sequences | 258 |
| Application Month and Date Mismatches | 57 |
| Future-Dated Applications in Earlier Snapshot | 80 |
| Duplicate Groups with Conflicting Recruitment Statuses | 8 |

These findings may overlap and must not be added together to determine the total number of affected application records.

### 13.2 Key Insight 14 — Data Quality Issues May Affect Recruitment Reporting Reliability

**Finding**

The documented recruitment dataset contains missing information, suspicious recruitment-date sequences, conflicting duplicate statuses, and historical date-related inconsistencies.

Supporting Power Query audit queries and Power BI data quality measures have been implemented.

However, the current evaluated results of all data quality checks have not been independently verified.

**Business Implication**

Incomplete and inconsistent recruitment information may affect recruitment counts, hiring-rate calculations, date-based analysis, and performance comparisons.

Unreliable interview and hiring dates also limit the ability to calculate defensible recruitment-stage durations and time-to-hire measures.

**Recommendation**

Establish a recurring recruitment data quality review.

Prioritize:

- Verification of duplicate record-retention decisions.
- Consistent recruitment status definitions.
- Accurate application and interview dates.
- Completeness of hiring dates.
- Correct recruiter and branch assignments.
- Contact-information completeness.
- Consistent reporting-period classifications.

Refresh and reconcile the supporting Power Query audits before releasing final recruitment findings.

### 13.3 Internal Data Quality Monitoring

Although the dedicated fourth dashboard page has been removed, the following six data quality measures remain available in the Power BI model:

| Measure | Monitoring Purpose |
| --- | --- |
| Missing Contact Numbers | Identify incomplete contact information |
| Missing Application Dates | Identify missing primary reporting dates |
| Hired Without Hire Date | Identify incomplete hiring documentation |
| Missing Contact Rate | Monitor contact-information completeness |
| Initial Interview Before Application | Identify suspicious interview chronology |
| Missing Field Count | Evaluate missing values across selected fields |

Data quality monitoring remains a required supporting project activity.

---

## 14. Consolidated Business Findings

| ID | Key Finding | Business Implication | Proposed Priority |
| --- | --- | --- | --- |
| INS-01 | Overall hiring rate is 4.59% | Application-to-hire effectiveness requires investigation against hiring targets | High |
| INS-02 | Initial screening failures represent 65.65% of applications | Applicant relevance and screening procedures are priority review areas | High |
| INS-03 | Later-stage failed statuses account for 2,034 records | Screening and interview assessment alignment may require improvement | High |
| INS-04 | July has the highest application volume | Recruitment workload varies across months | Medium |
| INS-05 | Higher application volume does not always produce more hires | Application quality and cohort maturity should be considered | High |
| INS-06 | Recorded interview counts decline across stages | Recruitment-stage tracking and progression require validation | High |
| INS-07 | Initial screening is the largest unsuccessful outcome for BRANCH OIC2 | Position-specific screening procedures require review | High |
| INS-08 | Candidate nonresponse is frequently recorded | Candidate communication may require improvement | High |
| INS-09 | Compensation expectations appear in screening feedback | Employment expectations may require earlier clarification | Medium |
| INS-10 | Several branches have relatively low hiring rates | Targeted branch recruitment reviews are needed | High |
| INS-11 | Regional hiring rates differ substantially | Regional recruitment practices require comparative assessment | Medium |
| INS-12 | Hiring rates vary by position | Position-specific recruitment strategies may be beneficial | High |
| INS-13 | Recruiter hiring rates vary | Performance evaluation requires workload and assignment context | Medium |
| INS-14 | Data quality exceptions remain unresolved | Reporting accuracy and analytical reliability require validation | Critical |

The proposed priorities reflect the observed prevalence and potential decision impact of the findings. They do not represent formally approved organizational priorities.

---

## 15. Business Recommendations

### REC-001 — Improve Applicant Prequalification

**Priority:** High

**Supporting Findings:** INS-01, INS-02, INS-05, INS-07

**Recommended Actions:**

- Establish standardized minimum qualification criteria.
- Improve the clarity of recruitment advertisements.
- Introduce position-specific screening questionnaires.
- Review applicant sourcing relevance.
- Monitor unsuccessful initial screening outcomes.

**Expected Business Benefit:**

Improved applicant suitability and reduced avoidable screening workload.

**Suggested Monitoring Indicators:**

- Initial screening failure share.
- Total Applications.
- Hiring Rate.
- Screening feedback distribution.

---

### REC-002 — Standardize Recruitment Screening and Interview Assessments

**Priority:** High

**Supporting Findings:** INS-02, INS-03, INS-06

**Recommended Actions:**

- Develop standardized screening and interview evaluation criteria.
- Align initial screening with final selection requirements.
- Review recurring unsuccessful interview feedback.
- Standardize recruitment-stage status recording.
- Validate application-level stage progression.

**Expected Business Benefit:**

More consistent candidate evaluation and improved visibility into recruitment-stage outcomes.

**Suggested Monitoring Indicators:**

- Recorded interview counts.
- Initial Interview Coverage Rate.
- Second-to-Initial Ratio.
- Final-to-Second Ratio.
- Validated stage-conversion measures, when available.

---

### REC-003 — Improve Candidate Communication and Follow-Up

**Priority:** High

**Supporting Findings:** INS-08, INS-09

**Recommended Actions:**

- Verify candidate contact information.
- Establish consistent candidate follow-up procedures.
- Standardize interview confirmation messages.
- Record candidate response outcomes.
- Communicate approved employment expectations earlier.

**Expected Business Benefit:**

Improved candidate engagement and potentially fewer avoidable communication-related recruitment issues.

**Suggested Monitoring Indicators:**

- Not Responding feedback count.
- Missing Contact Numbers.
- Missing Contact Rate.
- Withdrawal and declined-offer counts.

---

### REC-004 — Develop Position-Specific Recruitment Strategies

**Priority:** High

**Supporting Findings:** INS-07, INS-12

**Recommended Actions:**

- Review position-specific recruitment requirements.
- Identify common qualification gaps.
- Evaluate position-specific sourcing approaches.
- Compare screening feedback across positions.
- Review compensation and employment expectations where appropriate.

**Expected Business Benefit:**

Improved alignment between recruitment methods and individual position requirements.

**Suggested Monitoring Indicators:**

- Hiring Rate by Position.
- Application volume by position.
- Unsuccessful recruitment outcomes by position.
- Screening feedback distribution by position.

---

### REC-005 — Conduct Targeted Branch and Regional Recruitment Reviews

**Priority:** High

**Supporting Findings:** INS-10, INS-11

**Recommended Actions:**

- Identify sufficiently populated low-conversion branches.
- Review local recruitment conditions.
- Compare recruitment practices across geographic areas.
- Investigate branch-level staffing requirements.
- Share potentially effective recruitment practices across comparable locations.

**Expected Business Benefit:**

Improved understanding of geographic recruitment differences and more targeted recruitment interventions.

**Suggested Monitoring Indicators:**

- Hiring Rate by Branch.
- Hiring Rate by Area.
- Application counts by branch and area.
- Hiring target achievement, once reliable target data becomes available.

---

### REC-006 — Improve Recruitment Resource and Workload Planning

**Priority:** Medium

**Supporting Findings:** INS-04, INS-05, INS-13

**Recommended Actions:**

- Monitor monthly application volumes.
- Review recruiter assignments and application workloads.
- Plan screening capacity around verified recruitment demand.
- Compare recruitment outcomes across comparable application cohorts.
- Avoid using application volume alone as a performance measure.

**Expected Business Benefit:**

More informed allocation of recruitment personnel and screening resources.

**Suggested Monitoring Indicators:**

- Monthly application volume.
- Applications by recruiter.
- Hired records by recruiter.
- Hiring Rate by Recruiter.

---

### REC-007 — Strengthen Recruitment Data Quality Governance

**Priority:** Critical

**Supporting Findings:** INS-14

**Recommended Actions:**

- Resolve outstanding Power Query transformation issues.
- Review conflicting duplicate records.
- Standardize recruitment status definitions.
- Establish clear recruitment-date validation rules.
- Improve hiring-date completeness.
- Verify reporting-period boundaries.
- Refresh and reconcile supporting audit queries.
- Document unresolved data quality limitations.

**Expected Business Benefit:**

Improved reliability, traceability, and consistency of recruitment reporting.

**Suggested Monitoring Indicators:**

- Missing Contact Rate.
- Hired Without Hire Date.
- Date chronology exceptions.
- Duplicate audit discrepancies.
- Data quality validation results.

---

## 16. Recommended Implementation Roadmap

The following roadmap is a proposed implementation plan beginning after management review and approval.

It does not represent an existing organizational commitment.

| Phase | Proposed Timing | Recommended Activity | Proposed Responsible Role | Expected Output |
| --- | --- | --- | --- | --- |
| Phase 1 | Weeks 1–2 | Refresh and reconcile recruitment data | Data Analyst / Data Custodian | Validated analytical baseline |
| Phase 1 | Weeks 1–2 | Review initial screening failure patterns | Talent Acquisition Lead | Screening improvement assessment |
| Phase 1 | Weeks 1–2 | Review inconsistent recruitment statuses and dates | Recruitment Operations | Standardized reporting rules |
| Phase 2 | Weeks 3–4 | Develop standardized prequalification criteria | Talent Acquisition Team | Position-specific screening checklist |
| Phase 2 | Weeks 3–4 | Review candidate communication procedures | Recruitment Lead | Standardized communication process |
| Phase 2 | Weeks 3–4 | Investigate low-conversion branches | Area and Branch Management | Branch recruitment assessment |
| Phase 3 | Month 2 | Evaluate position-specific recruitment strategies | HR Management / Talent Acquisition | Recruitment strategy improvement plan |
| Phase 3 | Month 2 | Review recruiter workload and assignments | Recruitment Lead | Workload allocation assessment |
| Phase 4 | Month 3 | Compare recruitment results against the validated baseline | Data Analyst / HR Management | Recruitment performance review |
| Phase 4 | Month 3 | Refine recruitment interventions based on measured outcomes | HR Management | Continuous improvement plan |

---

## 17. Recommended KPI Monitoring Framework

### 17.1 Existing Analytical Indicators

| Monitoring Indicator | Current Implementation | Suggested Frequency |
| --- | --- | --- |
| Total Applications | Existing DAX measure | Weekly |
| Total Hired | Existing DAX measure | Weekly |
| Hiring Rate | Existing DAX measure | Weekly |
| Recruitment Status Distribution | Existing categorical analysis | Weekly |
| Initial Interview Coverage Rate | Existing DAX measure | Weekly |
| Second-to-Initial Ratio | Existing DAX measure | Weekly |
| Final-to-Second Ratio | Existing DAX measure | Weekly |
| Screening Feedback Distribution | Existing categorical analysis | Weekly |
| Hiring Rate by Branch | Existing segmented analysis | Monthly |
| Hiring Rate by Area | Existing segmented analysis | Monthly |
| Hiring Rate by Position | Existing segmented analysis | Monthly |
| Hiring Rate by Recruiter | Existing segmented analysis | Monthly |
| Missing Contact Rate | Existing internal measure | Weekly |
| Hired Without Hire Date | Existing internal measure | Weekly |
| Date Chronology Exceptions | Existing measures and audits | Weekly |

### 17.2 Proposed Additional Performance Indicators

The following indicators may be introduced after the required data and business definitions have been validated.

| Proposed Indicator | Purpose | Implementation Requirement |
| --- | --- | --- |
| Initial Screening Failure Rate | Monitor the proportion of applications failing initial screening | Validated status classification |
| Failure Rate | Monitor defined failed recruitment outcomes | Approved failure-status mapping |
| Candidate Response Rate | Monitor candidate communication effectiveness | Reliable contact-attempt and response records |
| Validated Stage Conversion Rate | Measure verified applicant progression | Reliable application-level stage history |
| Time to Hire | Evaluate recruitment duration | Valid application and hiring dates |
| Hiring Target Achievement | Compare hiring outcomes with staffing requirements | Approved recruitment target data |
| Offer Acceptance Rate | Evaluate candidate acceptance of job offers | Complete and validated offer outcome records |
| Recruiter Workload | Monitor application allocation | Reliable recruiter assignment data |
| Recruitment Source Effectiveness | Compare sourcing channel outcomes | Complete and meaningfully varied source data |

These indicators are proposed enhancements and are not represented as existing dedicated KPI measures unless already documented in the KPI Reference.

### 17.3 Performance Target Governance

Performance targets should be established only after:

1. Validating the recruitment dataset.
2. Confirming KPI definitions.
3. Establishing an appropriate reporting baseline.
4. Reviewing approved hiring requirements.
5. Obtaining relevant management input.
6. Identifying realistic improvement objectives.

No arbitrary hiring-rate target or percentage improvement is represented as an approved organizational requirement.

---

## 18. Expected Business Impact

The recommended recruitment improvements are intended to support the following benefits.

| Business Area | Expected Benefit |
| --- | --- |
| Applicant Quality | Improved relevance of incoming applications |
| Initial Screening | Reduced avoidable screening workload |
| Recruitment Coordination | More consistent candidate progression and communication |
| Candidate Engagement | Improved visibility into candidate availability and responsiveness |
| Position-Level Recruitment | Better alignment between sourcing and position requirements |
| Branch Recruitment | More targeted investigation of low-conversion outcomes |
| Regional Recruitment | Improved understanding of geographic performance differences |
| Recruiter Management | More balanced workload and performance evaluation |
| Recruitment Reporting | Improved KPI consistency and reporting reliability |
| Data Governance | Reduced reporting uncertainty and stronger validation practices |
| Management Decision-Making | Improved access to structured recruitment evidence |

These benefits represent expected outcomes of the recommendations rather than demonstrated improvements.

Actual impact must be measured after implementation using validated and comparable recruitment performance indicators.

---

## 19. Analytical Limitations and Considerations

The following limitations must be considered when interpreting the report:

1. Application records do not necessarily represent distinct individuals.
2. Hiring Rate measures application records currently classified as hired rather than verified same-period hiring activity.
3. Application-date cohorts may differ in the time available to complete recruitment.
4. Independently recorded interview counts do not establish verified sequential applicant progression.
5. Missing interview dates may represent expected recruitment outcomes rather than data errors.
6. Some records classified as hired contain missing hiring dates.
7. Conflicting recruitment statuses within duplicate groups may affect hiring calculations.
8. Interview chronology anomalies may prevent reliable recruitment duration calculations.
9. Historical audit counts require refreshed validation.
10. Some application dates may fall outside the intended reporting period.
11. The dashboard includes a December 2026 category, which requires review because it extends beyond the report preparation date.
12. The visible monthly chart labels do not fully reconcile with the overall displayed hired count. Additional date categories, filters, unmatched dates, and chart-label settings require investigation.
13. The Recruitment Funnel Analysis export is filtered to BRANCH OIC2 and must not be interpreted as an organization-wide funnel.
14. Recruitment source effectiveness cannot be reliably assessed without sufficient variation in source categories.
15. Recruitment costs and approved staffing targets are not established in the current analytical evidence.
16. Low-volume groups may produce unstable or extreme hiring rates.
17. The minimum-volume threshold of 30 does not independently establish statistical significance.
18. Recruiter and branch hiring rates do not control for all operational differences.
19. The Page 3 analytical summary and visible branch chart may use different comparison or filtering contexts.
20. The findings identify descriptive patterns and potential improvement opportunities rather than verified causal relationships.

The findings should therefore be used to guide further investigation and informed decision-making rather than establish unsupported conclusions.

---

## 20. Final Conclusion

The FastCash Recruitment Analytics & Intelligence project provides a structured analytical foundation for understanding recruitment activity, screening outcomes, hiring conversion, and operational recruitment performance.

The latest Power BI dashboard displays 10,445 application records, 479 hired application records, and an overall hiring rate of 4.59%.

The most significant observed recruitment outcome is initial screening failure, which accounts for 6,857 application records or 65.65% of the analytical dataset.

Recruitment performance also varies across reporting months, branches, geographic areas, positions, and recruiters.

The findings suggest that recruitment improvement efforts should prioritize applicant prequalification, standardized screening procedures, candidate communication, position-specific recruitment strategies, targeted branch reviews, and stronger data quality governance.

The most immediate analytical priority is to establish a reliable recruitment reporting baseline by reconciling source records, validating recruitment KPIs, and reviewing outstanding data quality exceptions.

The most prominent operational improvement opportunity is to investigate the high prevalence of unsuccessful initial screening outcomes and determine whether changes to applicant qualification and recruitment procedures could improve application relevance.

The FCRAI dashboard enables stakeholders to move beyond basic recruitment record monitoring toward structured, evidence-based investigation of recruitment performance.

Further improvements should be evaluated through validated reporting indicators, consistent performance definitions, and measurable outcomes.

**Overall Analytical Assessment: Recruitment Improvement Opportunities Identified — Final Data Validation and Business Review Pending**

---

## 21. Supporting Project Documentation

| Document | Supporting Purpose |
| --- | --- |
| 01\_FCRAI\_Project\_Charter | Project objectives, business questions, scope, and success criteria |
| 02\_FCRAI\_Initial\_Data\_Assessment\_Report | Original recruitment data observations |
| 03\_FCRAI\_Data\_Cleaning\_Transformation\_Log | Implemented data cleaning and transformation procedures |
| 04\_FCRAI\_Data\_Quality\_Report | Data quality findings and validation results |
| 05\_FCRAI\_Data\_Dictionary | Analytical field definitions and data types |
| 06\_FCRAI\_KPI\_Reference | Recruitment KPI definitions and DAX calculations |
| 07\_FCRAI\_Data\_Model\_Documentation | Power BI model architecture and analytical relationships |
| 08\_FCRAI\_Business\_Insights\_and\_Recommendations\_Report | Business findings, implications, and recommended actions |

### Primary Analytical Evidence

**Dashboard Export:** FCRAI\_FastCash\_Recruitment\_Analytics.pdf

- Page 1 — Recruitment Overview.
- Page 2 — Recruitment Funnel Analysis.
- Page 3 — Recruiter & Branch Performance.

**Supporting Technical Evidence:**

- Power BI DAX measure inventory.
- Documented Power Query transformation results.
- Historical data quality findings.
- Power BI model table inventory.

---

## 22. Report Review and Acceptance

| Review Area | Status |
| --- | --- |
| Business Insights Documentation | Completed |
| Dashboard Findings Review | Completed using exported dashboard |
| Business Recommendations | Proposed |
| Supporting KPI Definitions | Documented |
| Historical Data Quality Findings | Documented |
| Refreshed Data Reconciliation | Pending |
| Final KPI Validation | Pending |
| Root Cause Verification | Pending |
| Organizational Management Review | Not formally conducted |
| Recommendation Implementation | Not implemented |
| Business Impact Measurement | Pending future implementation |
| Final Report Acceptance | Pending validation |

This report does not constitute formal FastCash organizational approval, authorization, or confirmation of implemented operational improvements.

---

## 23. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | November 27, 2026 | Established the initial Business Insights and Recommendations Report based on the three-page Power BI dashboard, documented recruitment KPIs, observed recruitment outcomes, historical data quality findings, and proposed operational recommendations |

---

**FCRAI — FastCash Recruitment Analytics & Intelligence**

**Business Insights and Recommendations Report — Version 1.0**

**Prepared By:** Benedict V. Policarpio

**November 27, 2026**

**END OF DOCUMENT**
