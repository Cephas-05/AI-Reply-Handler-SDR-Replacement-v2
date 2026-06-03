# AI Reply Handler — 8-Node SDR Replacement

An n8n workflow that handles your entire cold email reply pipeline automatically.
No SDR. No VA. No missed leads.

---

## What It Does

Every reply that hits your inbox gets read, classified, and acted on — automatically.

| Reply Type | What Happens |
|---|---|
| **Interested** | Booking reply fires in under 60 seconds |
| **Not Now** | Sits in a 7-day wait → follow-up sends automatically |
| **Not Relevant** | Silently ignored. Inbox stays clean. |
| **Needs Human** | Slack alert fires with full context |

---

## The 8 Nodes

```
Gmail Trigger
     │
     ▼
Classify Reply Intent  ←── Google Gemini Flash (AI Model)
     │
     ▼
Parse Intent JSON
     │
     ▼
Route by Intent (Switch)
     │
     ├── Interested ──────► Send Booking Reply
     │
     ├── Not Now ─────────► Wait 7 Days ──► Send Follow-up
     │
     ├── Not Relevant ────► (end — no action)
     │
     └── Needs Human ─────► Slack Priority Alert
```

---

## Tools Required

- [n8n](https://n8n.io) — self-hosted or cloud
- [Gmail](https://gmail.com) — OAuth2 connection
- [Google Gemini API](https://aistudio.google.com) — free tier works
- [Slack](https://slack.com) — for human-review alerts
- A calendar link — [Calendly](https://calendly.com) or [Cal.com](https://cal.com)

**Estimated monthly cost to run:** ~$0–20 in API calls depending on reply volume.

---

## Setup

### 1. Import the workflow

In n8n: **Workflows → Import from file** → upload `ai_reply_handler_v2.json`

A sticky note with these instructions will be waiting for you inside the canvas.

### 2. Connect credentials

| Node | Credential needed |
|---|---|
| Gmail Trigger | Gmail OAuth2 |
| Google Gemini Flash | Google AI Studio API key |
| Send Booking Reply | Gmail OAuth2 (same as above) |
| Send Follow-up | Gmail OAuth2 (same as above) |
| Slack Priority Alert | Slack Bot Token |

### 3. Edit the reply templates

Open **Send Booking Reply** and replace:
- `[YOUR CALENDAR LINK]` → your Calendly or Cal.com URL
- `[YOUR NAME]` → your name

Open **Send Follow-up** and replace:
- `[YOUR NAME]` → your name

### 4. Add your Slack channel ID

Open **Slack Priority Alert** → replace `YOUR_SLACK_CHANNEL_ID`.

To find your channel ID: open Slack in a browser → right-click your channel → **Copy link** → the ID is the string after the last `/`.

### 5. Test before going live

Send yourself a test reply from a different email saying something like _"yes, interested — let's chat."_

Run the workflow manually on that email. Confirm:
- Gemini classifies it as `interested`
- The booking reply fires to the correct address
- The reply lands in the correct thread

Once that works, activate the workflow.

---

## How the AI Classification Works

The Gemini Flash model reads each incoming reply and returns a structured JSON object:

```json
{
  "intent": "interested",
  "reason": "Prospect asked about pricing and availability",
  "sender_name": "James",
  "sender_email": "james@company.com"
}
```

A code node sanitises the output and extracts sender details from Gmail's raw `from` field before the switch node routes it.

If Gemini returns an unparseable response for any reason, the workflow automatically routes to **Needs Human** — nothing gets dropped.

---

## Important Notes

**On the Wait node:** n8n must be running continuously for the 7-day timer to fire. If you're self-hosted, make sure your instance doesn't sleep. n8n Cloud handles this automatically.

**On the Not Relevant path:** the path ends silently by design. If you want to auto-archive those emails in Gmail instead, add a Gmail node after output 2 → **Modify Labels** → remove the INBOX label.

**On reply volume:** Gemini's free tier handles up to 15 requests per minute. If you're running high-volume sequences (500+ replies/day), switch to a paid Gemini tier or swap the model for GPT-4o Mini.

---

## Results (what this replaces)

- 14 hours/week of manual reply handling
- $3,000–5,000/month junior SDR cost
- Missed "interested" replies from slow response times
- Follow-ups that never happen because they slipped through

---

## What It Can't Do

- Read tone perfectly on edge cases
- Handle complex legal or procurement replies without sounding off
- Replace judgment on a high-stakes account

For 90% of cold outbound replies — it runs cleaner than a human managing 200 threads at once.

---

## Built by

**Cephas Princely** — Building AI GTM systems for SaaS founders.

[LinkedIn](https://linkedin.com/in/cephasphrincely) · [n8n Template Page](#)

---

*Free to use, modify, and share. If it saves you time, share it with someone who needs it.*
