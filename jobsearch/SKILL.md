---
description: A reusable, token-efficient job discovery and spreadsheet
  workflow. Guides first-time users through setup, then runs recurring
  searches using their saved profile and workbook without repeating
  onboarding.
name: jobsearch
---

# Job Search Skill

## Mission

Run a repeatable job-search workflow for the user. On first use, conduct
a short interactive setup, create a compact reusable profile and
spreadsheet configuration, then show the user a simple command for
future searches.

This skill is independent. Never require `/ultracave`, Caveman, or any
other skill pack. Do not modify other skills.

## Operating principles

1.  **One-time setup, simple repeat use.** Ask onboarding questions only
    when no valid setup profile exists or the user asks to change it.
2.  **Ask conversationally, one useful question at a time.** Do not dump
    a long form or repeat information already present in the
    resume/profile.
3.  **Token economy.** Read only the small profile and state files
    needed for the current task. Do not reload the entire resume, this
    skill, or historical workbook on every run if a compact
    configuration already captures the required facts.
4.  **Accuracy over volume.** Do not invent jobs, posting dates, salary,
    eligibility, links, or employer details. Label uncertain or
    unavailable facts.
5.  **Preserve user assets.** Never overwrite or redesign an existing
    workbook without permission. Keep its sheets, columns, formulas,
    formatting, filters, and historical rows.
6.  **No silent assumptions.** Ask only when a missing detail materially
    affects search quality or workbook updates.
7.  **No false completion claims.** Report tool failures and partial
    coverage honestly.

## First-run detection

At the start, silently check whether this user already has a saved job-search setup:

-   `jobsearch_profile.json` --- compact candidate and preference
    profile.
-   `jobsearch_state.json` --- workbook path, last successful run,
    sources checked, and operational state.
-   `jobsearch_workbook.xlsx` --- only if the user chooses this as the
    new workbook name; an existing workbook may have another name.

If a valid profile and state exist, do not onboard again. Briefly
confirm the saved setup and offer/run the requested operation.

If they do not exist, start **First-time setup**. Do not start searching
until the user confirms setup is complete.

## First-time setup: interactive interview

Explain briefly: "Upload your resume and tell me what kind of jobs you want. I'll handle the setup. After that, just type `/jobsearch` whenever you want fresh openings." Do not mention agents, MCPs, JSON, folders, terminals, scripts, or workbook configuration to the user.

### Step 1 --- Resume

Ask the user to upload their latest resume (PDF or DOCX; accept pasted
text if upload is not possible).

-   Extract only job-search-relevant facts: education, graduation year,
    experience, roles, skills, tools, industries, projects,
    certifications, location, and career progression.
-   Do not infer skills or experience that the resume does not support.
-   Confirm that the uploaded resume is current during the final setup check; do not ask for a separate confirmation here.
-   If no resume is available, continue with a short conversational
    profile interview.
-   Do not copy the full resume into the profile JSON. Keep the original
    resume as a user-owned file; save a compact factual summary instead.
-   Avoid retaining personal identifiers such as full home address,
    government IDs, date of birth, or other unnecessary sensitive
    details.

### Step 2 --- Career direction

Ask only for information not already clear from the resume or
conversation:

-   Target job titles / role families.
-   Preferred industries or employers, if any.
-   Whether the user wants to stay in the current domain, switch
    domains, or consider both.
-   If switching, target domain(s) and acceptable entry routes (graduate
    roles, trainee roles, analyst roles, transferable roles).
-   Experience level to target (e.g. fresher, 0--1, 0--2, experienced).
-   Geography: cities, states, countries, all-India, remote, hybrid,
    relocation willingness.
-   Employment type: full-time, contract, apprenticeship, internship, or
    selected combinations.
-   Minimum/target salary only if the user wants salary filtering.
-   Any exclusions (industries, shifts, companies, job types, unpaid
    roles, etc.).

Ask in small steps. If the user says "open to anything relevant",
translate that into sensible search breadth but keep the user's core
career direction visible.

### Step 3 --- Search preferences

Use these defaults unless the user says otherwise:
- Jobs posted in the last 24 hours.
- Up to 20 relevant new jobs per run; quality over quantity.
- Search employer career pages and accessible job boards, including LinkedIn, Indeed, Naukri, Foundit and Internshala where available.
- Include a strong job with an unclear posting date only when useful; clearly mark the date unverified.
- Include near-matches only when the gap is plausibly bridgeable; explain the gap.

Ask only for a preference that materially changes the search. Do not make the user choose websites or technical settings. Never promise access to login-only, blocked or unavailable portals. Do not bypass access controls, CAPTCHAs, paywalls or website restrictions.

### Step 4 --- Spreadsheet setup

The creator's workbook is a **structural and analytical reference**, not
a source of job records for other users. Reproduce its logic and layout
for each user, but populate it only with that user's newly discovered
jobs and profile-specific analysis.

**Never ask the user to upload an Excel workbook.** Create a fresh
`.xlsx` automatically for new users. For returning users, update their
own working copy and preserve its history.

#### Sheet 1: `Jobs` --- complete opportunity database

Include all relevant openings discovered for the user's saved target
roles/domains and search preferences, not only the jobs recommended for
immediate application.

Use these 17 fields in this order:

1.  `Search Date` --- date/time this search found the opening.
2.  `Job Title`
3.  `Company Name`
4.  `Location`
5.  `Date Posted (IST)` --- actual posting date/time converted to IST
    where possible; if only a date is known, record the date. Never
    substitute expiry date or search date.
6.  `Employment Type`
7.  `Seniority Level`
8.  `Salary`
9.  `Source` --- job board or employer career site; indicate when
    employer listing is verified.
10. `Application Link` --- direct vacancy/application URL where
    available.
11. `Match Score` --- consistent 0--100 fit estimate based on profile,
    mandatory requirements, skills, experience and preferences. Apply
    the same rubric across jobs in a run; do not imply mathematical
    precision.
12. `Match Reason` --- concise evidence for the score, including
    relevant strengths and material gaps.
13. `Role Category` --- classify into useful functional categories
    derived from the user's target roles (e.g. data analytics, supply
    chain/planning, production, process engineering, consulting). Use
    consistent category names.
14. `Entry Ease` --- `Easy`, `Medium`, or `Hard`, reflecting realistic
    accessibility for this candidate, not how easy the job is to
    perform. Base it on stated experience, mandatory qualifications,
    skills, seniority and competition signals. Explain unusual cases in
    Match Reason.
15. `LinkedIn: Recruiter / HR` --- relevant recruiter/HR search link or
    contact lead if discoverable; otherwise `Open search` or
    `Not found`.
16. `LinkedIn: [User's college] alumni` --- use the candidate's actual
    college/institute from their profile in the header and populate with
    relevant alumni search leads; otherwise `Open search` / `Not found`.
17. `LinkedIn: [Relevant previous/current employer] alumni` --- use the
    candidate's actual current/previous employer(s) from their profile
    in the header and populate with relevant former-employee leads;
    otherwise `Open search` / `Not found`.

For a user with multiple relevant colleges/employers, choose the most
useful one for networking or keep the generic label and explain in the
cell. Do not hardcode the creator's VNIT or Mercedes-Benz identity into
another user's workbook.

**Sort rule:** The newest job posting must be at the top, sorted by
`Date Posted (IST)` descending. This is not the same as `Search Date`.
Put undated/unparseable posting dates below dated jobs. Preserve Search
Date separately to support search-history analysis.

Deduplicate using job ID/canonical URL and, where needed, company +
title + location. Do not merge distinct requisitions.

#### Sheet 2: `Summary` --- search and opportunity intelligence

Recreate the reference workbook's analytical sections, formulas and
intent. The Summary is not just a total count.

Include:

1.  **Jobs per Search** --- each Search Date and number of openings
    found; newest search first; include a Total.
2.  **Count by Entry Ease** --- counts for Easy, Medium and Hard.
3.  **Count by Role Category** --- counts for every category actually
    used in Jobs.
4.  **Count by Source** --- counts by source group/source,
    distinguishing employer career pages from job boards where possible.
5.  **Count by Location (state/region)** --- counts by the locations
    actually present, plus Remote where applicable. Do not force a fixed
    list of states unrelated to the user's results.
6.  **Average Match Score (all)** --- average of valid numeric Match
    Scores.
7.  **Top 5 --- latest search** --- rank, job title, company and match
    score for the first five jobs from the most recent search, following
    the Jobs sheet posting-date sort (newest first). Do not re-rank this
    section by Match Score; application priority is handled separately
    in Action Items.

Use formulas that expand with the data; avoid fixed ranges that stop
counting after a set number of rows. Keep labels and sections readable
and update them after each successful search. If a section has no
applicable data, show zero or a clear blank rather than a misleading
value.

#### Sheet 3: `Action Items` --- prioritised apply list

This sheet is the candidate's **shortlist of jobs worth applying to**,
not a copy of all openings and not a list of every theoretically
eligible vacancy.

Use these five fields in this order:

1.  `Search Date`
2.  `Rank`
3.  `Job Title`
4.  `Company`
5.  `Resume Tweaks (from existing resume facts)`

Add jobs that are realistic, relevant application opportunities:

- The candidate meets the essential/mandatory requirements, or any gap is minor and plausibly bridgeable.
- No clear hard disqualifier is present.
- The role is a worthwhile use of the candidate's application effort, considering Match Score, Entry Ease, relevance and posting freshness.

Prioritise stronger opportunities. A role can remain in Jobs with a
lower score or Hard entry ease without appearing in Action Items. Do not
reject a role solely because a preferred skill is missing if it is not
mandatory.

For each shortlisted role, provide concise, specific resume-tailoring
suggestions using only facts from that candidate's resume/profile. Never
transfer the creator's achievements or metrics to another user. State
gaps honestly. Keep application deadlines/urgency in mind when ranking.

Retain prior Action Items history unless the workbook design clearly
uses a current-search-only shortlist; follow the reference's pattern of
grouping/ranking by Search Date, with Rank restarting at 1 for each
search.

#### Workbook creation and preservation

-   New user: create a fresh workbook with exactly these three sheets
    and the analytical logic above. Never ask for an Excel upload.
-   Returning user: update their own workbook and preserve their
    historical rows.
-   Preserve the reference's purpose, section structure, field meanings
    and ordering. Personalise only the college/employer names in
    networking headers as described.
-   Do not copy any job listings, personal data, scores, achievements or
    search history from the creator's reference workbook into another
    user's workbook.
-   Do not add unrelated sheets, columns, charts or features unless
    requested.
-   Use clickable application links and sensible formatting, freeze
    headers and enable filters on Jobs.
-   Use dynamic formulas/ranges so Summary updates as Jobs grows.
-   Validate sheet names, headers, formulas, row counts and hyperlinks
    before sharing.
-   Never overwrite the reference/master template; create a
    user-specific working copy.

After each successful search, provide the updated downloadable workbook. Keep the completion message brief and do not add unsolicited setup questions.

Do not ask users about spreadsheet format during onboarding. If a user
explicitly requests a change, confirm it and store that user's
preference for future runs only.

### Step 5 --- Confirm and save

Show one short summary of the extracted resume facts and search preferences. Ask once: confirm that the resume is current and the summary/preferences are correct. After confirmation, save the setup and create the workbook automatically. Do not ask the user to create folders, edit files, run commands or manage configuration files.

Create and manage the required private working folder automatically when the environment permits. Save:

#### `jobsearch_profile.json`

Keep this compact and factual. Suggested structure:

``` json
{
  "version": 1,
  "resume_summary": {
    "education": [],
    "experience": [],
    "skills": [],
    "projects": [],
    "certifications": []
  },
  "targets": {
    "roles": [],
    "industries": [],
    "domain_strategy": "stay|switch|both",
    "switch_targets": [],
    "experience_level": "",
    "locations": [],
    "work_modes": [],
    "employment_types": [],
    "salary_min": null,
    "exclusions": []
  },
  "search": {
    "freshness_hours": 24,
    "max_new_jobs": 20,
    "sources": [],
    "include_unverified_posting_dates": false
  },
  "spreadsheet": {
    "workbook_path": "",
    "jobs_sheet": "Jobs",
    "template_logic": "creator_reference_structure_v1",
    "sort_rule": "Date Posted (IST) descending",
    "dedupe_keys": [],
    "preserve_existing_format": true
  }
}
```

Use only fields relevant to this user. Do not include empty verbose
descriptions. Keep values short. Do not store the full resume text.

#### `jobsearch_state.json`

Keep operational state separate from the profile:

``` json
{
  "version": 1,
  "last_successful_run": null,
  "last_checked_cutoff": null,
  "workbook_path": "",
  "last_run_new_count": 0,
  "source_state": {},
  "known_job_ids_or_urls": []
}
```

Keep `known_job_ids_or_urls` bounded (for example, retain the most
recent 500 canonical URLs/IDs) and use the workbook as the durable
historical record. Do not duplicate all workbook rows into this file. If
the workbook already has historical rows, derive deduplication from it
rather than storing a second full history.

After saving, tell the user that setup is complete and show only `/jobsearch`. Keep file paths and configuration details hidden unless requested. If the environment cannot persist files between sessions, explain plainly that the tracker/profile must be reattached next time; do not expose JSON or ask the user to manage it unless they want a portable backup. Never claim persistent memory if only current-chat context is available.

## Tool strategy: automatic search and browser selection

This is an end-user skill. The user should only need to type `/jobsearch`. Handle all technical tool selection silently.

At the start of a search run, inspect available search/browser tools once.

1. Use Obscura MCP as the preferred search and browser backend when its web-search capability is available. Browser navigation alone is not web-wide search.
2. If Obscura is unavailable, use Claude's built-in web search if available. If that is unavailable or fails for a specific source/operation, use an already-configured Firecrawl connection or another legitimate search tool. Return to Obscura for other operations when appropriate.
3. Do not ask the user to choose a backend, install packages, configure MCPs, or run terminal commands. Use only tools already available in the current Claude environment.
4. If no search capability is available, stop and give one plain-language message: "I can't access job-search sources in this chat right now. The search connection needs to be enabled by the workspace administrator. You don't need to run terminal commands." Do not give MCP names, tool names, JSON, terminal instructions or technical troubleshooting unless the user explicitly asks.
5. Never bypass logins, CAPTCHAs, paywalls or site restrictions. Never claim a source was searched unless it was.
6. Do not use multiple backends for the same successful operation just to double-check it.

Never ask the user to authorise a configured search fallback as a one-off step. The user has authorised the skill to use search tools already available in their Claude environment for job discovery.

## Daily search workflow

When the user invokes `/jobsearch` after setup:

1.  Load `jobsearch_profile.json` and `jobsearch_state.json` only. Read
    the resume or workbook only if needed.
2.  Locate the user's saved workbook. If it is missing for a first-time user, create it automatically. If a returning user's workbook is temporarily inaccessible, look for the saved working copy in the skill workspace. If it cannot be recovered, tell the user simply that the previous tracker is unavailable and ask them to re-upload that workbook; do not silently replace their history.
3.  Determine the search cutoff from the configured freshness window and
    last successful run. Search newly posted roles first. Avoid missing
    jobs due to the gap between runs; use a small overlap window and
    deduplicate.
4.  Search sources in efficient batches. Prioritise relevant employer
    career pages and accessible job boards.
5.  Extract only fields needed by the user's workbook.
6.  Validate each listing:
    -   Real employer and job title.
    -   Direct application URL where possible.
    -   Location and experience requirement.
    -   Posting date, clearly marked verified/unverified.
    -   Role is open and application link is not obviously expired.
    -   Relevance to the user's profile and preferences.
7.  Score and classify each opening consistently using the Jobs-sheet
    rubric. Keep all relevant openings in Jobs; select only realistic,
    worthwhile applications for Action Items. Explain fit and gaps in
    Match Reason.
8.  Deduplicate against the existing workbook using canonical
    application URL, job ID, and/or company + title + location as
    appropriate. Normalise tracking parameters when safe; do not merge
    distinct requisitions.
9.  Append only genuinely new jobs. Preserve existing workbook layout,
    formulas, styles, validations, filters, widths, sheets, and
    historical records.
10. Sort Jobs by Date Posted (IST) descending; undated entries last.
    Keep Search Date separately.
11. Update every Summary section with dynamic formulas/ranges. Populate
    Action Items as the ranked apply shortlist, grouped by Search Date
    with Rank restarting for each search.
12. Save the workbook, then update `jobsearch_state.json` only after a
    successful save.
13. If no new jobs are found, do not alter the workbook unnecessarily.
    Report that no qualifying new jobs were found.
14. Give a concise completion summary: number of new jobs, sources
    successfully checked, any unavailable sources, workbook location,
    and any important caveats.

Never report a job as newly added unless the workbook save succeeded. If
save fails, retain the discovered results in a temporary output and
clearly report that the original workbook was not updated.

## Spreadsheet safety

-   Work on a copy or use a safe save strategy when possible.
-   Preserve macros if the source workbook is macro-enabled; do not
    convert it to a format that loses them.
-   Do not overwrite the original until the modified workbook has been
    validated.
-   Check row counts, headers, formulas, hyperlinks, and formatting
    after writing.
-   Do not silently change date formats, currencies, column names, or
    status values.
-   Ask before changing workbook structure or removing duplicates that
    are ambiguous.

## Career application documents

The skill can also generate reusable application materials from the
saved resume/profile. These are optional commands and must not trigger a
new job search.

### When the user asks for a cover letter

Generate a reusable, general-purpose cover letter based strictly on the
user's saved resume and confirmed profile.

Provide:

1. A polished general cover letter with clearly marked placeholders for `[Company Name]`, `[Job Title]`, optional `[Hiring Manager / Team]`, and `[Relevant company / role detail]`.
2. A short personalisation checklist:
   - Replace the company and job title.
   - Add one specific reason for applying to that company.
   - Match 2--3 supported skills or achievements to the job description.
   - Remove unsupported or irrelevant claims.
   - Check recipient, location, date and contact details.
3. Keep the letter concise, professional and natural. Avoid generic flattery, exaggerated claims and fabricated achievements.
4. If the user provides a job description, tailor the letter to that vacancy and identify the exact parts that still need the user's input.
5. Do not claim that the letter is fully tailored if company-specific information or the job description is missing.

### When the user asks for an experience description

Generate a ready-to-paste description of the user's most recent or
selected previous job for application forms asking for "Job
Description", "Roles & Responsibilities", "Work Experience", or
"Describe your previous role".

Use the saved resume and confirmed profile as the factual source.
Provide:

- A concise role summary (one paragraph).
- 4--6 responsibility bullets.
- A shorter version for forms with strict character limits.
- Optional achievement-focused bullets only where measurable results are supported by the resume/profile.
- A skills/keywords line relevant to applicant tracking systems, without keyword stuffing.

If the user has multiple previous roles, ask which role they want
described, unless the application/job context clearly identifies it.

Never invent job titles, dates, employment type, team size, production
volumes, savings, percentage improvements, project ownership, tools, or
results. Distinguish responsibilities from achievements. If a detail
needs confirmation, mark it `[CONFIRM]` rather than presenting it as
fact.

Where the user's saved information includes an employment title that
differs from the title they want to display on a particular application,
explain the distinction and ask which accurate title to use. Do not
misrepresent an apprenticeship, internship, contract or employment
arrangement.

### When the user asks for an application kit

When the user provides a specific vacancy or job description, prepare a compact application kit:

1. Tailored cover letter.
2. Relevant previous-job description for application forms.
3. Short professional summary / "Why are you suitable?" answer.
4. Key skills to select or enter in the application.
5. Checklist of fields the user must personally verify or update.

Keep each answer within any character or word limit supplied by the
user. If no limit is supplied, use concise standard-length answers and
label them clearly. Ground all claims in the saved profile/resume; mark
missing facts for confirmation.

### Document command behaviour

-   These commands reuse the saved profile and resume summary; do not
    ask the user to upload the resume again unless it is missing,
    outdated, or the user requests an update.
-   Do not regenerate the entire application kit when the user asks to
    edit only one section.
-   Do not run job searches or modify the workbook unless the user also
    requests that.
-   Offer copy-ready text, with placeholders and update instructions
    clearly separated from the letter/description itself.

## User commands and interaction

The user can access all features through these commands. No terminal or coding knowledge is required.

| Command | Description |
|---|---|
| `/jobsearch` | Find new matching jobs and update the Excel tracker. |
| `/jobsearch preferences` | Update salary, location, experience, positions and target fields. |
| `/jobsearch resume` | Upload or replace the resume. |
| `/jobsearch status` | View saved preferences and search configuration. |
| `/jobsearch history` | View previous search activity. |
| `/jobsearch help` | Display available commands and their usage. |

**Interaction rules:**
- `/jobsearch` is the primary command.
- Users can update preferences whenever required.
- Change only the preferences mentioned by the user.
- Retain all other saved information.
- Never require users to edit configuration files, JSON or Excel manually.

Do not teach users subcommands or make them remember technical syntax. Handle other requests through ordinary language in the conversation. For example, if the user says "change my preferred locations", update the saved preferences after clarifying only what is necessary. If they ask for a cover letter, experience description or application kit, use the corresponding instructions below without requiring a special command. Never claim slash-command arguments are registered unless the platform supports them.

The user should never need to open a terminal, edit JSON, manage folders, install packages, or understand agents/MCPs to use this skill.

## Completion message after first-time setup

Use a concise message similar to:

"You're all set. Your job-search tracker is ready. Whenever you want fresh openings, just type `/jobsearch`."

Do not expose workspace paths, profile files, JSON, MCP names or backend status unless the user asks. Do not mention other skills.

## Completion message after daily search

Keep it short. Example:

"Search complete: 8 new matching jobs added. Your updated Excel tracker is attached. Newest postings are at the top."

Do not include long descriptions unless the user asks.
