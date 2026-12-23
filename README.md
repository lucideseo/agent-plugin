# LucideSEO plugin

[LucideSEO](https://lucideseo.com) is all-in-one SEO and AEO software. This plugin connects your AI agent to it, so you can:

- See the keywords and AI questions your buyers ask, sorted by buying intent
- Get pages written in your voice, then review, approve and export them
- Add approved pages to your site and fix site issues in your codebase
- Track how often ChatGPT, Claude and Gemini mention you compared with competitors
- Get a weekly report with your next 3 steps

It includes the LucideSEO MCP server (`https://mcp.lucideseo.com`) and a skill that tells your agent how to use it.

## Install

**Claude Code**

```
/plugin marketplace add lucideseo/agent-plugin
/plugin install lucideseo@lucideseo
```

Then run `/mcp`, choose `lucideseo` and sign in.

**Kiro**

In the Powers panel, choose Add Custom Power → Import power from a repository URL, enter `https://github.com/lucideseo/agent-plugin` and choose Install.

**Hermes Agent**

```
hermes plugins install lucideseo
hermes plugins enable lucideseo
```

The plugin sets the server's trust to `untrusted`, so Hermes asks you before it uses LucideSEO's tools. Hermes 1.0 and later asks for every tool; you can allow each one once, for the session or always. Earlier versions ask only for tools that change your workspace or use a page from your plan.

To sign in with OAuth, add this to `~/.hermes/config.yaml`, then run `hermes mcp login lucideseo`:

```yaml
mcp_servers:
  lucideseo:
    url: "https://mcp.lucideseo.com"
    auth: oauth
    trust: untrusted
```

Keep the `trust: untrusted` line. In some Hermes versions this entry replaces the plugin's own settings, so without it Hermes wouldn't ask first.

**OpenClaw**

```
clawhub install lucideseo
```

**Cline**

Ask Cline to install it from this repo, or follow [llms-install.md](llms-install.md): add `https://mcp.lucideseo.com` as a Streamable HTTP server with your API key in the `Authorization` header.

**Grok Build, Rakazo and other agent apps:** install LucideSEO from their plugin directory, or add the MCP server `https://mcp.lucideseo.com` yourself.

**Other apps** (Cursor, VS Code, Windsurf, ChatGPT and more): see the [setup guide](https://lucideseo.com/mcp).

## Sign in

The first time, you sign in to LucideSEO and pick a workspace. Your agent then acts as you, in that workspace. You can also use an API key: create one in LucideSEO under Settings → API & MCP.

You need a LucideSEO account. A 5-day trial is $5, with no subscription: [get started](https://lucideseo.com).

## What's in this repo

```
plugin.json                      Plugin details (Agent Plugins format: Kiro, Hermes Agent)
mcp.json                         The LucideSEO MCP server (Agent Plugins format)
.claude-plugin/plugin.json       Plugin details for Claude Code
.claude-plugin/marketplace.json  Lets Claude Code install it from this repo
.mcp.json                        The LucideSEO MCP server for Claude Code
skills/lucideseo/SKILL.md        How your agent should use the tools
llms-install.md                  Setup steps for agents that install MCP servers (Cline)
assets/icon.svg                  Icon
assets/icon-400.png              Icon, 400×400 PNG
```

## Network access

The plugin connects to one server: LucideSEO's hosted MCP server at `https://mcp.lucideseo.com` (Streamable HTTP). It sends your tool requests there and gets results back. It runs no local code and collects no telemetry.

## Privacy

Your Google Search Console data stays in LucideSEO and is never shared with connected apps. Connected apps can't edit, publish or delete pages. See the [privacy policy](https://lucideseo.com/privacy).

## Support

hello@lucideseo.com

## License

MIT
