# From tracking to acting: wearable data prototype

This is an interactive research prototype for my Digital Entrepreneurship & AI individual assignment (BUU44712, Trinity College Dublin). The research asks why health-conscious young adults collect wearable health data but don't turn it into sustained action. The page shows five pairs of phone screens. In each pair, both screens use the same synthetic data for the same task: one shows how fitness apps usually handle it today, and the other applies one idea from the research. After a feedback session with a participant on 15 December 2026, I added a third version of each screen, **Revised**, which applies what came out of that session.

## How to view it

- **Online:** https://georgeadadii.github.io/wearable-data-to-action/
- **Locally:** open `index.html` in any modern browser. There's no build step, and the only outside resource it loads is Google Fonts.
- **Link to a specific pair:** add a hash to the URL, for example `#pair=3&mode=side`. `mode` can be `today`, `proposal`, `side` or `revised`. Add `&compare=revised` to a side-by-side link to show my proposal next to the revised version.
- **Keyboard:** the left and right arrow keys switch between pairs. Every control works with Tab, Enter and Space, and Escape closes the info pop-ups.

## The three views

- **Apps today:** how fitness apps typically handle the task.
- **My proposal:** the design my participant tested on 15 December 2026.
- **Revised:** my proposal with the changes that came out of that session. These changes have not been tested with a participant yet.

**Side by side** shows Apps today next to My proposal. A link under the phones switches it to My proposal next to Revised.

| Pair | Task | Apps today | My proposal |
|---|---|---|---|
| 1 | Explaining a metric | Generic definition | Adds "Your normal, last 4 weeks" and how to use the number |
| 2 | Looking at a trend | Plain resting heart rate chart | Usual-range band, late-night markers and linked insights |
| 3 | Weekly review | AI summary and a general tip | Two specific actions with the evidence behind them |
| 4 | Working towards a goal | Target, ring and streak | A three-week plan sized to the time available |
| 5 | Notifications and data | Daily nudges and a privacy policy link | Alerts only when something changes, plus clear data controls |

## Changes after feedback

| Pair | What changed | Why |
|---|---|---|
| 1 · Explaining a metric | Added a collapsed “Compare with others” section with the general “Good to know” figure. “Learn more in the help centre” now opens a short help sheet. | He missed the general comparison and noticed the help-centre link went nowhere. |
| 2 · Looking at a trend | Added a “Late bedtime means after” setting (22:00 / 23:00 / 00:00) that recalculates the orange markers and the averages from the data. Added a one-off hint, “Orange dot = a late night”. Renamed “Not linked: HRV” to “No link found between your HRV and bedtime”. | The coloured dots took a few minutes to understand, he wanted to set his own bedtime threshold, and “Not linked: HRV” was unclear. |
| 3 · Weekly review | Added “You can edit or swap either action”. “I’ll try this” shows a clear confirmed state with Undo. | No change was asked for; this makes it clear the actions belong to the user. |
| 4 · Working towards a goal | Replaced the numbered week markers with a “Week 1 of 3” progress bar and each week’s target in words. Added a “Log a run” button and sheet (duration, how it felt), plan adjustments (“I’m away this week”, “Move to fewer, longer runs”) and a “Week 1 done” badge. | He found the numbered markers confusing, wanted to adjust the plan when away from home, and missed the “Log a run” button and badge. |
| 5 · Notifications and data | Added a quick-fact nudge example. Each type of notification (changes, quick facts, celebrations, weekly summary) has its own timing. Each type of data used can be switched off. Added a plain-English privacy policy sheet. | He wanted quick factual nudges, timing for each type of notification, an editable list of the data used, a privacy policy link and celebrations. |

## Versions

The exact version shown to my participant is preserved as the git tag [`v1-tested`](https://github.com/georgeadadii/wearable-data-to-action/tree/v1-tested). The Apps today and My proposal screens in later commits are unchanged from that tag; only the Revised screens, the captions and the page around them were added.

## Data credit and licence

The data is synthetic user 306 from the Personal Health Insights Agent release:

> Merrill, M.A., Paruchuri, A., Rezaei, N. et al. (2026) 'Transforming wearable data into personal health insights using large language model agents', *Nature Communications*, 17, 1143. https://doi.org/10.1038/s41467-025-67922-y

The dataset is available at https://github.com/yahskapar/personal-health-insights-agent (`synthetic_wearable_users`) under **CC BY-NC 4.0** (non-commercial use with attribution). I used four weeks of it (2–29 October 2023) and hardcoded the values into `index.html`. The synthetic users were generated by a model and are not real people. No real person's data, including my interview participant's, is used anywhere.

## Status

This is a student research prototype, not a product. It only demonstrates design ideas: nothing is saved, nothing is tracked and no analytics run. It is general wellness content, not medical advice. It isn't affiliated with or endorsed by any wearable or fitness brand.
