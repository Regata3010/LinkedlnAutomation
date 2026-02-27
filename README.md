# Job Tailor — n8n Workflow

An n8n automation that searches for jobs, filters them, tailors your resume and cover letter using GPT, logs the results to Google Sheets, and emails the output to you.

## Workflow Overview

```
Webhook (POST /job-tailor)
  → HTTP Request (JSearch API — fetches job listings)
  → Code: extract top 5 jobs
  → Code: filter out clearance / director-level roles
  → Edit Fields: attach base resume + job data
  → Code: call OpenAI to tailor resume & write cover letter
  ├→ Google Sheets: append job to tracker
  └→ Gmail: email tailored resume + cover letter
```

## Setup

### 1. Clone / import the workflow
Import `My workflow.json` into your n8n instance.

### 2. Configure environment variables
Copy `.env.example` to `.env` and fill in your keys:

```bash
cp .env.example .env
```

| Variable         | Description                              |
|------------------|------------------------------------------|
| `RAPIDAPI_KEY`   | RapidAPI key for the JSearch API         |
| `OPENAI_API_KEY` | OpenAI API key (GPT model for tailoring) |

In n8n, add these as **environment variables** in your instance's `.env` or via **Settings → Environment Variables** (n8n Cloud). The workflow reads them with `$env.RAPIDAPI_KEY` and `$env.OPENAI_API_KEY`.

### 3. Connect credentials
Inside n8n, set up OAuth2 credentials for:
- **Google Sheets** (`googleSheetsOAuth2Api`)
- **Gmail** (`gmailOAuth2`)

### 4. Trigger
Send a POST request to the webhook URL:

```bash
curl -X POST https://<your-n8n-host>/webhook/job-tailor \
  -H "Content-Type: application/json" \
  -d '{"body": {"role": "Software Engineer"}}'
```

## Security

- **Never commit `.env`** — it is listed in `.gitignore`.
- Rotate any API keys that were previously exposed in version control.
- Use `.env.example` as the safe template to share with collaborators.
