# Opportunity Tracker

> **Closed-source project.** The code is in a private repository, so this page is an overview only. It is not a plan: running daily on my own server since November 2026.
> Demos and screen shares are available on request.


**Problem:** I kept missing internships, scholarships, competitions and conference deadlines.

## What it does
- **24 n8n workflows** watch about **21 sources** and have tracked **1,860+ opportunities**.
- Every new item is **scored for fit** and sent to **Telegram**. Telegram always gets everything, on purpose.
- A **filter layer lives in LifeOS** (field, remote or on-site, type, eligibility, deadline window), so I choose what to see without losing anything.
- A **local LLM (LM Studio)** can explain why an item matches me, so nothing leaves my machine.
- Deadline reminders and a weekly digest.
- A small API so my future master assistant (JARVIS) can read and act on it.

## Stack
n8n, SQLite, Telegram Bot API, LM Studio, running on my own Raspberry Pi.

---
By [Farhan Siraj](https://github.com/farhansiraj). Built with Claude Code under my direction; open-source bases are credited above.
