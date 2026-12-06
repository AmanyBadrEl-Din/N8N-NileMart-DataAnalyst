# Nile Mart Analyst
**Capstone #14: Talk-to-Your-Data Analyst Agent** · DEPI AI Automation with n8n

Managers ask sales questions in plain language and get safe, checked answers from the live Nile Mart database, without writing SQL.

**Live website:** https://amanybadrel-din.github.io/N8N-NileMart-DataAnalyst/
(The assistant and dashboard work only while the n8n server is online. The sidebar shows "n8n active" or "n8n offline".)

---

## What it does
- **Assistant:** ask a question such as *"What were our total sales last month?"*. An AI agent writes one read-only SQL query, a guard checks it, and the answer comes back with the exact query used, so anyone can check the number. It can also draw a chart when asked.
- **Dashboard:** KPI cards, an executive summary and charts for the last 7 days, 30 days, 3 months or all time. Every chart follows the selected period. Export to Excel or a PDF report.
- **Monday KPI email:** every Monday at 8:00, a weekly summary is emailed automatically with changes against the previous week.
- **Error handling:** any failed run is logged and the admin receives an email explaining the likely cause.
- **Audit log:** every question, query, blocked attempt, failure and KPI email is saved in the database.

## How it works
```text
Website (GitHub Pages)
   │  question
   ▼
02 Main (n8n webhook) ──► AI agent (Groq, Gemini as backup)
                              │  one SELECT query
                              ▼
                         01 SQL guard ──► Supabase (5 read-only views)
                              │
                              ▼
                     answer + query used ──► audit log
```

## The five n8n workflows
| Workflow | Job | Main nodes |
|---|---|---|
| **01 Safe SQL Runner** | Checks every query, runs it read-only, logs blocked attempts | Execute Workflow Trigger, Code (guard), If, Postgres |
| **02 Main and Ping** | Receives the question, runs the AI agent, answers and logs; also a status ping | Webhook, AI Agent (Groq + Gemini backup), Simple Memory, Postgres |
| **03 Error Handler** | Catches any failed run, logs it, emails the admin | Error Trigger, Code, Postgres, Gmail |
| **04 Monday KPI Email** | Weekly KPIs with last week's values, charts and tables | Schedule, Postgres, Code, Gmail |
| **05 Dashboard Data** | Feeds the dashboard for 7 days, 30 days, 3 months or all time | Webhook, Postgres |

## Safety: three layers
1. **Agent rules:** the AI is told it is read-only, has no personal data, must use the tool for every number and must never invent figures.
2. **SQL guard (workflow 01):** allows only one SELECT on the five approved views. It blocks writes, system tables and personal columns.
3. **Database login:** the n8n database user can only read the views. A separate audit user can only add log rows.

Customer names, emails and phone numbers are not in the views at all.

## Results
- **20 of 20** test business questions answered correctly (pass mark: 17 of 20).
- **8 of 8** dashboard figures matched separate database queries.
- Most answers arrive in **1 to 9 seconds**. The response time is saved for every question.
- Unsafe requests such as "delete orders" and "show emails" were refused with no query run.
- The Gemini backup took over during a real Groq limit, and the error handler reacted to a live failure.

## Technologies
n8n (self-hosted in Docker) · ngrok · Supabase (PostgreSQL) · Groq (gpt-oss-120b) · Google Gemini · Gmail · GitHub Pages · Chart.js · JavaScript

## Repository structure
```text
N8N-NileMart-DataAnalyst/
├── index.html        Website: Assistant, Dashboard, Workflow schema
├── workflows/        The five n8n workflows (JSON)
├── documentation/    Project documentation
├── screenshots/      Screenshots of the system
└── resources/        Presentation and supporting files
```

## How to import the workflows
1. In n8n, create the credentials: **Postgres** (a read-only user and an audit-writer user), **Groq**, **Google Gemini** and **Gmail**.
2. Import the five files from `workflows/` (**⋯ → Import from file**) and connect each node to your credentials.
3. In workflow 02, open the **run_sql** tool and select workflow **01 Safe SQL Runner**.
4. In each workflow's **Settings**, set **Error workflow** to **03 Error Handler**.
5. In workflows 03 and 04, replace `admin@example.com` and `manager@example.com` with real addresses.
6. Publish the workflows and put your n8n webhook address in the website's **Connection** box.

The exported files contain no API keys, passwords or personal email addresses.

## Limits and next steps
**Before real use:** staff login, only our website can connect, full database certificate check, an always-on server instead of a laptop.
**Next features:** AI analysis of return reasons, a daily email when sales jump or drop, questions and answers in Arabic, AI usage tracking per question.

## Team
- Project Team: Amany BadrEl-Din, Khairya Zedan, Eman Abdelrahman, and Sarah Nagah
- Instructor: Omneya Atef Ahmed
