# Installing the mettr MCP server

mettr's MCP server is hosted: there is nothing to download, build or run, and no API key.

- URL: `https://mettr.app/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 with Dynamic Client Registration and PKCE, started by the server's 401 the first time a tool reads the person's sites (`WWW-Authenticate` points at `https://mettr.app/.well-known/oauth-protected-resource/mcp`). Connecting, `tools/list` and the docs tools (`search_docs`, `get_doc`) need no sign-in.

Add it to the client's MCP settings as a remote server with that URL. For Cline, in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "mettr": {
      "type": "streamableHttp",
      "url": "https://mettr.app/mcp"
    }
  }
}
```

Then call `search_docs` with "quick start" to check the connection, and `list_sites`, which opens mettr's sign-in in the browser. The person needs a mettr account (free at https://mettr.app).
