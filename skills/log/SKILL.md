---
name: log
description: Log what the user learned today into their Learning Journal. Use when the user pastes study notes, class notes, training notes or "what I learned today", or asks to save, clean up or journal their learning and schedule revision.
---

# Learning Journal: log

Turns raw notes into a structured entry, saves it to Notion and schedules spaced reviews.

## Ground rules
- Ask at most 4 questions. Always offer a default.
- One combined preview, then one clear yes, before writing anything to Notion or Calendar.
- If a connector is missing, still give a useful Markdown result and say what to connect.
- Plain, friendly language. No guilt about skipped days.
- End with a summary with links.

## Steps

1. **Get the notes.** Use any notes passed with the command. Otherwise ask the user to paste them, in any messy form.
   - Very long notes or several unrelated subjects: split into separate topics (one entry each) and say so.

2. **Find the journal.** Search Notion for the "Learning Journal" database and the "Learning Journal – Settings" page. If missing, offer to run `/learning-journal:setup` first, or continue with a Markdown-only entry.

3. **Structure the entry** (for each topic):
   - **Topic**: short title
   - **Tags**: 1 to 3
   - **Summary**: 1 to 3 sentences
   - **What I learned**: bullet points, the user's facts only, cleaned up; do not invent facts
   - **Key terms**: term – plain meaning
   - **Open questions**
   - **Mistakes / gotchas**
   - **Next step**: one small action

4. **Ask for confidence** 1 to 5 [default 3].

5. **Plan the reviews.** Base schedule, counted from the log date: day 1, 3, 7, 14, 30. That means gaps between reviews of 1, 2, 4, 7 and 16 days. Multiply each gap by the confidence factor, round to whole days (minimum 1), and add them up to get the 5 dates:

   | Confidence | Multiply gaps by |
   |---|---|
   | 1 | 0.5 |
   | 2 | 0.75 |
   | 3 | 1 |
   | 4 | 1.25 |
   | 5 | 1.5 |

   Respect the daily cap from settings (default 5). If a day already has the maximum reviews, move that review to the next day with room.

6. **Preview** the entry, the confidence, and the 5 review dates in one message. Wait for yes or edits.

7. **Save to Notion:** create a page in the database. Properties: Topic, Date (today), Tags, Summary, Confidence, Next review (first review date), Reviews done 0, Status Learning. Put the full structured entry and the review plan (list of 5 dates) in the page body.

8. **Calendar (if connected):** one event per review date, in the style from settings (all-day by default, or at the set time and length), titled `📚 Review: <Topic>`, with the Notion page link in the description. If an event titled `📚 Review` already exists that day for another topic, it is fine to add a separate event; never edit events this plugin did not create.
   - If the Calendar connector cannot create events (read-only), say so plainly, keep the dates in Notion, and offer an `.ics` file the user can import (one VEVENT per review, same style).

9. **Summary:** link to the Notion entry, list of review dates (and Calendar status), and "On a review day, run /learning-journal:revise."

## Fallback without Notion
Output the entry as Markdown plus a one-row table (Date | Topic | Tags | Summary | Confidence | Next review | Status) that the user can paste anywhere.
