---
name: mettr-setup
description: Connect the project in this workspace to mettr's live analytics (the browser script or the server SDK its stack calls for), then check that the first visit arrives. Use when asked to add analytics, track events or connect a site to mettr.
---

# Connect a project to mettr

mettr is live analytics for websites and SaaS products. Its MCP server (`mettr`, at https://mettr.app/mcp) reads the person's sites and, with their consent, adds a new one.

1. Find the project's stack from its files: `composer.json` with `laravel/framework` (Laravel), `package.json` with `next` (Next.js) or a Node server, `pyproject.toml` or `requirements.txt` (Django, FastAPI, Flask), `Gemfile` (Rails), `go.mod`, a WordPress or Statamic site, or plain HTML.
2. Call `list_sites`. If the site is there, use it. If not, call `create_site` with its name, its domains (as `example.com`) and its time zone; it answers the public key, the browser script's tag and the docs of each SDK. If it is refused because the person did not allow changes, ask them to reconnect mettr with **Also change your dashboards** ticked, or to add the site at https://mettr.app.
3. Install what the stack calls for, as its docs page says (read it with `get_doc`, page `laravel`, `nextjs`, `node`, `python`, `ruby`, `go`, `php`, `wordpress`, `statamic` or `browser-script`):
   - any site: the script tag in the `<head>` of every page;
   - a server SDK for the product's own events and errors. It needs a secret key, which mettr never gives through MCP: tell the person to make one under the site's settings (the `secret_key_url` that `create_site` answered) and to put it in the server's environment themselves. Never write a secret key into a file that is committed.
4. Add one event the product cares about (a sign-up, a purchase) where it happens in the code, as the SDK's docs show.
5. When the person has deployed or opened the site, call `get_realtime` for the site and confirm the first page view arrived. If nothing comes within a few minutes, check the script tag is served on the live pages and that the domain matches the site's domains.
