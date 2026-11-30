# AI Lead Qualifier (n8n + LLM + Google Sheets + Telegram)

An automation that receives website enquiries, cleans and validates them, scores each lead with AI, saves it to a Google Sheets CRM, and alerts the sales team on Telegram, with the urgency of the alert matched to how promising the lead is.

**▶️ 2-minute demo:** [Loom link]

![Workflow overview](screenshots/workflow.png)

---

## The problem

Small real-estate agencies and service businesses get dozens of enquiries a week from their website, ads and listing portals. Sales teams lose hours:

- replying to spam, students and job seekers
- missing hot leads that arrive at night or on weekends
- entering the same lead twice when someone follows up
- writing the first reply to every enquiry by hand

## The solution

Every enquiry is processed automatically within seconds:

1. **Validated and cleaned:** invalid emails, spam and empty messages are rejected _before_ AI is called, so they cost nothing.
2. **Scored by AI (0–100):** classified as **hot**, **warm** or **cold**, with a one-line reason and a personalised draft reply.
3. **Saved to a CRM sheet:** with a next-action status (`Contact Now`, `Nurture`, `Not Qualified`).
4. **Routed by priority:** hot leads trigger a loud Telegram alert; warm and cold leads arrive silently.
   ![CRM sheet](screenshots/sheet.png)

---

## How it works

| Step | Node                                                     | What it does                                                                          |
| ---- | -------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1    | **Receive Lead** (Webhook)                               | Accepts POST requests from any form                                                   |
| 2    | **Clean & Validate** (Code, JavaScript)                  | Trims and lowercases fields, validates the email, detects spam and too-short messages |
| 3    | **Is Valid Lead?** (If)                                  | Splits valid and rejected leads                                                       |
| 4    | **Respond: Success / Rejected**                          | Replies to the form instantly, _before_ the AI step, so the user never waits          |
| 5    | **AI Score Lead** (LLM Chain + Structured Output Parser) | Returns `score`, `category`, `reason` and `suggested_reply` as validated JSON         |
| 6    | **Combine Lead + Score** (Set)                           | Merges the original lead data with the AI result                                      |
| 7    | **Save to CRM Sheet** (Google Sheets, append or update)  | Matches on email, so returning leads update their row instead of duplicating it       |
| 8    | **Route by Category** (Switch)                           | Hot / warm / cold, plus a fallback for unexpected AI output                           |
| 9    | **Telegram alerts**                                      | Hot alerts with sound; warm and cold silent; unknown → manual-review alert            |
| 10   | **Log Rejected Lead**                                    | Rejected submissions are still recorded with the reason                               |
| ⚙️   | **Error workflow** (separate)                            | Any failure sends a Telegram alert with the failed node, error and execution link     |

---

## Key engineering decisions

- **Validate before AI.** Spam and invalid leads are filtered by code first, so no LLM cost is spent on junk.
- **Structured AI output.** A Structured Output Parser enforces a JSON schema, so a malformed AI response fails visibly instead of silently breaking later steps.
- **AI guardrails.** The prompt forbids the AI from confirming prices, budgets or delivery timelines in draft replies, so it can't make commitments on the business's behalf.
- **Duplicate protection.** Emails are normalised (trimmed and lowercased), and the sheet upserts on email. `" RAHUL@brighthomes.com"` and `"Rahul@BrightHomes.com "` are treated as the same lead.
- **Instant response to the form.** The webhook responds right after validation, so the person filling in the form gets a reply immediately while scoring continues in the background.
- **Save first, notify second.** The lead is written to the sheet _before_ alerts are sent, so a Telegram outage never loses data.
- **Alert intensity matches priority.** Only hot leads make a sound; the sales team isn't pinged for every cold lead.
- **Resilience.** Retry on fail (3 tries, 2 s apart) on the AI, Sheets and Telegram nodes, plus a dedicated error workflow.
- **No silent failures.** A fallback route catches any unexpected AI category, and rejected leads are logged with their reason.

---

## Test results

Tested with 10 realistic enquiries ([sample-data/test-leads.json](sample-data/test-leads.json)):

| Case                                           | Leads | Result                                                      |
| ---------------------------------------------- | ----- | ----------------------------------------------------------- |
| Hot (clear need + budget + urgency)            | 3     | Scored 85 → `Contact Now`, loud Telegram alert              |
| Warm (interested but vague)                    | 3     | Scored 46–60 → `Nurture`, silent alert                      |
| Cold (student, job seeker)                     | 2     | Scored 10 → `Not Qualified`                                 |
| Duplicate (same email, different case/spacing) | 1     | Existing row updated, no duplicate created                  |
| Spam                                           | 1     | Rejected by validation before AI; HTTP 400 returned; logged |

**10 of 10 leads handled as expected.** For hot leads, the time to alert the sales team drops from hours (manual inbox checks) to **under a minute** (estimated).

![Telegram alert](screenshots/telegram-alert.png)

---

## Tech stack

- **n8n** (self-hosted with Docker Compose)
- **LLM** via OpenRouter (any OpenAI-compatible or Gemini model works)
- **Google Sheets** as a lightweight CRM
- **Telegram Bot API** for alerts
- **JavaScript** for validation logic

---

## Run it yourself

1. Start n8n:

```bash
docker compose up -d
```

Then open `http://localhost:5678`. <br>2. Import `workflows/ai-lead-qualifier.json` and `workflows/error-alert.json`. <br>3. Add your credentials: LLM API key, Google Sheets OAuth and Telegram bot token. <br>4. Create a Google Sheet with the columns:
`email | name | company | budget | message | score | category | reason | status | received_at` <br>5. In the main workflow, go to **Settings → Error Workflow** and choose **Lead Qualifier – Error Alert**, then publish. <br>6. Send a test lead:

```bash
curl -X POST http://localhost:5678/webhook/lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul Mehta","email":"rahul@brighthomes.com","company":"Bright Homes Realty","budget":"$2,000","message":"We get 100+ property enquiries a week and need automated follow-ups. Can we start this month?"}'
```

---

## Known limitations and next steps

- A returning lead overwrites their row, including a status the sales team changed manually (e.g. "Meeting Booked"). **v2:** check the existing status and update only the message and score.
- Spam detection uses a keyword list. **v2:** add an AI or honeypot-based spam check.
- **v2 ideas:** auto-send the AI reply for warm leads after review, WhatsApp follow-ups, HubSpot/Pipedrive sync, and a weekly AI summary of lead quality.

---

## About me

I'm **Yagnesh Pujara**, an AI automation engineer with a software development background (payments, Firebase, Node.js, REST APIs). I build AI-powered workflows that connect business tools, and I can write custom code when no-code isn't enough.

📧 yagneshpujara05@gmail.com · [LinkedIn](https://linkedin.com/in/yagnesh-pujara) · [GitHub](https://github.com/yagnesh-pujara)

_Need something similar for your business? I'm open to full-time roles and freelance projects._
