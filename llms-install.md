# Installing the LucideSEO MCP server

These steps are for AI agents (like Cline) that set up MCP servers for a user.

LucideSEO is a hosted MCP server. There is nothing to download, build or run locally.

- **Server URL:** `https://mcp.lucideseo.com`
- **Transport:** Streamable HTTP
- **Auth:** OAuth (sign in in the browser) or a LucideSEO API key sent as `Authorization: Bearer lseo_…`

## 1. Get an API key

Ask the user to create one:

1. Sign in at https://app.lucideseo.com (a LucideSEO account with a plan or the 5-day trial is needed).
2. Open **Settings → API & MCP** and click **Create key**.
3. Copy the key. It starts with `lseo_` and is shown only once.

Never guess or make up a key. If the user doesn't have an account, point them to https://lucideseo.com.

## 2. Add the server

Add this entry under `mcpServers` in the MCP settings file (for Cline, `cline_mcp_settings.json`), with the user's key in place of `lseo_YOUR_KEY`:

```json
{
  "mcpServers": {
    "lucideseo": {
      "type": "streamableHttp",
      "url": "https://mcp.lucideseo.com",
      "headers": {
        "Authorization": "Bearer lseo_YOUR_KEY"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If the client supports OAuth for remote servers, you can leave out `headers` and sign in in the browser instead.

## 3. Check it works

Call the `get_workspace` tool. It returns the workspace name, website and product summary. If you get a 401 error, the key is missing, mistyped or revoked: ask the user to create a new one.

## What the tools do

15 tools. Eleven only read: the workspace, opportunities, pages and their checks, page exports as Markdown or HTML, site health issues, Google rankings, AI visibility (how often ChatGPT, Claude and Gemini mention the user), published pages, free tool ideas and a weekly summary. Four change data in the user's LucideSEO workspace: shortlist or dismiss an opportunity, approve a page, record where a page went live, and ask LucideSEO to write a page (uses one page from the plan). No tool can publish to, edit or delete anything on the user's website.

Help: support@lucideseo.com · Setup guide: https://lucideseo.com/mcp
