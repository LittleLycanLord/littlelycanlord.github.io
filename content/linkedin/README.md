# LinkedIn export drop folder

Put **only** these files from your LinkedIn data export here (any you don't have can be left out):

- `Positions.csv`: work experience
- `Education.csv`: education
- `Certifications.csv`: certificates, shown on the timeline
- `Skills.csv`: skills, shown in the toolkit

`scripts/import_linkedin.py` turns them into `data/generated/career.json` and `data/generated/skills.json`. It reads only these columns:

| File | Columns |
| --- | --- |
| Positions.csv | Company Name, Title, Description, Location, Started On, Finished On |
| Education.csv | School Name, Degree Name, Field Of Study (if present), Start Date, End Date |
| Certifications.csv | Name, Authority, Url, Started On (issue date), Finished On (expiry, shown as "Expires …") |
| Skills.csv | Name |

The License Number column in Certifications.csv is never copied.

**Keep everything else out of this repo.** The rest of the export contains private data such as messages, connections, and email addresses. `.gitignore` blocks any other file in this folder, but don't unzip the export inside the repo either.

## Getting the export

LinkedIn → **Settings & Privacy** → **Data privacy** → **Get a copy of your data**. Choose the files you want (or the whole archive) and request it. LinkedIn emails you when it's ready.

## Updating

1. Update your profile on LinkedIn.
2. Request a new export.
3. Replace the CSVs here and push. The site rebuilds itself.

To tweak, hide, or add entries without touching LinkedIn, use `data/overrides/career.json`.
