# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Search Sites

Primary (UK job market):
- **linkedin.com/jobs** - via the `linkedin-search` CLI tool (country-agnostic, works out of the box; personal use only per LinkedIn's ToS - keep volume low)
- **freehire.dev** - via the `freehire-search` CLI tool (tech/security roles, multi-market via `--country`/`--region` flags)

Not yet wired up as CLI tools (site: search via WebSearch until a dedicated portal skill is generated with `/add-portal`):
- **indeed.co.uk**
- **totaljobs.com**
- **jobserve.com**
- **cv-library.co.uk**
- **reed.co.uk**
- **cybersecurityjobsite.com**
- **Google for Jobs** - use general WebSearch rather than a `site:` filter (it's an aggregator, not a single domain)

The four Danish portal skills shipped with this framework (Jobbank, Jobdanmark, Jobindex, Jobnet) are not relevant to a UK search and can be ignored. Run `/add-portal` against any of the UK sites above (start with Indeed UK, Reed, or CyberSecurityJobsite - the highest-signal ones for this profile) to generate a proper CLI skill for it; until then, `/scrape` covers those sites via WebSearch `site:` queries.

## Query Categories

Queries are grouped by priority. Each query should be combined with location terms (e.g. "Gloucester", "Gloucestershire", "Remote UK") where the site supports it.

### Priority 1: Core Cyber Security roles

These match direct, current experience.

```
site:linkedin.com/jobs "Cyber Security Consultant" United Kingdom
site:linkedin.com/jobs "Cyber Security Analyst" United Kingdom
"Cyber Security Consultant" Gloucester OR Gloucestershire OR Remote UK
"Cyber Security Analyst" Gloucester OR Gloucestershire OR Remote UK
```

### Priority 2: GRC / Risk / Compliance roles

These match domain expertise (ISO27001, PCI, NIST CSF, risk assessment).

```
"Information Security Analyst" Gloucester OR Gloucestershire OR Remote UK
"Cyber Risk Consultant" United Kingdom
site:linkedin.com/jobs "GRC Analyst" United Kingdom
```

### Priority 3: Adjacent technical roles

Roles that build on the same skill set from a different angle.

```
"Vulnerability Manager" United Kingdom
"Threat Intelligence Analyst" United Kingdom
"SOC Analyst" Gloucester OR Gloucestershire OR Remote UK
```

### Priority 4: Broader / wider net

Suggested based on the profile's GRC + incident response + advisory background - consider enabling these too:

```
"Penetration Tester" United Kingdom
"Security Consultant" Gloucester OR Gloucestershire OR Remote UK
"IT Security Manager" United Kingdom
```

## Location Filter

When evaluating results, verify the job location is within reasonable commute distance from Gloucester, or is remote/hybrid:
- **Ideal:** Gloucester and Gloucestershire (commutable); fully remote (UK-wide)
- **Acceptable:** Hybrid roles anywhere in the UK; occasional-office roles within ~1hr of Gloucester (e.g. Bristol, Cheltenham, Swindon, Worcester)
- **Too far / excluded:** Fully on-site-only roles outside commuting distance of Gloucester (deal-breaker - candidate will not accept fully on-site-only roles regardless of location), and any role requiring relocation

## Salary Filter

Flag postings with a stated base salary below £50,000 as not meeting the candidate's floor. If salary is unstated, include the posting but note salary as unknown rather than assuming it passes.

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
