---
name: mettr-find-bots
description: Look for a wave of bots counted as people on a site in mettr and propose a narrow bot rule for it, tried with dry_run and saved only after the person agrees. Use when traffic looks inflated, a spike looks fake, or the person asks to block bots.
---

# Find bots counted as people

Look for bots counted as people on a site in mettr. If the person did not name the site, ask which one (list_sites gives their names and domains). Saving a rule needs the person's yes and the app's right to change dashboards (can_change in get_bot_rules).

1. Find the site with list_sites. Read get_bot_rules: the rules it has, mettr's own and their suggestions, and what the door caught.
2. get_feed with bots, for who is caught already.
3. With query_metrics over today and the last 7 days, against the usual: visitors by network, source, entry page, browser and country. A wave looks like many visitors from one network or source who view one page and leave (visit depth, visit_pages 1, no actions).
4. For each wave, read a few of its visitors with get_feed filtered to it, to be sure they are not people (people sign in, scroll, view a second page, come back).
5. Draft a narrow rule for each with save_bot_rule and dry_run: the wave's network, source, entry page or browser, visit_pages 1, actions 0, stayed false. Check whom it would take.

Show the person each wave with its numbers, the rule and what its dry run says. Save a rule only after they say yes. Never write a rule that could take people who signed in or paid; mettr never takes those anyway.
