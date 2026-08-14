# COVID-19 Clinical Trial Results-Reporting Compliance Analysis

*A portfolio case study demonstrating regulatory research, data quality investigation, analytical validation, and evidence-based recommendations using public clinical trial registry data.*

---

## 1. Overview

This project investigates **results-reporting compliance among completed COVID-19 clinical trials** using a public extract of ClinicalTrials.gov registration data.

The analysis was designed as a realistic analytical case study: starting from a raw public dataset, the workflow defines a regulatory compliance rule, assesses and cleans the source data, validates the resulting classifications, analyzes reporting patterns, and translates the findings into a proposed process/system intervention.

The project demonstrates an end-to-end analytical workflow combining:

* Data acquisition and exploratory analysis
* Data quality assessment and remediation
* Regulatory rule definition
* Data transformation and classification
* Independent cross-validation
* Segmentation and statistical comparison
* Evidence-based interpretation
* Stakeholder-oriented reporting
* Methodology and decision documentation

The project is independently constructed for portfolio purposes and **does not represent proprietary client work or an official assessment of ClinicalTrials.gov compliance**.

---

## 2. Business / Research Question

The central question was:

> **To what extent are completed COVID-19 clinical trials meeting the applicable results-reporting deadline, and what analytical findings could inform a process or system intervention?**

The analysis was designed around a practical stakeholder scenario in which a Regulatory Affairs or Trial Reporting team wants to understand the scale of a reporting gap and determine how it could be monitored systematically rather than discovered retrospectively.

---

## 3. Dataset

The analysis uses a public extract of COVID-19 clinical trial registrations from **ClinicalTrials.gov**, obtained through Kaggle.

### Dataset scope

* **5,783** registered COVID-19 trials in the source extract
* **27** source columns
* **1,025** trials with `Status = Completed` included in the compliance analysis

The working analysis retained the fields necessary to assess reporting compliance and investigate potential differences between study groups, while preserving the original source structure for traceability.

### Key fields used

* Study status
* Study results availability
* Study phase
* Enrollment
* Funding organization
* Study type
* Start date
* Primary completion date
* Completion date
* Results first posted date
* Last update posted date

---

## 4. Analytical Methodology

### 4.1 Data Preparation

The source data contained heterogeneous date representations and required validation before analysis.

The workflow included:

1. Initial structural and exploratory assessment of the source dataset
2. Selection of analysis-relevant fields while preserving the original source structure
3. Standardization of heterogeneous date formats
4. Validation of date relationships and internal consistency
5. Identification and investigation of malformed records
6. Rebuilding the working dataset from a verified clean import where necessary
7. Creation of derived fields required for compliance classification

A key principle throughout the preparation stage was to **avoid silently correcting ambiguous or problematic records**. Data-quality issues were investigated, documented, and resolved using the least assumption-dependent approach available.

---

## 5. Compliance Definition

The analysis applies a rule based on the FDAAA 801 results-reporting framework applicable to the period represented by the dataset.

The compliance reference point is the **Primary Completion Date**, rather than the more general Completion Date.

For completed trials:

| Classification                   | Rule                                                       |
| -------------------------------- | ---------------------------------------------------------- |
| **Compliant**                    | Results First Posted ≤ Primary Completion Date + 12 months |
| **Non-compliant — late**         | Results posted after the 12-month deadline                 |
| **Non-compliant — not reported** | No results posted                                          |
| **Unable to assess**             | Primary Completion Date unavailable                        |

The classification rule was defined **before the final compliance calculation** to avoid changing the methodology based on observed results.

Only trials with `Status = Completed` were included in the final compliance assessment.

---

## 6. Data Validation

The calculated compliance classifications were independently cross-validated against the ClinicalTrials.gov **Study Results** field.

This field provides an independent indication of whether results exist and was not derived from the date-based compliance calculation.

The two approaches matched:

* **33 trials** classified as having reported results
* **992 trials** classified as having no reported results

This independent agreement provided evidence that the compliance classification logic had been implemented consistently.

Additional validation included checking:

* Date ordering
* Missing reference dates
* Dataset structure
* Record integrity
* Plausibility of extreme enrollment values
* Consistency of derived classifications

---

## 7. Key Findings

### Overall reporting

Among **1,025 completed trials**:

* **30 (2.9%)** reported results within the defined 12-month compliance window
* **3 (0.3%)** reported results, but after the deadline
* **992 (96.8%)** had no results posted in the registry
* No completed trials lacked a usable Primary Completion Date

Overall, only **33 completed trials (3.2%)** had results posted to the registry.

### Industry involvement

Trials with industry involvement showed a higher reporting rate:

| Group                 |    Results reported |      No results |
| --------------------- | ------------------: | --------------: |
| Industry involved     |  9 / 144 (**6.3%**) | 135 (**93.8%**) |
| Industry not involved | 24 / 881 (**2.7%**) | 857 (**97.3%**) |

The direction of this difference remained similar when reporting was assessed without applying the 12-month deadline, providing a robustness check against the specific compliance-window definition.

Because the industry-involved group contains only 144 trials, the difference is interpreted as a **directional finding rather than a precise population estimate**.

---

## 8. Stakeholder Recommendation

The analysis translates the reporting gap into a proposed monitoring intervention:

> **Automatically flag completed trials that have not posted results within a defined monitoring period and route the exception to the appropriate Regulatory Affairs team.**

The stakeholder memo proposes:

* Automated monitoring of completed trials
* An exception flag for trials approaching or exceeding the reporting threshold
* A standing KPI for reporting compliance and reporting lag
* Initial prioritization of industry-sponsored trials as a potential pilot population
* Validation of the proposed operational threshold with Regulatory Affairs before implementation

The proposed threshold in the stakeholder memo is a **process recommendation rather than a claim that 90 days is itself the applicable regulatory deadline**.

---

## 9. Analytical Deliverables

### Stakeholder Findings Memo

**`Reporting Compliance Stakeholder memo.pdf`**

A one-page, business-facing summary designed for a Regulatory Affairs Lead or product/system owner.

It presents:

* Headline finding
* Business significance
* Recommended intervention
* Key caveats
* Source information

### Methodology & Key Decisions

**`Methodology and key decisions.pdf`**

A detailed analytical record documenting:

* Dataset and analytical objective
* Data preparation
* Data-quality issues
* Compliance definition
* Validation methodology
* Segmentation analysis
* Analytical decisions
* Assumptions
* Limitations

The document is intended to provide an auditable explanation of how the final findings were produced.

### Working Dataset

**`dataset_finished.xlsx`**

Contains:

* Exploratory analysis
* Pivot tables
* Compliance classifications
* Industry-involvement analysis
* Results-availability analysis
* Finalized analytical dataset

---

## 10. Key Analytical Decisions

Several methodological decisions were documented explicitly rather than left implicit in the analysis.

Examples include:

### Primary Completion Date vs. Completion Date

**Primary Completion Date** was selected because it corresponds to the regulatory reporting framework being evaluated.

### Completed trials only

Trials that had not yet completed were excluded because reporting compliance cannot meaningfully be assessed against a completed-trial reporting obligation while the study remains ongoing.

### Missing Primary Completion Date

Trials with missing reference dates were assigned an **Unable to assess** category rather than automatically treating them as non-compliant.

This avoids converting missing evidence into a negative compliance finding.

### Multi-value funding categories

Funding information was reduced to an `Industry_Involved` indicator for the segmentation analysis because the detailed funding combinations were not sufficiently actionable for the stakeholder-level question.

### Malformed records

Three malformed records identified during the initial import were not manually patched. Structural validation of the original CSV showed that the source itself was well formed, indicating that the issue originated during import.

The working dataset was therefore rebuilt from a verified clean import.

This approach was selected because manually patching records would have introduced assumptions into the data and could not guarantee that other import-related corruption had not occurred.

---

## 11. Limitations

The findings should be interpreted within the scope of the available registry data.

* The analysis measures **registry-based results reporting**, not whether findings were published elsewhere.
* Some date values have month-level rather than day-level precision.
* The industry-involvement comparison is based on a relatively small industry-involved subgroup.
* The dataset is a public extract and may not represent the complete current ClinicalTrials.gov database.
* The analysis evaluates the regulatory framework applicable to the period represented by the dataset; subsequent regulatory changes are outside the scope of this case study.
* The proposed monitoring threshold is a process recommendation and should be validated by the responsible Regulatory Affairs function before implementation.

---

## 12. Project Workflow

The complete analytical workflow can be summarized as:

```text
Public ClinicalTrials.gov Data
            ↓
     Data Exploration
            ↓
   Structural Validation
            ↓
     Data Preparation
            ↓
 Regulatory Rule Definition
            ↓
 Compliance Classification
            ↓
 Independent Cross-Validation
            ↓
   Segmentation & Analysis
            ↓
      Key Findings
            ↓
 Stakeholder Recommendation
            ↓
   Methodology & Decision Log
```

The project therefore demonstrates not only the ability to calculate an analytical result, but also the process of determining whether the underlying data and methodology are sufficiently reliable to support that result.

---

## 13. Tools & Skills Demonstrated

**Data Analysis**

* Excel
* Exploratory data analysis
* Data cleaning
* Data validation
* Pivot tables
* Data transformation

**Analytical Methods**

* Regulatory rule interpretation
* Classification logic
* Cross-validation
* Segmentation analysis
* Comparative analysis
* Robustness checking
* Assumption and limitation assessment

**Research & Reporting**

* Evidence-based research
* Analytical writing
* Stakeholder reporting
* Methodology documentation
* Decision logging
* Translating analytical findings into process recommendations

---

## 14. Repository Contents

| File                                        | Description                                                      |
| ------------------------------------------- | ---------------------------------------------------------------- |
| `dataset_finished.xlsx`                     | Final analytical dataset and exploratory/validation pivot tables |
| `Reporting Compliance Stakeholder memo.pdf` | One-page stakeholder findings and recommendation                 |
| `Methodology and key decisions.pdf`         | Detailed methodology, validation, decisions and limitations      |
| `README.md`                                 | Project overview and analytical workflow                         |

---

## 15. Source

The underlying data originates from a public extract of **ClinicalTrials.gov** COVID-19 trial registrations obtained through Kaggle.

This project is an independently constructed portfolio case study. It does not contain proprietary data and does not represent work performed for ClinicalTrials.gov, a regulatory authority, or another external organization.

---

**Author:** David Mullor Tomas
[LinkedIn](#) · [GitHub](https://github.com/Estaruncix)
