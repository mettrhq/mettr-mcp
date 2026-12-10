---
name: mettr-explain-change
description: Find why a number of a site in mettr rose or fell (visitors, sign-ups, an event, MRR, Google's clicks) - when it changed, which source, page, country or device carried it, and what happened then. Use when asked why traffic, conversions or revenue went up or down.
---

# Why did a number change

Find out why a number changed on a site in mettr. Take the site, the number and the period from what the person said; ask for the site or the number if they are missing, and use the last 7 days when no period was given. Read only: change nothing in mettr.

1. Find the site with list_sites, and which source the number is read from (events, revenue, search_console, packages, github).
2. With query_metrics: its total against the usual and against as long a stretch before, then a series fine enough to see when it changed (by hour for a day, by day for longer).
3. Split the change: movers and breakdowns by source, channel, entry page, page, country, device and browser over the same period. Find the few rows that carry most of it.
4. get_notes around the moment it changed: a deploy, a release, a campaign, Google's update, an anomaly.
5. If it is a fall in events, check errors (404s and exceptions) on the pages that fell, and get_bot_rules or get_feed with bots in case a rule or a wave of bots moved the count. If a rise, check it is people: one network or one page with one-page visits is a wave of bots.

Answer with when it changed, by how much, what carried it (with numbers), and the likeliest reason. Say so when the data cannot tell, and what would.
