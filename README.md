<p align="center"><img src="https://mettr.app/icons/icon-512.png" width="96" height="96" alt="mettr"></p>

# mettr MCP server

[![mettr MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/app.mettr/mettr/badges/score.svg)](https://glama.ai/mcp/connectors/app.mettr/mettr)

[mettr](https://mettr.app) is live analytics for websites and SaaS products: who is on a site right now, what they do (page views and the product's own events), where they came from and what broke, with no delay. Its MCP server lets an AI assistant read your sites' analytics and, if you allow it, build dashboards and alerts for you.

This repository holds the setup notes, the [MCP Registry](https://registry.modelcontextprotocol.io) entry (`server.json`) and plugins for Cursor (the repository's root) and Claude Code (`claude/`, which both share the skills of). The server itself is hosted: there is nothing to install or run.

```text
https://mettr.app/mcp
```

Remote, Streamable HTTP. You sign in with OAuth the first time the assistant reads one of your sites; there is no key to copy. Connecting, listing the tools and reading mettr's documentation need no account.

## Connect

**Claude**: Settings, Connectors, Add custom connector, with the URL above.

**ChatGPT**: Plugins, Add, Add custom MCP server, with the URL above.

**Claude Code**:

```bash
claude mcp add --transport http mettr https://mettr.app/mcp
```

or as a plugin, with its skills (below):

```text
/plugin marketplace add mettrhq/mettr-mcp
/plugin install mettr@mettr
```

**Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=mettr&config=eyJ1cmwiOiJodHRwczovL21ldHRyLmFwcC9tY3AifQ%3D%3D), or in `.cursor/mcp.json` (`~/.cursor/mcp.json` for every project):

```json
{
  "mcpServers": {
    "mettr": { "url": "https://mettr.app/mcp" }
  }
}
```

**VS Code**: in `.vscode/mcp.json`:

```json
{
  "servers": {
    "mettr": { "type": "http", "url": "https://mettr.app/mcp" }
  }
}
```

**Windsurf, Cline, Zed and other clients** that take remote MCP servers with OAuth: add a server with the URL above. For a client that only runs local servers, bridge it with `npx mcp-remote https://mettr.app/mcp`.

On mettr's consent page, **Also change your dashboards** is unticked: tick it only for an assistant that should make layouts, labels, bot rules, alerts, goals and experiments. Each connected app is listed under Settings, Connected apps, where it can be disconnected at once.

## What it can do

Reading, always:

| Tool | What it answers |
|---|---|
| `list_sites` | Your sites, their addresses (`team/site`, what every other tool takes; a domain works too), time zones and the sources each can be read from |
| `get_realtime` | Who is online now, on which pages, from where, and the latest events |
| `query_metrics` | A total against its usual, a series, a breakdown, movers, a funnel, journeys, retention, Web Vitals; also Google Search Console, revenue (MRR, churn, cohorts), package downloads and GitHub stars where connected |
| `query_team` | Every site of a team added up (Pro): a total, a series, a stack or a breakdown, split or picked by site, MRR in the team's currency |
| `get_feed` | The events themselves, newest first, filtered |
| `get_user` | One signed-in user of a site by the site's own user id |
| `get_notes` | What happened over a range: deploys, incidents, Google's updates, releases, anomalies |
| `get_goals`, `get_experiments` | Goals and whether they are on track; A/B tests and whether a variant wins |
| `get_layouts`, `get_labels`, `get_bot_rules`, `get_alerts`, `get_reports`, `get_followed` | The site's dashboards, labels, bot rules, alerts, reports, followed packages and repositories |
| `get_notifications` | Your own notifications across your teams |
| `search_docs`, `get_doc` | mettr's documentation (no account needed) |

Changing, with the box ticked: `save_layout`, `save_label`, `save_bot_rule`, `save_alert`, `save_goal`, `save_experiment`, `save_report`, `add_note`, `follow`, `create_site`, and `delete_*` / `unfollow` for what the app itself made. The full list, with what each takes: [mettr.app/docs/mcp](https://mettr.app/docs/mcp).

Prompts: `weekly_review`, `explain_change`, `find_bots`, `set_up_alerts`, `connect_site`.

The same jobs come as skills in the Claude Code and Cursor plugin, for clients that show no prompts:

- `mettr-setup`: connect the project you are working in to mettr and check the first visit.
- `mettr-weekly-review`: a site's last week against the week before, what moved and why.
- `mettr-explain-change`: why a number rose or fell, and what carried the change.
- `mettr-find-bots`: a wave of bots counted as people, and a narrow bot rule tried with `dry_run`.
- `mettr-set-up-alerts`: a few alerts played back over last week, saved only once you agree.

## Things to ask

- "How many people are on the docs site right now, and on which pages?"
- "Why did sign-ups drop yesterday?"
- "Compare last week's visitors by source with the week before."
- "Which Google searches brought more clicks this month than last?"
- "How did MRR move this quarter: new, expansion, churn?"
- "Make me a layout for the launch: online, sign-ups, sources and errors."
- "Look at today's traffic and block the bots: show me the rule before you save it."
- "Connect this project to mettr and tell me when the first visit comes in."

## What an assistant sees

The same as you on the dashboard, and no more: the sites of your teams, bots and staff left out. Visitors are daily hashes with no address. An assistant never sees a secret key, a setting or anything of another team. Access ends when you disconnect the app, leave a team, or the app goes unused for 90 days. [Privacy policy](https://mettr.app/privacy).

## Discovery

- Server card: [mettr.app/mcp/server-card](https://mettr.app/mcp/server-card)
- ARD manifest: [mettr.app/.well-known/ard.json](https://mettr.app/.well-known/ard.json)
- OAuth: [mettr.app/.well-known/oauth-protected-resource/mcp](https://mettr.app/.well-known/oauth-protected-resource/mcp), Dynamic Client Registration, PKCE S256
- Registry: `app.mettr/mettr`
- Glama: [glama.ai/mcp/connectors/app.mettr/mettr](https://glama.ai/mcp/connectors/app.mettr/mettr)

## Support

support@mettr.app, or an issue in this repository.

## License

MIT for this repository's files. The mettr service has its own [terms](https://mettr.app/terms).
