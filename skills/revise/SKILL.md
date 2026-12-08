---
name: revise
description: Quiz the user on Learning Journal topics due for review today. Use when the user wants to revise, review, practise, get quizzed, or asks what is due for revision.
---

# Learning Journal: revise

Runs a short quiz in chat on entries due today, then updates the schedule.

## Ground rules
- Keep it light and encouraging. Skipped days are fine; no guilt.
- Ask before changing anything in Notion or Calendar (one confirmation at the end is enough).
- If a connector is missing, still quiz from what the user pastes.
- End with a summary with links.

## Steps

1. **Find due items.** In the "Learning Journal" database: Next review on or before today and Status not Mastered. Read the cap from "Learning Journal – Settings" (default 5).
   - More due than the cap: pick lowest confidence first, then the oldest Next review. Tell the user how many were left for later.
   - Nothing due: say so, show the next upcoming review date, and offer a bonus quiz on any topic.

2. **Quiz, one topic at a time.** Read the entry's page body. Ask 2 to 3 questions, one question per message:
   - Mix recall ("What does X do?"), explain-in-your-words, and one applied question.
   - Base questions only on the entry's content.
   - After each answer: say what was right, gently fill gaps, quote the relevant line from their notes.

3. **New confidence.** After each topic, suggest a new confidence (1 to 5) from how they did and let the user change it.

4. **Next review.** Reviews done + 1. The base gaps between reviews are 1, 2, 4, 7, 16 days (from the log skill).
   - The gap to the next review is the gap that follows the review just done: after review 1 → 2 days, after review 2 → 4, after review 3 → 7, after review 4 → 16, after review 5 or later → 30.
   - Multiply that gap by the new confidence factor (1 → 0.5, 2 → 0.75, 3 → 1, 4 → 1.25, 5 → 1.5), round to whole days (minimum 1), and count it **from today**, so late reviews are never punished.
   - Recalculate any later planned dates the same way, chaining the gaps from the new next review, and update the plan in the page body.
   - Respect the daily cap: if a date is full, use the next day with room.
   - After 5 or more reviews with confidence 4 or 5: set Status Mastered and clear Next review.
   - Otherwise Status Reviewing.

5. **Confirm and update.** Show all changes in one list (topic, new confidence, new next review). On yes, update the Notion pages. If Calendar is connected, move this topic's `📚 Review: <Topic>` events to the new dates, add one if a new review was scheduled, and delete the remaining ones if the topic is Mastered; never touch other events. Without Calendar, offer an updated `.ics` file.

6. **Summary:** topics reviewed, score in plain words, next due dates, and links.
