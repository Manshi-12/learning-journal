---
name: weekly
description: Write a weekly summary of the user's Learning Journal. Use when the user asks for a weekly recap, weekly review, what they learned this week, or their learning progress.
---

# Learning Journal: weekly

## Ground rules
- Friendly, honest, no guilt.
- Ask before saving anything to Notion.
- Without Notion, summarise from what the user pastes.
- End with a summary with links.

## Steps

1. **Period.** Default: the last 7 days ending today. Accept another range if the user gives one.
2. **Gather** entries from the "Learning Journal" database logged in the period, plus reviews done (pages whose Reviews done changed or Next review moved in the period, if visible; otherwise use logged entries only and say so).
3. **Write the summary:**
   - **This week in one line**
   - **Topics learned** (with links)
   - **Strongest topics** (confidence 4 to 5) and **needs work** (1 to 2)
   - **Streak**: number of distinct days with a log entry, and the longest run of consecutive days
   - **Open questions** still unanswered (from entries)
   - **Next week**: up to 3 suggestions, including reviews coming due
4. **Offer to save** it as a page "Weekly summary – <date range>" under the journal's parent page. Save only on yes.
5. **Offer a progress card** with `/learning-journal:progress-card`.
