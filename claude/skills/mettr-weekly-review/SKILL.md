---
name: mettr-weekly-review
description: Review a site's last week in mettr against the week before (traffic, sources, pages, events, errors, revenue and goals) and say what moved and why. Use when asked for a weekly review, a summary of the week or how a site is doing.
---

# Weekly review of a site

Review the last 7 days of a site in mettr against the 7 days before. If the person did not name the site, ask which one (list_sites gives their names and domains). Read only: change nothing in mettr.

1. Find the site with list_sites; note its time zone and the sources it can be read from.
2. With query_metrics over the last 7 days: visitors, page views and each of the site's main events as totals against their usual; a series by day of visitors; breakdowns by source, channel, entry page, country and device; movers by source and by page (what grew or fell most).
3. Errors: 404s and exceptions by page, and whether any came in a wave.
4. If the site has revenue among its sources: MRR, its change and the movements (new, expansion, churn). If search_console: clicks and the queries and pages that moved.
5. get_goals and get_experiments, if it has any: which goals are off track, which tests have a winner.
6. get_notes over the same 14 days: deploys, releases, Google's updates or anomalies near each change.

Then write the review: three to five things that moved most, each with its number against the week before and the likeliest reason (a note, a source, a page), then anything broken, then one or two things worth doing this week. Say plainly when a change is too small to mean anything.
