# ✉️ Pre-Arrival Mailer

Personalised pre-check-in emails for a resort's guests, in English or Portuguese, with the right PDF guides attached. Sent automatically before they arrive.

> Source is private: it handles a live hotel's guest data. This repo explains what it does and how it's built.

## The problem

Before arrival, every guest should get a welcome email with check-in details and the resort's guides. Written by hand, that means looking up each booking, picking the language, attaching the right files, and doing it again for the next guest, every day.

## What it does

- Watches the front-desk mailbox for new pre-check-ins
- Pulls the guest's booking details from Canary, the hotel's guest-messaging platform
- Writes a personalised email in the guest's language (EN or PT)
- Attaches the right PDF guides
- Sends it from the front-desk mailbox, so replies come back to the team

## How it works

```mermaid
flowchart LR
  Inbox[(Front-desk<br/>Outlook mailbox)] --> Bot[Pre-Arrival Mailer]
  Canary[(Canary<br/>guest data)] --> Bot
  Templates[EN / PT templates<br/>+ PDF guides] --> Bot
  Bot -->|personalised email| Guest([Guest])
  Watch[Watchdog] -.->|re-login when session expires| Bot
```

## Stack

PowerShell 5.1 · Outlook automation · Canary API · Node + Playwright for the login session · watched by the [Always-Up Fleet](https://github.com/DiogoSalvador09/always-up-bots), which logs it back in when its session expires.

Part of the toolset I built for the hotel team I work on. More on [my profile](https://github.com/DiogoSalvador09).
