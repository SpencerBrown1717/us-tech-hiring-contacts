# US hiring contacts for SWE / FDE / AI Eng / ML Eng job search (growing daily, latest Dec 8, 2026)

4,800 people so far (Dec 3, 4, 5, 6, 7 and 8: 800 each; a new batch of 800 with zero overlap is added each day through Dec 10, files are named by date): heads of HR, heads of talent / recruiting leaders, and engineering managers or directors (the people who hire SWE, forward deployed, AI and ML engineers) at 250+ US firms.

## Running total
| Day | Rows | HR/Talent | Engineering | H-1B Strong / Moderate / Some | email_verified | pattern-inferred guess | third-party unverified | firm main line |
|---|---|---|---|---|---|---|---|---|
| 2026-12-03 | 800 | 459 | 341 | 206 / 524 / 70 | 23 | 636 | 79 | 737 |
| 2026-12-04 | 800 | 460 | 340 | 340 / 376 / 84 | 30 | 581 | 76 | 743 |
| 2026-12-05 | 800 | 460 | 340 | 375 / 361 / 64 | 24 | 578 | 74 | 747 |
| 2026-12-06 | 800 | 460 | 340 | 323 / 436 / 41 | 7 | 593 | 73 | 752 |
| 2026-12-07 | 800 | 460 | 340 | 41 / 725 / 34 | 24 | 660 | 95 | 744 |
| 2026-12-08 | 800 | 460 | 340 | 26 / 499 / 275 | 28 | 665 | 84 | 758 |
| Total | 4,800 | | | | | | | |

No row appears twice (checked by LinkedIn URL and by name + firm). phone_direct is empty on every row.

## Columns
- name, title, firm, role_type (HR/Talent or Engineering hiring manager), location
- linkedin: the person's public LinkedIn profile URL
- email_verified (+ email_verified_source_url): address printed in a first-party public source (the person's own LinkedIn posts, firm site, SEC filing, GitHub, university page). 
- email_pattern_inferred (+ email_pattern_used, email_pattern_rate_est_pct_and_source): a GUESS, not verified. First/last name + the firm's usual email pattern + firm domain. The hit rate is the firm's estimate from contact-data sites, not measured here. Filled only when that estimate is 60%+.
- email_third_party_unverified (+ source URL): address listed by a contact-data or people-search site. Unverified, can be the wrong person.
- phone_direct: empty on every row. No direct dial for these people was found published.
- phone_firm_mainline (+ source URL): the firm's published main number. It reaches the firm, not the person.
- employer_type: Tech / tech-led, or Non-tech employer (a bank, retailer, manufacturer, etc. hiring tech staff). Non-tech employers are tagged, not removed.
- h1b_sponsorship_evidence: firm-level, from the US Department of Labor LCA disclosure data (FY2026 Q3, https://www.dol.gov/agencies/eta/foreign-labor/performance). Strong = 100+ certified H-1B positions with software / ML / AI / data titles, Moderate = 20-99, Some = under 20.
- h1b_fy2026q3_certified_software_ml_data_positions: the count behind that label.

## What this is and is not
- The H-1B column is about the firm. It shows the firm filed and got certified H-1B labor applications for these job types. It does not say this person will sponsor, or that a given opening sponsors. Only one DOL quarter was used, so smaller sponsors are understated.
- Name, title and location come from the public LinkedIn profile as indexed on the file's date. Titles can be out of date. Rows were kept only when the headline names the firm as a current employer and the location is in the US. Not hand-checked row by row.
- Repaired after QA review the same day: credentials and tags stripped from names, retired/former and initial-only rows dropped, executive-search and non-engineering recruiter rows dropped.
- Large staffing and outsourcing firms were left out on purpose.
- No outreach has been sent to anyone on this list.

If you are on this list and want off, open an issue on this repo and the row will be removed.
