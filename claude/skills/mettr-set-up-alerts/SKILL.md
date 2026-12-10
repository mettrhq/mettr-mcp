---
name: mettr-set-up-alerts
description: Propose a few alerts for a site in mettr (traffic gone, errors in a wave, sign-ups or sales stopped, MRR falling), each played back over last week with dry_run so it fires only when something is wrong, and save those the person agrees to. Use when asked to set up alerts or monitoring for a site.
---

# Set up alerts for a site

Set up alerts for a site in mettr that tell the team when something goes wrong, and stay quiet otherwise. If the person did not name the site, ask which one (list_sites gives their names and domains). Saving an alert needs the person's yes and the app's right to change dashboards.

1. Find the site with list_sites. Read get_alerts: the alerts it has, the team's channels, the usual queries to watch and the plan's room.
2. With query_metrics over the last 30 days, learn the site's rhythm: page views by hour, its main events by day (sign-ups, purchases), 404s and exceptions by hour.
3. Propose at most five alerts that do not repeat one it has: traffic far below its usual, errors in a wave, the main conversion stopped, and, with revenue connected, MRR falling.
4. Play each back with save_alert and dry_run. More than a few firings a week is noise: raise the value, lengthen the window, set a floor or quiet hours, and try again.

Show the person each alert, why, the channels it would go to and how often it would have fired last week. Save only those they say yes to. Channels are made on the web; if the team has none, say where to add one (the team's settings, Alert channels).
