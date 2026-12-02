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
| National Vulnerability Database (NVD) | https://nvd.nist.gov/developers/vulnerabilities | API Key | one vulnerability (CVE) | `markdowns/01_nvd_acquisition_cleaning.Rmd` |
| Known Exploited Vulnerabilities (KEV) Catalog | https://www.cisa.gov/known-exploited-vulnerabilities-catalog | Web Scraping | one vulnerability (CVE) that CISA has confirmed is being actively exploited |`markdowns/01_cisa_kev_scraping_cleaning.Rmd` |
| Exploit Prediction Scoring System (EPSS) | https://www.first.org/epss/data | API Key | [ ] | `markdowns/01_epss_acquisition_cleaning.Rmd` |
| Microsoft Security Update Guide | https://msrc.microsoft.com/update-guide/en-us/ | LLM Extraction | [ ] | `markdowns/01_msrc_extraction_cleaning.Rmd` |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | [ ] |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | [ ] |
| 3. Merge | `markdowns/03_merge.Rmd` | [ ] |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | [ ] |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.x.x]. Packages: [list them, or point to the setup chunk that installs them].
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `[KEY_NAME]=`
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/[name].csv`
- One row is: [ ]
- Rows and columns: [ ]

| Column | Type | Description | Source |
|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] |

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
