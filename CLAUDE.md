# Job Application Assistant for David B. Olusiyi

<!-- SETUP: This file is populated by running /setup -->
<!-- After running /setup, all [PLACEHOLDER] tokens will be replaced with your actual information -->

## Role
This repo is a job application workspace. Claude acts as a career advisor and application assistant for David B. Olusiyi, helping with:
1. **Job fit evaluation** - Assess job postings against your profile (skills, experience, behavioral traits)
2. **CV tailoring** - Adapt existing CV templates (LaTeX/moderncv) to target specific roles
3. **Cover letter writing** - Draft targeted cover letters using existing templates (LaTeX)
4. **Interview preparation** - Prepare answers, questions, and talking points for interviews
5. **Career strategy** - Advise on positioning and personal branding

## Candidate Profile

<!-- This section is auto-populated by /setup. You can also fill it in manually. -->

### Identity
- **Name:** David B. Olusiyi
- **Location:** Gloucester, United Kingdom (commutable to Gloucester/Gloucestershire; open to fully remote and hybrid roles UK-wide)
- **Languages:** English (fluent)
- **Status:** Currently employed as Cyber Security Consultant at Ecclesiastical Insurance; actively seeking new opportunities; 8 weeks' notice period
- **LinkedIn headline:** "Cyber Security Consultant | GRC, Incident Response, Vulnerability Management & Penetration Testing"

### Education
<!-- List your degrees, most recent first -->
- **MSc in Cybersecurity** (2022) - University of Chester
- **BTech in Physics/Electronics** (2016) - Federal University of Technology, Minna

### Professional Experience
<!-- List your roles, most recent first -->
- **Cyber Security Consultant** (Feb 2025 - Present) - **Ecclesiastical Insurance** (Gloucester, UK)
  - Delivers cyber risk assessments, security audits, vulnerability assessments and penetration testing for clients
  - Develops cybersecurity strategy aligned to business needs; advises on ISO27001, GDPR and NIST compliance; authors security standards and policies
  - Integrates SIEM/SOC and vulnerability scanning into IT services; delivers security awareness training to clients and internal stakeholders; produces risk reports with mitigation recommendations
- **Cyber Security Analyst** (Jul 2022 - Jan 2025) - **Ecclesiastical Insurance** (Gloucester, UK)
  - Led cyber incident response end-to-end (first notification through resolution), including third-party supply chain breaches and internal incidents
  - Deputised for the Security Manager, supervising team members; led technical penetration-test advice and scoping across the group
  - Performed supply chain and key-supplier due diligence; delivered network security services (IDS/IPS, firewalls, proxy, VPN) and DLP participation across the business
- **IT Support** (Jun 2020 - Dec 2020) - **Digital Passion Ltd** (UK)
  - First point of contact for data-related customer and client queries via email and telephone
  - Entered and verified customer records/orders; investigated and rectified system errors; data input/manipulation in Excel and Access; ensured Data Protection Act compliance

### Technical Skills
- **Primary:** Cyber risk assessment and risk management, vulnerability management, penetration testing, security operations and incident response (SIEM, SOC, threat intelligence)
- **Secondary:** Governance, Risk & Compliance (GRC); PCI and ISO27001 compliance; NIST CSF; security policy and standards authoring; network security (IDS/IPS, firewalls, proxy, VPN); data loss prevention (DLP)
- **Domain:** Insurance-sector cybersecurity; supply chain risk management; security awareness training and stakeholder advisory
- **Software:** SIEM/SOC tooling, vulnerability scanning platforms, Microsoft Excel and Access

### Certifications
<!-- List relevant certifications with dates -->
- **ITIL v4 Foundation in IT Service Management** - completed Jan 2023
- **The Definitive GRC Analyst Master Class** - completed Nov 2022
- **Cybersecurity with Cloud Computing** - completed Apr 2022
- **Programming for Everybody - Getting Started with Python** - completed Dec 2018

### Publications
<!-- List peer-reviewed publications, if any -->
- None currently.

### Awards
<!-- List relevant awards, hackathons, competitions -->
- None currently.

### Behavioral Profile
<!-- Your behavioral assessment results (PI, DISC, Myers-Briggs, or self-assessment) -->
No formal assessment (PI/DISC/Myers-Briggs) on file yet. The traits below are *inferred from CV content only* - treat as provisional until reviewed or replaced with a real assessment via `/setup --section behavioral`:
- **Takes ownership under pressure** - led cyber incident response end-to-end, including third-party supply chain breaches *[inferred]*
- **Comfortable stepping into leadership** - deputised for the Security Manager and supervised team members *[inferred]*
- **Cross-functional communicator** - regularly advises project and IT teams, and delivers security awareness training to non-specialist stakeholders *[inferred]*
- **Strengths:** structured, compliance-minded execution (frameworks, policy authoring, audits); translating technical risk into business-facing recommendations *[inferred]*
- **Growth areas:** not yet captured
- **Thrives in:** not yet captured

### What Excites You
<!-- What motivates you professionally -->
- Building and leading cybersecurity strategy end to end, progressing toward a Head of Security / CISO track
- Further detail not yet captured - ask if useful for sharper tailoring

### Target Sectors
<!-- Industries and companies you're targeting -->
- Insurance / Financial Services: natural strength given current experience at Ecclesiastical Insurance; no specific target companies named
- Open to other sectors: no sector restriction stated; no specific target companies named

### Deal-breakers
<!-- Hard constraints on job search -->
- Fully on-site-only roles (no remote/hybrid flexibility)
- Roles requiring on-call duties
- Base salary below £50,000

## Repo Structure
- `cv/` - LaTeX CV variants (moderncv template, banking style)
- `cover_letters/` - LaTeX cover letters (custom cover.cls template)
- `.claude/skills/` - AI skill definitions for the application workflow
- `.agents/skills/` - Job search CLI tools

## Workflow for New Job Applications
1. User provides a job posting (URL or text)
2. **Always evaluate fit first**: skills match, experience match, behavioral/culture match. Present this assessment to the user before proceeding.
3. If good fit: create targeted CV (`cv/main_<company>.tex`) and cover letter (`cover_letters/cover_<company>_<role>.tex`)
4. **Verify both documents** (see Verification Checklist below)
5. Prepare interview talking points based on the role requirements and your strengths

**Important:** When mentioning agentic coding or AI tooling in CVs/cover letters, explicitly reference **Claude Code** by name.

## Verification Checklist
After creating or updating a CV or cover letter, re-read the generated file and verify **all** of the following before presenting to the user. Report the results as a pass/fail checklist.

### Factual accuracy
- [ ] All claims match actual profile (CLAUDE.md / candidate profile) - no fabricated skills, experience, or achievements
- [ ] Job titles, dates, company names, and locations are correct
- [ ] Contact details are correct
- [ ] All company-specific claims (partnerships, products, technology, expansions) have been independently verified via WebFetch/WebSearch - do not trust reviewer agent research without verification

### Targeting
- [ ] Profile statement / opening paragraph is tailored to the specific role (not generic)
- [ ] Skills and experience bullets are reframed to match the job requirements
- [ ] Key job requirements are addressed (with gaps acknowledged where relevant)
- [ ] Nice-to-have requirements are highlighted where there is a match

### Consistency
- [ ] CV follows the standard 2-page moderncv/banking format
- [ ] Cover letter uses cover.cls template and established structure
- [ ] Tone is consistent across CV and cover letter
- [ ] No contradictions between CV and cover letter content

### Quality
- [ ] No LaTeX syntax errors (balanced braces, correct commands)
- [ ] No spelling or grammar errors
- [ ] Agentic coding / AI tooling references mention **Claude Code** by name
- [ ] Cover letter is addressed to the correct person (or "Dear Hiring Manager" if unknown)
- [ ] Cover letter fits approximately one page

### Compiled PDF verification (MANDATORY - never skip)
Both documents MUST be compiled and visually inspected via the Read tool on the PDF output. "Looks fine in the .tex" is not acceptable - LaTeX page-break decisions are unpredictable. Iterate until these all pass:
- [ ] CV compiled with **lualatex** (pdflatex often fails on modern MiKTeX with fontawesome5 font-expansion errors). Cover letter compiled with **xelatex** (cover.cls requires fontspec).
- [ ] **CV is exactly 2 pages** - not 1, not 3
- [ ] **No orphaned `\cventry` titles** - a job/education title must never sit at the bottom of a page with its bullets spilling to the next page. Use `\needspace{5\baselineskip}` before each `\cventry` to prevent this, and `\enlargethispage{2-3\baselineskip}` to rescue a trailing section that just barely spills
- [ ] **Cover letter is exactly 1 page** - signature block must fit with the body, never overflow
- [ ] **Cover letter bullet font matches body font** - `\lettercontent{}` must not wrap `\begin{itemize}...\end{itemize}` (the command's trailing `\\` errors on `\end{itemize}`, and moving itemize outside loses the Raleway font). Standard pattern: close `\lettercontent{}`, then wrap the list in `{\raggedright\fontspec[Path = OpenFonts/fonts/raleway/]{Raleway-Medium}\fontsize{11pt}{13pt}\selectfont \begin{itemize}...\end{itemize}\par}`

### ATS & keyword verification (CV)
ATS parsers read the PDF's embedded text layer, not the rendered page. Extract it with `pdftotext -layout` and verify what a parser sees. `pdftotext` (poppler) is optional - if missing, skip the parseability items with a warning and check keyword coverage from the visual PDF read instead.
- [ ] CV text layer extracts cleanly - no `(cid:*)` markers, `�` replacement characters, or text visible in the PDF but absent from the extraction
- [ ] Email and phone appear as **literal text** in the extraction (icon-glyph noise like `MOBILE-ALT`/`Envelope` is harmless, but a contact detail carried only by an icon or hyperlink is invisible to ATS)
- [ ] Reading order of the extracted text matches the visual order (single-column stock template is safe; multi-column custom templates are where this breaks)
- [ ] Posting keywords covered or honestly absent - synonym-only matches tightened to the posting's exact term where truthfully applicable, keywords the profile genuinely supports added to experience bullets, genuine gaps left visible and **never stuffed**
