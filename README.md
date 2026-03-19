# 🤖 Agentic Personal AI Assistant — Gmail, Calendar & Contacts

> Built with n8n · Telegram · OpenRouter (Gemini) · Gmail API · 
Google Calendar API · Google Sheets · Multi-agent Architecture

---

## The Problem

Executives and busy professionals lose hours every week switching 
between Gmail, Google Calendar, and their contacts just to do basic 
tasks. Scheduling meetings, sending emails, and staying on top of 
your inbox should not require that much manual effort.

---

## What This Does

A personal AI assistant controlled entirely through Telegram. 
One message is all it takes to send emails, manage your calendar, 
look up contacts, and summarize your inbox — all hands-free through 
natural conversation.

**Key capabilities:**
- Secure access gate ensures only the authorized user can 
  trigger the assistant
- Master AI agent reads your request and delegates to the 
  right sub-agent automatically
- Email agent handles sending, replying, drafting, 
  labeling and summarizing Gmail
- Calendar agent creates, updates, deletes and checks 
  Google Calendar events with automatic attendee invites
- Contacts agent looks up email addresses from Google Sheets 
  before any email or invite is sent
- Compresses 8–10 manual steps into a single 
  conversational message

---

## Architecture Overview

This assistant is built across 3 interconnected n8n workflows:

| Workflow | File | Role |
|---|---|---|
| Master Router | `main-assistant-workflow.json` | Receives Telegram input, authenticates user, routes to correct sub-agent |
| Email Agent | `email-agent-workflow.json` | Handles all Gmail operations |
| Calendar Agent | `calendar-agent-workflow.json` | Handles all Google Calendar operations |

---

## Workflow Canvases

### Master Routing Agent
![Main Workflow Overview](overview-main.png)

### Email Agent
![Email Agent Overview](overview-email.png)

### Calendar Agent
![Calendar Agent Overview](overview-calendar.png)

---

## Sample Output

![Sample Output](sample-output.png)

> A single Telegram message triggers the full agent pipeline — 
request interpreted, correct sub-agent delegated, action executed, 
confirmation returned. Zero manual steps.

---

## Tech Stack

| Tool | Role |
|---|---|
| n8n | Workflow orchestration across all 3 agents |
| Telegram Bot | Conversational interface and access control |
| OpenRouter (Gemini) | Natural language understanding and task routing |
| Gmail API | Email send, reply, draft, label, summarize |
| Google Calendar API | Event create, update, delete, conflict resolution |
| Google Sheets | Contacts lookup and validation |

---

## How To Use This Workflow

1. Download all 3 workflow JSON files
2. Open your n8n instance
3. Import workflows in this order:
   - `email-agent-workflow.json` first
   - `calendar-agent-workflow.json` second
   - `main-assistant-workflow.json` last
4. Configure credentials for:
   - Telegram Bot token
   - OpenRouter API key
   - Gmail API
   - Google Calendar API
   - Google Sheets (for contacts)
5. In the main workflow, update the authorized 
   Telegram user ID in the access gate node
6. Activate all 3 workflows — email and calendar 
   agents first, main router last
7. Send a message to your Telegram bot to test

---

## Outcome

One Telegram message replaces ten manual steps — fully 
conversational, secure, and connected to your entire 
Google productivity stack.
```
