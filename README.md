# AI Automated Job Application Agent

An n8n-powered multi-LLM workflow that automatically finds job listings, rewrites your resume to match each JD, generates a cover letter, scores ATS fit, emails you for approval, and logs everything to Google Sheets.

---

## What It Does

```
Scheduled Trigger (9am daily)
        │
        ▼
Search job boards (Wellfound, Remotive, Himalayas)
        │
        ▼
Scrape each job description (Jina scraper)
        │
        ▼
Claude API — analyze JD (extract role, company, keywords, tone, missing skills)
        │
        ▼
Claude API — rewrite resume using Google XYZ formula + inject top 5 missing keywords
        │
        ▼
Python validation loop — check all required sections present
  └── if fail → re-trigger rewrite (up to 3 retries)
        │
        ▼
GPT-4o-mini — score ATS fit (0–100) against original JD
        │
        ▼
Claude API — generate tailored cover letter
        │
        ▼
PDFShift — convert resume + cover letter to PDF
        │
        ▼
Gmail — send approval email to you with both PDFs attached
  └── wait for YES / NO reply
        │
     YES ↓             NO ↓
  Log to             Skip &
  Google Sheets      log as skipped
```

---

## Architecture

### Nodes & Their Roles

| Node | Tool | What It Does |
|---|---|---|
| Schedule Trigger | n8n | Fires at 9am daily |
| Search Queries | n8n Code | Builds search URLs for 5 queries × 3 boards |
| HTTP Request (scraper) | Jina AI | Fetches clean text from each job URL |
| Deduplicate | n8n Code | Removes jobs seen in last 7 days |
| Job Analyzer | Claude claude-sonnet-4-20250514 | Extracts: job_title, company_name, required_skills, missing_keywords, company_tone, match_score |
| Resume Rewriter | Claude claude-sonnet-4-20250514 | Rewrites resume using XYZ formula, injects keywords, matches tone |
| Validate Resume | n8n Code | Checks: SUMMARY, SKILLS, CERTIFICATIONS, EXPERIENCE, PROJECTS, EDUCATION all present |
| ATS Scorer | GPT-4o-mini | Scores resume 0–100 against JD |
| Cover Letter Writer | Claude claude-sonnet-4-20250514 | Writes 3-paragraph cover letter matching company tone |
| PDF Generator | PDFShift API | Converts resume HTML → PDF |
| Cover Letter PDF | PDFShift API | Converts cover letter HTML → PDF |
| Gmail (send) | Gmail OAuth | Emails you resume + cover letter PDFs for approval |
| Wait | n8n | Pauses workflow until email reply received |
| Gmail Trigger | Gmail OAuth | Watches inbox for YES/NO reply |
| IF Approval | n8n | Routes YES → log, NO → skip |
| Google Sheets | Google OAuth | Logs: company, role, score, date, status, resume link |

### LLM Prompt Inputs & Outputs

**Job Analyzer prompt input:**
```
You are a job analysis expert.
Analyze this job description and return ONLY a JSON object:
{
  "job_title": "",
  "company_name": "",
  "required_skills": [],
  "top_5_missing_keywords": [],
  "company_tone": "startup|corporate|technical|casual",
  "match_score": 0-100,
  "key_requirements": []
}

Job Description:
[scraped JD text]

Candidate Resume:
[your resume text]
```

**Resume Rewriter prompt input:**
```
You are an expert resume writer.

Job Analysis:
[job analyzer output JSON]

Candidate Resume:
[current resume text]

Instructions:
1. Rewrite SUMMARY to match job title and company tone
2. Rewrite EVERY bullet using Google XYZ: Accomplished X as measured by Y by doing Z
3. Inject top 5 missing keywords naturally — no keyword stuffing
4. Match company tone
5. Output in order: SUMMARY, SKILLS, CERTIFICATIONS, EXPERIENCE, PROJECTS, EDUCATION
6. Never change contact info, dates, or company names
7. Return plain text only — no markdown, no commentary
```

**Validation checks (Code node):**
```javascript
const checks = {
  has_summary:        resume.includes('SUMMARY'),
  has_skills:         resume.includes('SKILLS'),
  has_certifications: resume.includes('CERTIFICATIONS'),
  has_experience:     resume.includes('EXPERIENCE'),
  has_projects:       resume.includes('PROJECTS'),
  has_education:      resume.includes('EDUCATION'),
  has_valparaiso:     resume.includes('Valparaiso University'),
  has_website:        resume.includes('achyuth-prabhakar.com'),
  edu_after_projects: resume.indexOf('EDUCATION') > resume.indexOf('PROJECTS')
};
```

**ATS Scorer prompt input:**
```
You are an ATS (Applicant Tracking System) scanner.
Score this resume against the job description on a scale of 0-100.
Return ONLY a JSON: { "ats_score": 85, "missing_keywords": [], "matched_keywords": [] }

Job Description: [JD text]
Resume: [rewritten resume]
```

**Cover Letter prompt input:**
```
Write a professional cover letter for this application.
- 3 paragraphs max
- Match the company tone: [tone from job analysis]
- Reference specific role: [job_title] at [company_name]
- Highlight top 2 relevant projects from the resume
- End with a clear call to action
- Return plain text only

Resume: [rewritten resume]
Job Analysis: [job analyzer JSON]
```

**Approval email sent to you:**
```
Subject: Action Required — Review Application: [role] at [company]

A tailored application is ready for your review.

Company:     [company_name]
Role:        [job_title]
ATS Score:   [score]/100
Match Score: [match_score]/100

Resume PDF:      [link]
Cover Letter PDF: [link]

Reply YES to approve and log this application.
Reply NO to skip it.
```

**Google Sheets columns logged:**
```
Date | Company | Role | ATS Score | Match Score | Status | Resume Link | Cover Letter Link
```

---

## Prerequisites

| Tool | Purpose | Cost |
|---|---|---|
| n8n (self-hosted via Docker) | Workflow orchestration | Free |
| Anthropic API key | Claude for analysis, rewriting, cover letter | ~$0.01–0.05 per application |
| OpenAI API key | GPT-4o-mini for ATS scoring | ~$0.001 per application |
| PDFShift API key | HTML to PDF conversion | Free tier: 50 conversions/month |
| Gmail OAuth | Send/receive approval emails | Free |
| Google Sheets OAuth | Application tracker | Free |
| Jina AI | Web scraping job descriptions | Free tier available |

**Estimated cost per application: ~$0.05–0.10**

---

## Setup on Your Machine

### Step 1 — Clone the repo

```powershell
git clone https://github.com/Achyuth-Prabhakar/ai-job-hunter.git
cd ai-job-hunter
```

### Step 2 — Start n8n via Docker

```powershell
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

Open **http://localhost:5678** and create your admin account.

### Step 3 — Import the workflow

1. In n8n, click the **≡ menu** (top left) → **Workflows**
2. Click **Import from file**
3. Select `Job_Hunter_Complete_v2.json` from this repo
4. Click **Import**

### Step 4 — Set up credentials

In n8n go to **Settings → Credentials** and add:

| Credential | Where to get it |
|---|---|
| Anthropic API | console.anthropic.com → API Keys |
| OpenAI API | platform.openai.com → API Keys |
| PDFShift API | pdfshift.io → Dashboard |
| Gmail OAuth2 | Google Cloud Console → OAuth2 credentials |
| Google Sheets OAuth2 | Same Google Cloud OAuth2 credentials |
| Jina API | jina.ai → API Key (optional, free tier works without) |

### Step 5 — Update your resume in the workflow

1. Open the **Master Config** node in the workflow
2. Find the `YOUR_RESUME` variable
3. Replace with your current resume text

### Step 6 — Update job search queries

In the **Search Queries** node, edit the `searchQueries` array:

```javascript
const searchQueries = [
  { query: 'data engineer intern 2026', boards: ['wellfound', 'remotive', 'himalayas'] },
  { query: 'AI automation intern 2026', boards: ['wellfound', 'himalayas'] },
  { query: 'software engineer intern 2026 azure', boards: ['wellfound'] },
];
```

### Step 7 — Create your Google Sheet

1. Create a new Google Sheet named **Job Applications**
2. Add these headers in row 1:
```
Date | Company | Role | ATS Score | Match Score | Status | Resume Link | Cover Letter Link
```
3. Copy the Sheet ID from the URL and paste it into the **Google Sheets** node in the workflow

### Step 8 — Activate the workflow

Toggle the workflow **Active** switch in the top right. It will now run every day at 9am automatically.

### Step 9 — Test it manually

Click **Execute Workflow** to run it immediately and verify everything works end to end.

---

## How the Approval Flow Works

1. Workflow runs, finds a job, rewrites resume, generates cover letter
2. You receive an email with both PDFs attached
3. Reply **YES** → application is logged to Google Sheets as "Approved"
4. Reply **NO** → logged as "Skipped", workflow moves to next job
5. No reply after 24 hours → logged as "Pending", skipped for now

---

## File Structure

```
ai-job-hunter/
├── Job_Hunter_Complete_v2.json   ← Main n8n workflow (import this)
├── README.md                     ← This file
└── sample_output/
    ├── sample_resume_rewritten.txt
    ├── sample_cover_letter.txt
    └── sample_sheets_log.png
```

---

## Connect

- Portfolio: [achyuth-prabhakar.com](https://achyuth-prabhakar.com)
- LinkedIn: [linkedin.com/in/achyuth-prabhakar](https://www.linkedin.com/in/achyuth-prabhakar)
- GitHub: [github.com/Achyuth-Prabhakar](https://github.com/Achyuth-Prabhakar)
