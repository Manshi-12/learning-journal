---
name: setup
description: Set up the Learning Journal for the first time. Use when the user wants to start a learning journal, create their study log or revision database in Notion, or set their review time and daily review limit.
---

# Learning Journal: setup

Creates the user's Learning Journal database and settings page in their own Notion. Run once.

## Ground rules
- Ask at most 4 questions. Always offer a default the user can accept with "ok".
- Show what you will create and get a clear yes before creating anything.
- If a connector is missing, still help: give a Markdown result and say exactly which app to connect.
- Plain, friendly language. Be honest about limits.
- End with a short summary: what was created and where (links).

## Steps

1. **Check connectors.** Notion is needed. Google Calendar is recommended (for review reminders). Canva is optional (progress cards).
   - No Notion: explain that the journal lives in Notion, give the user the table layout below as Markdown so they can keep it anywhere, and stop.
   - No Calendar: continue; reviews will be tracked in Notion only. Mention they can connect Calendar later.

2. **Check for an existing journal.** Search Notion for a database named "Learning Journal". If one exists, show its link and ask whether to reuse it (default) or create a new one. Never create a duplicate silently.

3. **Ask (defaults in brackets):**
   1. Where in Notion should the journal live? [a new top-level page called "Learning Journal"]
   2. How should review events appear in Calendar? [all-day events] or at a set time, e.g. 8:00 PM for 15 minutes
   3. Most reviews per day? [5]
   4. Your time zone? [take it from the Calendar connector if available, otherwise ask]

4. **Preview** the plan in one message: parent page, database name, fields, settings. Wait for yes.

5. **Create the database** "Learning Journal" with these properties:

   | Property | Type | Notes |
   |---|---|---|
   | Topic | Title | Short topic name |
   | Date | Date | Day the entry was logged |
   | Tags | Multi-select | Subject areas |
   | Summary | Text | 1 to 3 sentences |
   | Confidence | Number | 1 (shaky) to 5 (solid) |
   | Next review | Date | Next planned review |
   | Reviews done | Number | Starts at 0 |
   | Status | Select | Learning, Reviewing, Mastered |

6. **Create a settings page** "Learning Journal – Settings" next to the database, holding: review event style (all-day, or a time and length), max reviews per day, time zone, and the link to the database. Other skills read this page; keep it simple key: value lines.

7. **Summary:** links to the database and settings page, and what to do next: "Paste today's notes with /learning-journal:log".
