# Study tracker

A daily study tracker for a 37-week job switch prep plan, from Mon Dec 14, 2026 to Sun Aug 29, 2027. It covers ML, deep learning and GenAI, DSA, system design, and weekend topics, cloud and projects, at 4 hours each weekday and 8 hours each weekend day.

**Open it:** https://debasisp97.github.io/study-tracker/

## Using it

1. Open the page and tap **Load the plan** once. Every day of the plan is added, with each week's goal and deadline.
2. Tick items as you finish them. Tap the ⋯ next to an item to edit it, log hours, move it to another day, duplicate it or delete it.
3. Switch views at the top:
   - **Today:** today's items, a note for the day and anything to catch up on.
   - **Week:** the week's goal, deadline and checkpoint, with each day folded into a card.
   - **Month:** a calendar showing which days are done, started or missed. Tap a day to see its items.
   - **Plan:** all 37 weeks, the checkpoints and a search across every item.
4. Tap a week's goal to change it, its deadline or its hour target, or to mark it met.

The header shows the week you're in, the time left to the weekly deadline and today, and your pace against the plan.

## Where your edits are saved

This copy saves everything in your browser's local storage. Your ticks and edits stay in that browser on that device. They don't sync to other devices, and clearing the browser's site data removes them.

## Run it locally

The page is a single `index.html` that reads `plan.json`, with no build step. Serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from disk won't work, because the browser blocks it from reading `plan.json`.

## Files

- `index.html`: the whole app.
- `plan.json`: the 37-week plan, one entry per week with its days, items and hours.
