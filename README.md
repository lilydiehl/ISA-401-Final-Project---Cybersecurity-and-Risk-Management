# Cybersecurity and Risk Management

ISA 401 Final Project, Fall 2026, Team 11, Section A and B

<!--
How to use this template (delete this comment block once your team is set up):

1. One teammate clicks "Use this template" > "Create a new repository" on GitHub.
   Owner: that teammate. Name: something descriptive (for example, ohio-housing-affordability).
   Visibility: Public.
2. That teammate opens Settings > Collaborators and adds every other team member.
3. Every team member clones the new repository in GitHub Desktop (File > Clone repository)
   to M:\isa401\ and opens project.Rproj in RStudio.
4. Replace every [bracketed] placeholder below. Keep the headings: they follow the
   Project page on Canvas, and this README is the index of your final submission.

Never commit API keys. Keep them in a .Renviron file in this folder (already in .gitignore).
-->

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public) | [link] |
| Recorded technical presentation (YouTube, unlisted) | [link] |
| This repository | https://github.com/lilydiehl/ISA-401-Final-Project---Cybersecurity-and-Risk-Management.git |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Lily Diehl | [for example: the API pulls and the merge] | [https://USERNAME.github.io/portfolio/#...] |
| Savannah Grubbs | [ ] | [ ] |
| Megan Watson | [ ] | [ ] |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

When security teams can only fix a fraction of their vulnerabilities, does adding actual exploitation (CISA KEV) and predicted exploitation (EPSS) to CVSS severity scores change which ones get fixed first, and does a severity-only approach miss real risk?

Teams face far more vulnerabilities than they can patch, and most still rank by CVSS even though few vulnerabilities are ever exploited. Putting effort in the wrong place leaves attackers' actual targets open.

No single dataset answers this. We build our own by joining four sources on CVE ID: NVD severity scores (API), the CISA KEV catalog (web scraped), EPSS predictions (API), and Microsoft Security Update Guide details extracted with an LLM. Together they let us simulate 10%, 20%, and 30% patching budgets and compare what each method catches or misses.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|

| National Vulnerability Database (NVD) | https://nvd.nist.gov/developers/vulnerabilities | API access | One vulnerability identified by its CVE ID | `markdowns/01_nvd_acquisition_cleaning.Rmd` |
| Known Exploited Vulnerabilities (KEV) Catalog | https://www.cisa.gov/known-exploited-vulnerabilities-catalog | Web scraping | One CVE included in the Known Exploited Vulnerabilities catalog | `markdowns/01_cisa_kev_scraping_cleaning.Rmd` |
| Exploit Prediction Scoring System (EPSS) | https://www.first.org/epss/data | Public API and official daily CSV download | One unique CVE with its predicted exploitation probability, percentile, and snapshot date | `markdowns/01_epss_acquisition_cleaning.Rmd` |
| Microsoft Security Update Guide (MSRC) | https://msrc.microsoft.com/update-guide/en-us/ | Structured LLM extraction | One CVE advisory with extracted vulnerability and remediation information | `markdowns/01_msrc_extraction_cleaning.Rmd` |


## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire and clean NVD | `markdowns/01_nvd_acquisition_cleaning.Rmd` | Collects vulnerability information and CVSS severity scores. |
| 2. Acquire and clean CISA KEV | `markdowns/01_cisa_kev_scraping_cleaning.Rmd` | Collects and cleans documented exploitation information. |
| 3. Acquire and clean EPSS | `markdowns/01_epss_acquisition_cleaning.Rmd` | Collects, cleans, and validates predicted exploitation probabilities and percentiles. |
| 4. Extract and clean MSRC | `markdowns/01_msrc_extraction_cleaning.Rmd` | Processes Microsoft advisory data and structured LLM extraction results. |
| 5. Merge | `markdowns/03_merge.Rmd` | Integrates vulnerability datasets using CVE identifiers. |
| 6. Validate and summarize | `markdowns/04_validate.Rmd` | Evaluates merged data quality, source coverage, missing values, and descriptive statistics. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.x.x]. Packages: [list them, or point to the setup chunk that installs them].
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
| `epss_score` | Numeric | Predicted probability of exploitation within 30 days | EPSS |
| `epss_percentile` | Numeric | Relative exploitation probability percentile | EPSS |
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
| `kev_known_ransomware` | Logical | Indicator of reported ransomware association | CISA KEV |
| `kev_primary_cwe` | Character | Primary weakness identifier selected during processing | CISA KEV |
| `kev_cve_year` | Numeric | Year contained in the CVE identifier | CISA KEV |
| `kev_year_added` | Numeric | Year added to the KEV catalog | CISA KEV |
| `in_kev` | Logical | TRUE if the CVE appears in the CISA KEV catalog; FALSE otherwise | Derived from CISA KEV |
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

[Missing values, inconsistent formats, duplicate records, mismatched keys: what you found and what you did.]

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| [ ] | [ ] | [ ] |

## Limitations

[Assumptions, gaps in the data, and what the dataset cannot answer.]
