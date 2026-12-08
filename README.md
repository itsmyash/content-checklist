# ROAST // content-checklist

Alexa Sanchez's weekly content operating system (ROAST v13): search, engagement and the Pocono Insider/Ledger first, aiming for 6 closings a month.

Live site: https://itsmyash.github.io/content-checklist/

| Page | What it's for |
|---|---|
| `system.html` | **System.** The one-screen v13 operating rules |
| `socials.html` | **Socials.** This week's posts by account (@alexa.realtor · @its.myash · @fillerandroast), grouped by platform |
| `index.html` | **Weekly Scroll** (landing page). The approved slate with scripts and captions. It reads `week.js` |
| `research.html` | **Research.** The 6 Sunday Perplexity prompts (01 Development Watch, 05 Civic Watch) plus on-demand seller tools |
| `leads.html` | Old Home page ("Leads in. Listings out."), removed from the menu. Kept only for the lead log and Backup export/import |

## Weekly update

The only file that changes each week is **`week.js`**. Stage 2 of the Sunday session produces it.
Keep the same schema as the current file and set `weekOf` to the Sunday's date (YYYY-MM-DD).
Each post task should carry `acct` (`realtor` / `myash` / `fnr`) and `platforms` (any of `ig, stories, youtube, tiktok, blog, gbp, nextdoor, linkedin, fbbiz, fbpersonal, insider, outreach`). If they're missing, the Socials page guesses from the task's `when` text.

**Never put prospecting or distress data (addresses, owners, sheriff/tax lists) in `week.js`.** This repo is public.

## Data

**Checkboxes (`roast:<week>`) and the monthly scorecard sync across devices** through Supabase (project "Content Tracker", table `checklist_state`). A badge in the bottom-right corner shows "Synced" or "Offline". The database only accepts those keys.

**The lead log stays on each device only** (localStorage), because this repo and its key are public. Use the Backup section on `leads.html` (not in the menu) to export or import them.

Free Supabase projects pause after about a week without use. If the badge says "Offline" for a while, restore the project in the Supabase dashboard.
