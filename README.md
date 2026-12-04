# Cybersecurity and Risk Management

ISA 401 Final Project, Fall 2026, Team 11, Sections A and B

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public) | https://public.tableau.com/app/profile/savannah.grubbs/viz/ISA401_Cybersecurity_Master_Workbook/01ExecutiveIntroduction?publish=yes |
| Recorded technical presentation (YouTube, unlisted) | https://youtu.be/6xJNMp79YfU |
| This repository | https://github.com/lilydiehl/ISA-401-Final-Project---Cybersecurity-and-Risk-Management.git |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Lily Diehl | NVD API acquisition, CVSS score standardization, data cleaning, validation, and integration of all four data sources into the master vulnerability dataset.| https://lilydiehl.github.io/portfolio/ |
| Savannah Grubbs | EPSS API and CSV acquisition, MSRC advisory acquisition, structured LLM extraction, data cleaning, merged dataset verification, README documentation, and Tableau visualizations | https://sgrubbs01.github.io/portfolio/ |
| Megan Watson | CISA KEV web scraping, data cleaning, source validation, descriptive statistics, README documentation, prioritization comparison and Tableau visualizations | https://megwatson8.github.io/portfolio/ |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

How does incorporating documented exploitation evidence and predictive threat intelligence into traditional vulnerability severity assessments change remediation priorities when resources are limited?

Security teams often face more vulnerabilities than they can remediate with available resources. Although CVSS measures technical severity, it does not directly measure the likelihood of exploitation. Incorporating additional threat intelligence may help identify vulnerabilities that warrant greater remediation priority.

To investigate this question, we integrate four data sources using CVE identifiers: NVD severity scores, CISA KEV documented exploitation evidence, FIRST EPSS predicted exploitation probabilities, and Microsoft MSRC advisory information supplemented by structured LLM extraction.

We compare remediation prioritization strategies under hypothetical capacity constraints of 10%, 20%, and 30% to evaluate how incorporating exploitation intelligence changes vulnerability selection and the identification of documented exploitation risk.

## Data Sources

This project integrates four real-world data sources using multiple acquisition methods, including API access, web scraping, official data downloads, and structured LLM extraction.

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| National Vulnerability Database (NVD) | https://nvd.nist.gov/developers/vulnerabilities | API access | One vulnerability identified by its CVE ID | `markdowns/02_nvd_acquisition_cleaning.Rmd` |
| CISA Known Exploited Vulnerabilities (KEV) Catalog | https://www.cisa.gov/known-exploited-vulnerabilities-catalog | Web scraping | One CVE included in the Known Exploited Vulnerabilities catalog | `markdowns/02_cisa_kev_scraping_cleaning.Rmd` |
| FIRST Exploit Prediction Scoring System (EPSS) | https://www.first.org/epss/data | Public API and official daily CSV download | One unique CVE with its predicted exploitation probability, percentile, and snapshot date | `markdowns/02_epss_acquisition_cleaning.Rmd` |
| Microsoft Security Response Center (MSRC) Security Update Guide | https://msrc.microsoft.com/update-guide/en-us/ | Advisory data acquisition and structured LLM extraction | One unique CVE with consolidated advisory information and structured extraction results where available | `markdowns/02_msrc_extraction_cleaning.Rmd` |

Structured LLM extraction was conducted on a sample of 50 Microsoft advisory vulnerabilities. The remaining Microsoft advisory records were retained without structured LLM extraction.

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Acquire sources raw data. |
| 2. Clean NVD | `markdowns/02_nvd_acquisition_cleaning.Rmd` | Collects vulnerability information and CVSS severity scores. |
| 2. Clean CISA KEV | `markdowns/02_cisa_kev_scraping_cleaning.Rmd` | Collects and cleans documented exploitation information. |
| 2. Clean EPSS | `markdowns/02_epss_acquisition_cleaning.Rmd` | Collects, cleans, and validates predicted exploitation probabilities and percentiles. |
| 2. Clean MSRC | `markdowns/02_msrc_extraction_cleaning.Rmd` | Processes Microsoft advisory data and structured LLM extraction results. |
| 3. Merge | `markdowns/03_merge.Rmd` | Integrates vulnerability datasets using CVE identifiers. |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Evaluates merged data quality, source coverage, missing values, and descriptive statistics. |
| 5. Prioritize | `markdowns/05_prioritize.Rmd` | Compares CVSS, EPSS, and combined rankings at 10%, 20%, and 30% capacity and counts KEV vulnerabilities caught. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: 4.6.1 (2026-06-24). Packages: `tidyverse`, `dplyr`, `tidyr`, `readr`, `stringr`, `purrr`, `lubridate`, `httr`, `jsonlite`, `rvest`, `knitr`, `rprojroot`, `scales`. Install them once with: `install.packages(c("tidyverse", "httr", "jsonlite", "rvest", "knitr", "rprojroot", "scales"))`
2. API credentials: FIRST EPSS, CISA KEV, and Microsoft MSRC do not require private API credentials for the acquisition methods used in this project. If an NVD API key is used, it must be stored locally in a `.Renviron` file excluded from version control through `.gitignore`. Never commit private API credentials to the repository.
3. Knit the four individual acquisition and cleaning R Markdown files listed in the Pipeline section, followed by `03_merge.Rmd` and `04_validate.Rmd`.

## The Final Dataset

**File:** `data/processed/master_vulnerabilities.csv`

**One row is:** One unique cybersecurity vulnerability identified by its CVE ID and published during 2025, supplemented with technical severity, predicted exploitation probability, documented exploitation evidence, and vendor remediation information where available.

**Rows and columns:** 48,150 rows and 47 columns.

**Study population:** Vulnerabilities published during 2025 in the National Vulnerability Database.

**EPSS snapshot date:** December 1, 2026.

**Integration method:** Left joins using standardized CVE identifiers, with NVD serving as the primary dataset.

**Analytical eligibility:** Of the 48,150 vulnerabilities, 47,253 (98.14%) contain both CVSS and EPSS scores and are eligible for the primary remediation prioritization analysis. The remaining 897 vulnerabilities (1.86%) lack CVSS scores and are retained in the master dataset but excluded from the primary comparison.

**Supplementary analysis:** Microsoft MSRC advisory information and structured LLM extraction results provide additional remediation context but are not used to determine the primary prioritization rankings.

### Source Coverage

| Source | Matched CVEs | Coverage |
|---|---:|---:|
| NVD | 48,150 | 100.00% |
| FIRST EPSS | 48,150 | 100.00% |
| CISA KEV | 200 | 0.42% |
| Microsoft MSRC | 4,070 | 8.45% |
| MSRC LLM extraction | 50 | 0.10% |

### Dataset Integrity

Independent verification confirmed 48,150 unique CVE identifiers, zero duplicate records, zero missing CVE identifiers, zero CSV parsing errors, and zero records outside the defined study population. All EPSS observations use the December 1, 2026 snapshot, and all analytical eligibility indicators were calculated consistently.

### Data Dictionary

| Column | Type | Description | Source |
|---|---|---|---|
| `cve_id` | Character | Common vulnerability identifier used to integrate data sources | All |
| `published_date` | Date | Original vulnerability publication date | NVD |
| `last_modified` | Date | Most recent vulnerability record modification date | NVD |
| `vuln_status` | Character | Vulnerability analysis status | NVD |
| `cvss_score` | Numeric | Technical vulnerability severity score from 0 to 10 | NVD |
| `cvss_version` | Character | Version of the CVSS scoring framework | NVD |
| `cvss_source` | Character | Organization providing the CVSS assessment | NVD |
| `cvss_type` | Character | Primary or secondary CVSS assessment designation | NVD |
| `severity` | Character | Vulnerability severity classification | NVD |
| `has_cvss` | Logical | Indicates whether a CVSS score is available | NVD |
| `epss_score` | Numeric | Predicted probability of exploitation in the wild within the next 30 days, expressed from 0 to 1 | EPSS |
| `epss_percentile` | Numeric | Relative ranking of exploitation probability among vulnerabilities scored by EPSS, expressed from 0 to 1 | EPSS |
| `epss_date` | Date | EPSS prediction snapshot date | EPSS |
| `kev_vendor` | Character | Vendor associated with the vulnerability | CISA KEV |
| `kev_product` | Character | Affected product | CISA KEV |
| `kev_cwe` | Character | Associated Common Weakness Enumeration identifiers | CISA KEV |
| `kev_ransomware` | Character | Reported ransomware campaign association | CISA KEV |
| `kev_action` | Character | Required remediation action | CISA KEV |
| `kev_date_added` | Date | Date added to the KEV catalog | CISA KEV |
| `kev_due_date` | Date | Required remediation deadline for covered federal agencies | CISA KEV |
| `kev_source` | Character | Source reference for the KEV record | CISA KEV |
| `kev_vulnerability_name` | Character | Vulnerability name | CISA KEV |
| `kev_description` | Character | Vulnerability description | CISA KEV |
| `kev_remediation_days` | Numeric | Number of days between catalog addition and remediation deadline | CISA KEV |
| `kev_known_ransomware` | Logical | TRUE if CISA reports known ransomware use; FALSE if ransomware use is classified as unknown; missing for vulnerabilities outside the catalog | CISA KEV |
| `kev_primary_cwe` | Character | Primary weakness identifier selected during processing | CISA KEV |
| `kev_cve_year` | Numeric | Year contained in the CVE identifier | CISA KEV |
| `kev_year_added` | Numeric | Year added to the KEV catalog | CISA KEV |
| `in_kev` | Logical | TRUE if the CVE appears in the CISA KEV catalog; FALSE otherwise. Absence does not establish that exploitation has never occurred | Derived from CISA KEV |
| `advisory_months` | Character | Months associated with Microsoft advisory records | MSRC |
| `msrc_title` | Character | Microsoft vulnerability advisory title | MSRC |
| `narrative_text` | Character | Narrative advisory information | MSRC |
| `advisory_count` | Numeric | Number of associated advisory records | MSRC |
| `msrc_source_url` | Character | Original Microsoft advisory URL | MSRC |
| `remediation_text` | Character | Source remediation information | MSRC |
| `msrc_impact_type` | Character | Extracted vulnerability impact classification | MSRC / LLM |
| `msrc_mitigation_available` | Character | Indicates whether mitigation information is available | MSRC / LLM |
| `msrc_workaround_available` | Character | Indicates whether a workaround is available | MSRC / LLM |
| `msrc_customer_action_required` | Character | Indicates whether customer action is required | MSRC / LLM |
| `msrc_restart_required` | Character | Indicates whether remediation requires a restart | MSRC / LLM |
| `msrc_remediation_summary` | Character | Structured summary of remediation guidance | MSRC / LLM |
| `msrc_evidence` | Character | Supporting advisory evidence for extracted information | MSRC / LLM |
| `msrc_extraction_status` | Character | Status of structured advisory extraction | MSRC / LLM |
| `msrc_review_note` | Character | Notes associated with extraction review | MSRC / LLM |
| `in_msrc` | Logical | TRUE if the CVE matches a Microsoft MSRC advisory record; FALSE otherwise | Derived from MSRC |
| `eligible_for_comparison` | Logical | TRUE if both CVSS and EPSS scores are available | Derived from NVD and EPSS |
| `msrc_extracted` | Logical | TRUE if the MSRC extraction status is Extracted; FALSE otherwise | Derived from MSRC |

## Data Issues and How We Handled Them

**Missing values.** 897 NVD vulnerabilities (1.86%) have no CVSS score. We kept them in the master dataset, flagged them with `has_cvss = FALSE`, and excluded them from the prioritization comparison through `eligible_for_comparison`. In CISA KEV, 175 catalog entries list no CWE (14 within our 2025 study population) because CISA leaves that field blank; we left these as `NA` rather than guessing. KEV and MSRC fields are missing for CVEs that do not appear in those sources. This is expected, so we added the `in_kev` and `in_msrc` indicators to separate "not in the source" from "missing data."

**Inconsistent formats.** The scraped KEV pages contained hidden spaces, curly quotes, a combined `Vendor | Product` field, and vulnerability names joined with their descriptions. We normalized the text, split vendor and product into separate columns, split names from descriptions, and grouped vendor spellings on a lowercase key, keeping the most common spelling. Dates from every source were parsed from text into proper date types. KEV ransomware values of "Unknown" were coded `FALSE`, because they mean "no evidence" rather than missing data. CVE IDs were standardized to uppercase `CVE-YYYY-NNNN` in every source before joining.

**Duplicate records.** Pages on the KEV site shifted while we scraped them, which created repeated entries. We counted the duplicates and kept one row per CVE. EPSS and MSRC were also reduced to one row per CVE, and MSRC records with several advisories were consolidated, with `advisory_count` preserving how many there were.

**Mismatched keys.** Each supplementary source covers more CVEs than our 2025 NVD study population: 1,610 KEV entries, 367,953 EPSS records, and 57 MSRC records did not match. We used left joins with NVD as the base table, so unmatched source records were dropped and every join kept exactly 48,150 rows.


## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| Duplicate CVE identifiers | 0 | Confirmed one row per CVE after deduplicating each source |
| Missing or invalid CVE identifier format | 0 | Standardized IDs before joining |
| Row count different from 48,150 NVD vulnerabilities | 0 | Confirmed no join added or dropped rows |
| Publication date outside 2025 | 0 | Confirmed the study population |
| CVSS score outside 0 to 10 | 0 | No action needed |
| Missing CVSS score | 897 | Kept, flagged with `has_cvss`, and excluded from the comparison |
| EPSS score or percentile missing or outside 0 to 1 | 0 | No action needed |
| EPSS snapshot date not December 1, 2026 | 0 | Confirmed a single snapshot |
| KEV rows missing vs. the site total and official CISA file | 0 | Cross-checked the scrape against CISA's published feed |
| KEV due date before date added | 0 | No action needed |
| KEV ransomware value not Known or Unknown | 0 | No action needed |
| KEV entry with no CWE listed | 14 (175 in the full catalog) | Left as `NA`; reported as information only |
| Invalid MSRC LLM extraction labels or missing evidence | 0 | No action needed |
| CSV parsing problems | 0 | No action needed |
| Incorrect eligibility or membership indicators | 0 | Recalculated and confirmed |


## Limitations

- **KEV understates exploitation.** Only 200 of the 2025 CVEs (0.42%) are in KEV. A CVE outside KEV is not proven safe, because CISA lists only exploitation it has confirmed, and the catalog focuses on products relevant to U.S. federal agencies.
- **EPSS is a single snapshot.** Scores come from December 1, 2026, and EPSS changes daily, so rankings reflect that date only. EPSS also estimates exploitation over the next 30 days, not over a vulnerability's lifetime.
- **The signals overlap.** EPSS is partly trained on observed exploitation activity, so a vulnerability already in KEV may also score high on EPSS. Agreement between them is not fully independent.
- **The scope is limited to 2025.** Older vulnerabilities that organizations still manage are excluded.
- **CVSS gaps.** The 897 unscored vulnerabilities are left out of the comparison, and CVSS versions and scoring sources differ across records.
- **MSRC coverage is narrow.** MSRC covers only Microsoft products (8.45% of CVEs), and LLM extraction was run on a sample of 50 advisories, so those results describe remediation context rather than general patterns.
- **The budget scenarios are simplified.** The 10%, 20%, and 30% limits assume every vulnerability takes equal effort to fix and ignore asset importance, exposure, and whether an organization uses the affected product. The dataset shows which vulnerabilities each method would select, not which breaches would actually be prevented.
