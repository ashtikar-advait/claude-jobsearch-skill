# Job Search Assistant for Claude

Find relevant vacancies and track them in Excel. Set it up once; after that, just type **`/jobsearch`**.

## How it works

```mermaid
flowchart LR
    A[Install Skill] --> B[Upload Resume]
    B --> C[Set Preferences]
    C --> D[Excel Tracker Created]
    D --> E["/jobsearch"]
    E --> F[Find and Score Jobs]
    F --> G[Update Excel]
    G -.->|Next search| E
    H[Update Preferences] -.-> E
```

## Get started

1. Download `jobsearch-skill.zip` from the repository's **Releases** tab.
2. In Claude, open **Customize → Skills**.
3. Upload the ZIP and enable the skill.
4. Start a chat, upload your resume and answer a few short questions.
5. For every later search, type **`/jobsearch`**.

## User commands and interaction

The user can access all features through these commands. No terminal or coding knowledge is required.

No terminal, coding or manual spreadsheet setup required.

| Command | Description |
|---|---|
| `/jobsearch` | Find new matching jobs and update the Excel tracker. |
| `/jobsearch preferences` | Update salary, location, experience, positions and target fields. |
| `/jobsearch resume` | Upload or replace the resume. |
| `/jobsearch status` | View saved preferences and search configuration. |
| `/jobsearch history` | View previous search activity. |
| `/jobsearch help` | Display available commands and their usage. |

## Your Excel tracker

| Sheet | What it contains |
|---|---|
| **Jobs** | Relevant vacancies, posting dates, links, fit scores and networking leads |
| **Summary** | Search activity, role categories, sources, locations, entry ease, average fit and top five jobs |
| **Action Items** | Prioritised jobs worth applying to, with resume-tailoring suggestions |

The tracker is created for each user. It does not copy another person's job listings or personal details.

## What each search does

- Finds relevant new openings, using the search tools available in Claude.
- Checks job details, posting dates and application links where accessible.
- Scores and categorises vacancies against your resume and preferences.
- Removes duplicates and sorts the newest postings first.
- Updates your Excel tracker and preserves its history when the previous workbook is available.

**Default:** jobs posted in the last 24 hours, up to 20 relevant new jobs per search. Coverage depends on available search tools and website access. Unavailable sources are reported, not guessed.

## Application help

Ask Claude in normal language:

- “Write a cover letter for this job.”
- “Describe my current work experience for this application.”
- “Prepare an application kit for this vacancy.”

All claims are based on your resume and confirmed details. The skill must not invent experience or achievements.

## Please note

- You only need to remember **`/jobsearch`** for regular searches.
- If search access is unavailable in your Claude environment, Claude will tell you; the skill cannot install or enable external connections itself.
- Check vacancy details before applying. Job matches do not guarantee eligibility or interviews.
- Keep your resume and personal tracker private. Do not commit them to this public repository.

## Repository contents

```text
claude-jobsearch-skill/
├── jobsearch/
│   └── SKILL.md
├── README.md
└── LICENSE
```

## License

See [LICENSE](LICENSE).
