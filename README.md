# US hiring contacts for SWE / FDE / AI Eng / ML Eng job search (Dec 3, 2026)

800 people (day 1; a new batch of 800 is added each day, files are named by date): heads of HR, heads of talent / recruiting leaders, and engineering managers or directors (the people who hire SWE, forward deployed, AI and ML engineers) at 200+ US firms.

## Columns
- name, title, firm, role_type (HR/Talent or Engineering hiring manager), location
- linkedin: the person's public LinkedIn profile URL
- email_verified (+ email_verified_source_url): address printed in a first-party public source (the person's own LinkedIn posts, firm site, SEC filing, GitHub, university page). 23 rows.
- email_pattern_inferred (+ email_pattern_used, email_pattern_rate_est_pct_and_source): a GUESS, not verified. First/last name + the firm's usual email pattern + firm domain. The hit rate is the firm's estimate from contact-data sites, not measured here. Filled only when that estimate is 60%+.
- email_third_party_unverified (+ source URL): address listed by a contact-data or people-search site. Unverified, can be the wrong person.
- phone_direct: empty on every row. No direct dial for these people was found published.
- phone_firm_mainline (+ source URL): the firm's published main number. It reaches the firm, not the person.
- employer_type: Tech / tech-led, or Non-tech employer (a bank, retailer, manufacturer, etc. hiring tech staff). Non-tech employers are tagged, not removed.
- h1b_sponsorship_evidence: firm-level, from the US Department of Labor LCA disclosure data (FY2026 Q3, https://www.dol.gov/agencies/eta/foreign-labor/performance). Strong = 100+ certified H-1B positions with software / ML / AI / data titles, Moderate = 20-99, Some = under 20.
- h1b_fy2026q3_certified_software_ml_data_positions: the count behind that label.

## What this is and is not
- The H-1B column is about the firm. It shows the firm filed and got certified H-1B labor applications for these job types. It does not say this person will sponsor, or that a given opening sponsors. Only one DOL quarter was used, so smaller sponsors are understated.
- Name, title and location come from the public LinkedIn profile as indexed on Dec 3, 2026. Titles can be out of date. Rows were kept only when the headline names the firm as a current employer and the location is in the US. Not hand-checked row by row.
- Repaired after QA review the same day: credentials and tags stripped from names, retired/former and initial-only rows dropped, executive-search and non-engineering recruiter rows dropped.
- Large staffing and outsourcing firms were left out on purpose.
- No outreach has been sent to anyone on this list.

If you are on this list and want off, open an issue on this repo and the row will be removed.
