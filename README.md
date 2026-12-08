# Learning Journal

Daily notes in; a clean journal entry, spaced revision reminders, quick quizzes and a progress card out.

**For:** students, interns and trainees, self-learners, and anyone preparing for a certification.

## What it does
- Cleans messy notes into a structured entry: what I learned, key terms, open questions, mistakes, next step.
- Saves it to a **Learning Journal** database in your own Notion.
- Plans 5 spaced reviews (1, 3, 7, 14 and 30 days, adjusted by how confident you feel) and adds them to your Calendar.
- Quizzes you in chat on review day.
- Writes a weekly summary and can make a progress card in Canva.

## Skills
| Skill | What it does |
|---|---|
| `/learning-journal:setup` | Creates the Notion database and settings (run once) |
| `/learning-journal:log` | Adds today's notes and schedules reviews |
| `/learning-journal:revise` | Quiz on items due today |
| `/learning-journal:weekly` | Weekly summary |
| `/learning-journal:progress-card` | Canva progress card |

You can also just talk naturally ("here's what I learned today…"); Claude picks the right skill.

## Apps it uses
| App | Needed? | Used for |
|---|---|---|
| Notion | Needed | The journal database |
| Google Calendar | Recommended | Review reminders |
| Canva | Optional | Progress cards |

You sign in to each app yourself through its connector. This plugin never sees your passwords.
If Calendar can't create events in your setup, the plugin keeps review dates in Notion and offers an `.ics` file to import.

## Connecting Google Calendar
Google Calendar is not bundled in this plugin, because Google's calendar server only accepts sign-ins through apps it already knows. Use Claude's own Google Calendar connector instead:
- **claude.ai or Cowork:** Settings → Connectors → Google Calendar → Connect, and allow it to see and edit your events.
- **Claude Code:** connectors added in your claude.ai account appear automatically (run `/mcp` to check).

Without a Calendar connection, the plugin gives you an `.ics` file to import into any calendar app.

## Install
**Claude Code**
```
/plugin marketplace add Manshi-12/learning-journal
/plugin install learning-journal@manshi-learning-journal
```

**claude.ai, Claude desktop or Cowork:** open **Customize → Plugins → Add → Add marketplace**, enter `Manshi-12/learning-journal`, then add **learning-journal**.

Then connect the apps listed above when Claude asks.

**Local testing (developers)**
```
claude --plugin-dir ./learning-journal
```

## Example
After a day on SharePoint web parts, paste your rough notes into `/learning-journal:log`. You get a clean entry in Notion, five review dates in your Calendar, and a quiz on review day.

## Limits
- The plugin acts when you run it; it does not run in the background. Your Calendar reminders give the nudge.
- Quizzes are based only on your own notes.

## Support
Open an issue in this repository: https://github.com/Manshi-12/learning-journal/issues

## Privacy
See [PRIVACY.md](PRIVACY.md).
