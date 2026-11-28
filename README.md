# Claude Job Search Skill

A reusable Claude skill for **job discovery, spreadsheet tracking, and
job-application assistance**.

It is designed to guide each user through a one-time setup, save a
compact job-search profile, and make recurring searches easier. Users
can configure their own resume, career preferences, search sources, and
Excel workbook.

> This skill is independent. It does not require the Caveman skill pack
> or `/ultracave`.

## What it does

### 1. One-time interactive setup

On first use, Claude guides the user through a short conversation to:

-   Upload or provide a resume.
-   Extract relevant education, experience, skills, projects, and
    certifications.
-   Define target job titles, industries, and preferred employers.
-   Choose whether to stay in the current domain, switch domains, or
    explore both.
-   Set experience level, preferred locations, work modes, employment
    types, salary filters, and exclusions.
-   Choose job sources and posting-date preferences.
-   Upload an existing job-search workbook or approve a new starter
    workbook.
-   Confirm any additional columns, sheets, summaries, or formatting
    they want.

The skill asks for missing information progressively instead of
presenting a large questionnaire.

### 2. Recurring job search

After setup, the user can ask Claude to run the saved job-search
workflow. It is designed to:

1.  Load the compact saved profile and search state.
2.  Search relevant job sources using the configured browser/search
    tools.
3.  Prioritise recent and relevant vacancies.
4.  Extract and validate job details and application links.
5.  Deduplicate against the existing workbook.
6.  Append new opportunities while preserving the workbook's existing
    structure.
7.  Keep results in the agreed sort order, normally newest postings
    first.
8.  Report the number of new jobs, sources checked, and any limitations.

The suggested defaults are jobs posted in the last 24 hours and up to 20
relevant new jobs per run. Users can change these during setup.

### 3. Application assistance

The skill includes these application-document workflows:

  -----------------------------------------------------------------------
  Command / request                   Output
  ----------------------------------- -----------------------------------
  `/jobsearch cover-letter`           A reusable general cover letter
                                      plus a checklist of what to
                                      personalise for each vacancy.

  `/jobsearch experience`             A ready-to-paste description of a
                                      previous/current role for
                                      application forms, with concise and
                                      detailed versions.

  `/jobsearch application-kit`        A vacancy-specific cover letter,
                                      previous-job description,
                                      professional summary, relevant
                                      skills, and personalisation
                                      checklist.
  -----------------------------------------------------------------------

The skill must ground claims in the user's resume and confirmed
information. It should not invent achievements, metrics,
responsibilities, dates, job titles, or employment arrangements.

### 4. Token-efficient profile and state

The skill is designed to avoid repeatedly processing a long resume or
entire conversation history.

It uses two compact files in the user's chosen workspace:

-   `jobsearch_profile.json` --- candidate summary, job preferences,
    search settings, and spreadsheet configuration.
-   `jobsearch_state.json` --- last successful run, workbook location,
    source state, and a bounded set of deduplication references.

The workbook remains the durable historical record. The state file
should not duplicate the full job history.

## Browser and search tools

The intended tool preference is:

1.  **Obscura MCP --- primary** for web search (if its search tool is
    enabled), browser navigation, and page extraction.
2.  **Firecrawl --- fallback** only when Obscura is unavailable or
    cannot complete a particular search/access/extraction operation.
3.  If neither is available, Claude should explain what is missing and
    ask the user to configure a supported tool. It must not fabricate
    search results.

**Important:** Installing this skill does not install or configure
Obscura or Firecrawl. Each user must configure their own MCP servers in
Claude Desktop (or another supported environment). Obscura's browser
tools and its optional web-wide search capability are separate; the
`web_search` capability must actually be available for the skill to use
it.

The skill must respect website access controls, login requirements,
CAPTCHAs, paywalls, and site restrictions.

## Installation

### Install in Claude

1.  Download the latest skill ZIP from the repository's **Releases**
    section (or the repository ZIP if no release is provided).
2.  Open Claude and go to **Customize → Skills**. The exact labels may
    vary by Claude version.
3.  Choose the option to create/upload a skill from a ZIP file.
4.  Upload the ZIP and enable the skill.
5.  Start a new chat or invoke the skill in a chat and follow the
    first-time setup.

If Claude's interface or account does not offer ZIP skill upload, use
the manual method below.

### Manual installation / packaging

The skill file must be named `SKILL.md` and placed inside a folder named
`jobsearch`:

``` text
jobsearch/
└── SKILL.md
```

ZIP the **jobsearch folder**, not just the `SKILL.md` file. The
resulting archive should contain:

``` text
jobsearch/SKILL.md
```

Then upload that ZIP through Claude's skill interface.

## Using the skill

After installation, ask Claude:

> Set up my job search using the Job Search skill.

On first use, upload your resume and, if available, your existing
job-search workbook. Complete the setup conversation and confirm the
saved configuration.

For later use, the intended commands are:

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `/jobsearch`                        Run the regular job search and
                                      update the configured workbook.

  `/jobsearch setup`                  Review or change preferences and
                                      workbook configuration.

  `/jobsearch status`                 Check setup status, last run, and
                                      workbook location.

  `/jobsearch cover-letter`           Generate a general cover letter and
                                      personalisation instructions.

  `/jobsearch experience`             Generate a previous/current job
                                      description for application forms.

  `/jobsearch application-kit`        Prepare application materials for a
                                      specific vacancy.

  `/jobsearch help`                   Show concise usage instructions.
  -----------------------------------------------------------------------

Slash-command behaviour depends on the platform and skill invocation
support. If a command is not recognised, ask Claude in natural language,
for example: "Run my saved job search" or "Generate my application kit
for this job description."

## Spreadsheet behaviour

-   If the user supplies an existing workbook, it is the source of
    truth.
-   Preserve existing sheet names, columns, formulas, formatting,
    filters, validations, and historical rows.
-   Do not redesign or overwrite the workbook without permission.
-   If no workbook exists, propose a starter structure and get approval
    before creating it.
-   Deduplicate new listings against the existing workbook.
-   Do not claim the workbook was updated unless the save succeeded.
-   Ask before making ambiguous changes or deleting records.

## Privacy and user data

-   Do not commit resumes, personal profile JSON, job-search state
    files, application documents, or workbooks to a public repository.
-   Keep personal files in the user's own workspace.
-   Do not store unnecessary sensitive identifiers such as government ID
    numbers or a full home address.
-   Users should review generated application materials before
    submitting them.
-   Users are responsible for checking vacancy details and application
    requirements before applying.

## Repository contents

``` text
claude-jobsearch-skill/
├── jobsearch/
│   └── SKILL.md
├── README.md
└── LICENSE
```

## Limitations

-   Search coverage depends on the user's connected tools, accessible
    websites, geography, and job-board restrictions.
-   Some job boards require login or may block automated access.
-   Posting dates, salary, experience requirements, and vacancy status
    may be missing or unclear; the skill should label these rather than
    guess.
-   The skill does not guarantee job eligibility, interview calls, or
    employment.
-   Spreadsheet editing depends on the environment's file and code
    capabilities.

## Contributing

Suggestions and improvements are welcome. Please keep changes aligned
with the project's goals:

-   Simple one-time onboarding.
-   Minimal repeated token usage.
-   Accurate, source-grounded job results.
-   Obscura-first browsing with operation-specific Firecrawl fallback.
-   Safe updates to the user's existing spreadsheet.
-   No dependency on unrelated skill packs.

## License

Add the license you choose for this repository before publishing. Do not
imply that the project is open source under a particular license until
the license file is included.
