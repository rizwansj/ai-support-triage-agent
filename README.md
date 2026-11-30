# AI Support Triage Agent

Stateful, event-driven agent that reads incoming support emails, **classifies intent and urgency, answers from a knowledge base, and escalates to a human when it should**. Conversation memory is kept per Gmail thread, so follow-ups never lose context.

**Infrastructure cost: $0** (self-hosted n8n + Groq free tier + Google Sheets)

---

## The Problem

Small teams drown in Tier-1 email: password resets, "how do I export?", pricing questions. Most are answerable from docs, but a few (refunds, outages, legal) must reach a human fast. A plain auto-responder can't tell them apart.

## Architecture

```
Gmail Trigger (every 60s, unread INBOX)
  → Extract Email Fields      (clean body, drop bots / no-reply, loop guard)
  → Load Chat History         (Google Sheets, filtered by thread_id)
  → Build Prompt              (system prompt + KB + escalation rules + transcript)
  → Triage & Reply (Groq / Llama 3.3 70B)   → returns strict JSON
  → Parse Output              (safe parse, fallback on malformed / empty output)
  → Needs Human?
       ├─ yes → Alert Human Owner (email with context) ─┐
       └─ no ───────────────────────────────────────────┤
                                                        ▼
                                                   Send Reply
                                    ┌───────────────────┼──────────────────┐
                              Save User Message    Save AI Reply      Mark as Read
                                         (parallel persistence)
```

The LLM returns:

```json
{"intent":"billing","urgency":"high","sentiment":"negative","escalate":true,"reply":"..."}
```

## Engineering Highlights

- **Thread-scoped memory.** Every turn is stored in Sheets keyed by `thread_id`; the last 20 turns are rendered into the prompt as a transcript.
- **Structured output + safe parsing.** Malformed or empty LLM output is never sent raw. It triggers a safe holding reply *and* an escalation.
- **Human-in-the-loop routing.** Rule-based escalation (refunds, legal, outages, angry customers, low confidence) emails the owner with intent, urgency, the customer's message and the reply that was sent.
- **Persist after send.** Memory is written only once the reply has gone out, so a failed send leaves the message unread and it retries on the next poll without polluting history.
- **Parallel persistence.** User message, AI reply and mark-as-read run as concurrent branches.
- **Loop guard.** `no-reply`, `mailer-daemon` and empty bodies are ignored, preventing bot-to-bot reply storms.
- **Retries.** The LLM node retries 3× with a 5 s wait for rate limits.
- **New-thread safe.** `Load Chat History` has *Always Output Data* on, so first emails (zero history rows) still flow through.

## Memory Schema

| Column | Description |
|---|---|
| `thread_id` | Gmail thread ID |
| `role` | `user` or `assistant` |
| `content` | Message body |
| `timestamp` | ISO 8601 |
| `sender` | Sender email or `support-agent` |
| `intent` | `billing`, `bug`, `how_to`, `account`, `feature_request`, `outage`, `other` |
| `escalated` | `true` / `false` |

Create a Sheet named `Sheet1` with these headers (see `memory_template.csv`). The `intent` and `escalated` columns double as a free analytics log.

## Failure Handling

| Failure | Behaviour |
|---|---|
| Groq rate limit / timeout | Node retries 3×; if still failing the run errors, message stays unread, next poll retries |
| LLM returns invalid JSON or empty reply | Fallback holding reply sent, thread escalated, `llmFailed` flagged in the alert |
| Sheets read returns no rows | Treated as a new thread |
| Sheets write fails after send | Reply is already delivered; history for that turn is missing (see Limitations) |
| Sender is a bot / empty body | Run ends silently, no reply |

## Setup

1. **Run n8n**: copy `.env.example` to `.env`, then `docker compose up -d` and open http://localhost:5678 (create the owner account on first launch). Optional: expose it with `cloudflared tunnel --url http://localhost:5678` and put that URL in `WEBHOOK_URL`.
2. **Create the Sheet** from `memory_template.csv` and copy its ID from the URL.
3. **Import** `AI_Support_Triage_Agent.json` into n8n.
4. **Credentials**: Gmail OAuth2, Google Sheets OAuth2, Groq API key (free at console.groq.com).
5. **Configure**
   - Paste your Sheet ID into the three Google Sheets nodes.
   - Open **Build Prompt** and edit the `CONFIG` block: company name, owner email, knowledge base, escalation rules.
6. **Test** by emailing the connected inbox from another account, then **Activate**.

## Test Cases

| Email | Expected |
|---|---|
| "How do I export my data?" | Auto-reply with the export steps, no escalation |
| "I was charged twice, refund me now" | Escalation alert + holding reply |
| Follow-up: "Any update?" in same thread | Reply references prior context |
| "The API is down for all our users" | `outage`, `high`, escalated |
| Mail from `no-reply@…` | Ignored |

## Limitations & Next Steps

- Polling adds up to 60 s latency (chosen over webhooks for reliability).
- Google Sheets is not transactional; for scale, move memory to Postgres/Supabase.
- Sheets writes happen after sending, so a Sheets outage can drop one turn of history. Adding a dedupe on `messageId` would fix this.
- Possible extensions: RAG over real docs, Slack alerts, auto-labelling in Gmail, CSAT follow-up.

## Stack

n8n (self-hosted) · Groq / Llama 3.3 70B · Google Sheets · Gmail API (OAuth2) · Cloudflare Tunnel

## License

MIT
