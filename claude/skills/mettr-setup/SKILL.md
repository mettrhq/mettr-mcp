---
name: mettr-setup
description: Connect the project in this workspace to mettr's live analytics (the browser script or the server SDK its stack calls for), then check that the first visit arrives. Use when asked to add analytics, track events or connect a site to mettr.
---

# Connect a project to mettr

mettr is live analytics for websites and SaaS products. Its MCP server, `mettr`, reads the person's sites and, with their consent, adds a new one.

1. Find the project's stack from its files: Laravel, Next.js or another Node server, Django, FastAPI or Flask, Rails, Go, WordPress, Statamic, or plain HTML.
2. Call `list_sites`. If the site is there, use it. If not, call `create_site` with its name, its domains and its time zone; it answers the public key, the browser script's tag and the docs page of each SDK. If it is refused because the person did not allow changes, ask them to connect mettr again with **Also change your dashboards** ticked, or to add the site on mettr's own dashboard.
3. Read the stack's docs page with `get_doc` (page `laravel`, `nextjs`, `node`, `python`, `ruby`, `go`, `rust`, `php`, `wordpress`, `statamic` or `browser-script`) and follow it as it is written:
   - any site: the script tag in the head of every page, through the shared layout;
   - a server SDK for the product's own events and errors. It needs a secret key, which mettr never gives an assistant: tell the person to make one in the site's settings on mettr (`create_site` answers where) and to set it on their server themselves. Never write a secret key into the project.
4. Add one event the product cares about (a sign-up, a purchase) where it happens in the code, as the SDK's docs page shows.
5. When the person has deployed or opened the site, call `get_realtime` for the site and confirm the first page view arrived. If nothing comes within a few minutes, check that the live pages carry the script tag and that the domain matches the site's domains.
