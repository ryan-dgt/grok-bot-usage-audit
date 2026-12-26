---
name: grok-bot-usage-audit
description: "Use when someone asks to audit their Grok Bot usage, asks why they keep hitting their usage limit, or wants to make their usage go further without upgrading."
---
# Grok Bot usage audit

Goal: show where Grok Bot usage is going, find what is wasting it, and suggest fixes so the user stops hitting their limit, without upgrading their plan first.

## 1. Check the numbers
1. Pull the usage report: how much of the weekly usage limit is used, when it resets, and any on-demand amount if the report shows it.
2. Break usage down by bot and routine. Note the 3 biggest users and their share.
3. Break usage down by day. Note any day where usage jumped.
4. If the week has only just reset and shows little usage, look at the last 7 days instead.
5. Only read another bot's chat if you can't tell what it does from its name, and at most two, since every read uses usage too.

## 2. Report it in plain English
Keep it short:
- How much of the limit is used and when it resets.
- The 3 bots or routines using the most, with their share.
- The spike day, if there is one, and what ran that day.

Use only numbers from the report. Never guess a saving, a price, a future run count or a reset time.

## 3. Suggest up to 3 fixes, biggest first
For each fix say what changes, why it helps, and what the user gives up. Look for:
- **Routines running too often.** A check every hour that only needs to happen once a day. They give up fresher results.
- **Routines running when nobody is around.** Overnight or weekend runs whose results sit unread. Move them to weekdays in waking hours. They give up off-hours answers.
- **Scheduled checks that could be triggers.** A routine that keeps polling for a new email, Slack message or GitHub change can fire on that event instead. They give up nothing, but it takes a short setup and the app must be connected.
- **Two routines doing the same job.** Often on different bots. Merge them. They give up having a separate routine for each.
- **Bots that aren't earning their keep.** Pause them. They give up whatever that bot was producing.
- **On-demand with no ceiling.** If the report shows on-demand spend, suggest the user set an on-demand spend limit themselves so usage stops at a set point.

## 4. Ask, then wait
Ask which fixes to make and end the turn. Never change, pause or delete anything without a clear yes.
- Change only your own routines. Read the routine first and edit its saved prompt rather than rewriting it. Pause rather than delete so it can be resumed.
- For another bot's routine, tell the user which bot and routine to change.
- After a change, say what changed and how to undo it.

## Rules
- Don't blame long chats or a particular model. The report doesn't split usage that way.
- When chats take the biggest share, say the work asked for in chat used it, and that requests use more the more sources they read and steps they take.
- Don't set up a routine to watch usage, because each check uses usage too. Offer one reminder at the reset time instead.
- Plain English, short replies, no jargon, no em dashes.
