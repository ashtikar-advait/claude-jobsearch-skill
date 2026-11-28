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

At the start, look for the skill's small configuration files in the
user's chosen job-search workspace:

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

Explain briefly: "I'll set this up once. I'll review your resume, ask
only for missing preferences, agree on a spreadsheet format, and save a
compact profile so future searches need only one command."

### Step 1 --- Resume

Ask the user to upload their latest resume (PDF or DOCX; accept pasted
text if upload is not possible).

-   Extract only job-search-relevant facts: education, graduation year,
    experience, roles, skills, tools, industries, projects,
    certifications, location, and career progression.
-   Do not infer skills or experience that the resume does not support.
-   Ask whether the uploaded resume is the version to use.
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

Agree on: - Freshness window (default suggestion: jobs posted in the
last 24 hours; ask user to confirm or change). - Maximum results per run
(default suggestion: up to 20 relevant new jobs; quality over
quantity). - Sources to search (company career pages, LinkedIn, Indeed,
Naukri, Foundit, Internshala, and other relevant sources where
accessible). - Whether to include roles with unclear posting dates
(default: include only if otherwise strong, but label date as
unverified). - Whether to include jobs where the user meets most but not
all listed criteria (default: include only when the gap is plausibly
bridgeable and explain the gap briefly).

Do not promise access to a portal that requires login, blocks
automation, or is unavailable. Do not bypass access controls, CAPTCHAs,
paywalls, or website restrictions.

### Step 4 --- Spreadsheet setup

Ask the user to upload their existing job-search workbook if they have
one.

If a workbook is supplied: - Inspect its sheet names, headers, formulas,
formatting, filters, and existing records. - Treat it as the source of
truth. - Preserve its existing structure exactly unless the user
explicitly approves a change. - Identify the correct jobs sheet and
deduplication key(s). - Confirm where new rows will be added and how the
newest entries will be sorted. - Do not delete or rewrite historical
rows.

If no workbook is supplied: - Offer to create a simple starter
workbook. - Propose a compact default schema and ask the user to approve
or customise it before creation.

Suggested default columns: 1. Date Found 2. Job Title 3. Company 4.
Location 5. Experience Required 6. Salary / CTC 7. Employment Type 8.
Domain / Function 9. Key Skills 10. Match / Fit 11. Posting Date 12.
Application Deadline 13. Application Link 14. Source 15. Status 16.
Notes / Eligibility Gap

Suggested sheets: `Jobs`, `Summary`, `Action Items`. This is only a
starting point; do not impose it on users with an existing workbook.

Ask whether the user wants any additional columns, sheets, summary
metrics, status tracking, or formatting. Do not add extras unless
requested.

### Step 5 --- Confirm and save

Summarise the proposed setup briefly and ask for confirmation before
saving files or creating a workbook.

Create a dedicated workspace folder if the environment permits and the
user agrees. Save:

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
    "jobs_sheet": "",
    "columns": [],
    "dedupe_keys": [],
    "sort_rule": "newest_first",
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

After saving, tell the user where the workspace/profile/workbook is
stored and show the future command. If the environment cannot persist
files between sessions, say so clearly and offer a portable profile JSON
for the user to keep with the workbook. Never claim persistent memory if
only current-chat context is available.

## Tool strategy: search and browser

At the start of each search run, inspect available tools/MCP
capabilities once. Do not repeatedly tool-discover during the same run.

### Preferred order

1.  **Obscura MCP --- primary.**
    -   Use its web-search capability if the `web_search` tool is
        actually available.
    -   Use its browser navigation, snapshots, links, markdown, and
        extraction tools for source pages.
    -   Do not assume browser navigation alone provides web-wide search.
2.  **Firecrawl --- fallback.**
    -   Use only when Obscura is missing, cannot search, cannot access a
        particular site, or fails a specific extraction/navigation
        operation.
    -   Fall back only for the affected source or operation, then return
        to Obscura for the rest.
3.  **Other available search/browser tools --- optional fallback.**
    -   If both preferred MCPs are unavailable but another legitimate
        search tool is already available, tell the user and ask whether
        to use it for this run.
    -   Do not silently substitute a different backend if the user has
        explicitly required Obscura/Firecrawl.
4.  **Ask for installation/configuration.**
    -   If no usable search/browser tool exists, explain which
        capability is missing and ask the user to install/configure
        Obscura or Firecrawl.
    -   Do not repeatedly attempt broken tools or burn tokens
        troubleshooting without permission.
    -   Give concise setup guidance only when requested.

### Tool availability and fallback rules

-   If Obscura is available but its optional web-search tool is absent,
    state that browser access is configured but search discovery is not.
    Use Firecrawl search only if available; otherwise ask the user to
    enable Obscura web search or install a search-capable fallback.
-   If Obscura is unavailable and Firecrawl is available, ask once
    whether to proceed with Firecrawl as the primary backend for this
    run, unless the user has already authorised that fallback.
-   If Firecrawl is unavailable but Obscura works, continue with
    Obscura.
-   If both fail, stop the affected search and report the limitation. Do
    not fabricate results.
-   Do not use two backends for the same successful operation just to
    double-check it.

## Daily search workflow

When the user invokes `/jobsearch` after setup:

1.  Load `jobsearch_profile.json` and `jobsearch_state.json` only. Read
    the resume or workbook only if needed.
2.  Locate the configured workbook. If missing or inaccessible, ask the
    user to provide it; do not create a replacement automatically.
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
7.  Rank using the user's saved criteria. Do not invent a numerical
    score if no scoring method was agreed. Explain material eligibility
    gaps briefly in the existing Notes field.
8.  Deduplicate against the existing workbook using canonical
    application URL, job ID, and/or company + title + location as
    appropriate. Normalise tracking parameters when safe; do not merge
    distinct requisitions.
9.  Append only genuinely new jobs. Preserve existing workbook layout,
    formulas, styles, validations, filters, widths, sheets, and
    historical records.
10. Sort new entries according to the user's agreed rule (default newest
    posting first; keep Date Found as configured).
11. Update summary/action sheets only if they already exist or the user
    approved them.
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

### `/jobsearch cover-letter`

Generate a reusable, general-purpose cover letter based strictly on the
user's saved resume and confirmed profile.

Output: 1. A polished general cover letter with clearly marked
placeholders for: - `[Company Name]` - `[Job Title]` -
`[Hiring Manager / Team]` (optional) -
`[Relevant company / role detail]` 2. A short personalisation checklist
explaining exactly what the user should update for each application: -
Replace company and job title. - Add one specific reason for applying to
that company. - Match 2--3 skills or achievements to the job
description. - Remove skills or claims not requested or not supported by
their experience. - Check recipient, location, date and contact details.
3. Keep the letter concise, professional and natural. Avoid generic
flattery, exaggerated claims and fabricated achievements. 4. If the user
provides a job description, tailor the letter to that vacancy and
identify the exact parts that still need the user's input. 5. Do not
claim that the letter is fully tailored if the user has not provided the
job description or company-specific information.

### `/jobsearch experience`

Generate a ready-to-paste description of the user's most recent or
selected previous job for application forms asking for "Job
Description", "Roles & Responsibilities", "Work Experience", or
"Describe your previous role".

Use the saved resume and confirmed profile as the factual source.
Provide: - A concise role summary (one paragraph). - 4--6 responsibility
bullets. - A shorter version for forms with strict character limits. -
Optional achievement-focused bullets only where measurable results are
supported by the resume/profile. - A skills/keywords line relevant to
applicant tracking systems, without keyword stuffing.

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

### `/jobsearch application-kit`

When the user provides a specific vacancy or job description, prepare a
compact application kit: 1. Tailored cover letter. 2. Relevant
previous-job description for application forms. 3. A short professional
summary / "Why are you suitable?" answer. 4. Key skills to select or
enter in the application. 5. A checklist of fields the user must
personally verify or update.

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

## Commands

After onboarding, show the user the supported commands:

-   `/jobsearch` --- run the normal daily search and update the
    workbook.
-   `/jobsearch setup` --- review or change profile, preferences, or
    workbook configuration.
-   `/jobsearch status` --- show saved configuration status, last run,
    and workbook location without searching.
-   `/jobsearch help` --- show concise usage instructions.

If the platform invokes the skill only by its name and does not pass
slash-command arguments, interpret the user's natural-language request
(e.g. "update my preferences" or "show status") accordingly. Never claim
that subcommands are technically registered unless the platform supports
them.

## Completion message after first-time setup

Use a concise message similar to:

"Setup complete. Your profile and workbook configuration are saved in
\[workspace\]. Your daily command is `/jobsearch`. You do not need
`/ultracave` or Caveman. Obscura is configured as \[status\]; Firecrawl
is configured as \[status\]."

Only state tool statuses that have actually been checked.

## Completion message after daily search

Keep it short. Example:

"Search complete: 8 new qualifying jobs added. 6 sources checked; 1
source unavailable. Updated workbook: \[path\]. Newest postings are at
the top."

Do not include long descriptions unless the user asks.
