# Study tracker

A daily study tracker for a 37-week job switch prep plan, from Sat Jan 2, 2027 to Sat Jul 31, 2027. It covers ML, deep learning and GenAI, DSA, system design, and weekend topics, cloud and projects, at about 5.6 hours a day (1,183 hours in all). You can change the start and end dates in the app: tap the final deadline card at the top, or use Plan dates in the Plan view.

**Open it:** https://debasisp97.github.io/study-tracker/

## Using it

1. Open the page and tap **Load the plan** once. Every day of the plan is added, with each week's goal and deadline.
2. Turn on GitHub sync (see below) so your edits aren't lost.
3. Tick items as you finish them. Tap the ⋯ next to an item to edit it, log hours, move it to another day, duplicate it or delete it.
4. Switch views at the top:
   - **Today:** today's items, a note for the day and anything to catch up on.
   - **Week:** the week's goal, deadline and checkpoint, with each day folded into a card.
   - **Month:** a calendar showing which days are done, started or missed. Tap a day to see its items.
   - **Plan:** all 37 weeks, the checkpoints and a search across every item.
5. Tap a week's goal to change it, its deadline or its hour target, or to mark it met.

The header shows the week you're in, the time left to the weekly deadline and today, and your pace against the plan.

## Keeping your edits safe

Every change is saved in your browser straight away. On its own, that copy stays in one browser on one device, and clearing the browser's site data removes it. Two things keep it safe. Both are under **Plan > Backup and sync**.

### Turn on GitHub sync (recommended)

With sync on, every edit is also saved to a private gist on your GitHub account, and the page loads from it when you open it. Your progress then follows you to any browser or device. If two devices change the same week, both sets of changes are kept.

1. On GitHub, open **Settings > Developer settings > Personal access tokens > Tokens (classic)** and choose **Generate new token (classic)**.
2. Give it a name such as "study tracker" and pick an expiry. Under scopes, tick only **gist**. Then generate it and copy the token.
3. Open the tracker, go to **Plan > Backup and sync**, tap **Turn on GitHub sync**, paste the token and tap **Turn on sync**.
4. On each other device or browser, do step 3 with the same token. It finds your gist and loads your progress.

The header shows "Synced with GitHub" when it's working. The token is kept only in that browser and is sent only to GitHub. It is never saved in this repo or in the gist. Paste it again if you clear the browser's data or the token expires. With only the gist permission, the token can't touch your repos or anything else on your account.

### Export a backup

**Export a backup** downloads all your progress as one JSON file. **Import a backup** loads that file back and replaces what's in the browser. This works with or without sync.

## Run it locally

The page is a single `index.html` that reads `plan.json`, with no build step. Serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from disk won't work, because the browser blocks it from reading `plan.json`.

## Files

- `index.html`: the whole app.
- `plan.json`: the 37-week plan, one entry per week with its days, items and hours.
