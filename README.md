# AI Job-Search Agent (n8n + NVIDIA Nemotron)

Fetches fresh jobs daily, scores them against your resume, tailors your resume,
drafts recruiter messages, logs to Google Sheets, and sends follow-ups.

## Setup
1. Install n8n and import workflow.json
2. Open "Your settings" node: add NVIDIA key, Adzuna app ID, sheet ID, resume
3. Add an Adzuna Query Auth credential (name: app_key)
4. Add a Google Sheets OAuth2 credential
5. Create a sheet tab "Jobs" with columns: date, score, title, company, place,
   link, why, resume, message, status, applied_on, replied, follow_up
6. Run once manually, then activate

## Stack
n8n, NVIDIA NIM (Nemotron), Adzuna API, Google Sheets API

## License
MIT
