# LucideSEO plugin

[LucideSEO](https://lucideseo.com) is all-in-one SEO and AEO software. This plugin connects your AI agent to it, so you can:

- See the Google searches and AI questions your buyers ask, sorted by buying intent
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

**Grok Build, Rakazo and other agent apps:** install LucideSEO from their plugin directory, or add the MCP server `https://mcp.lucideseo.com` yourself.

**Other apps** (Cursor, VS Code, Windsurf, ChatGPT and more): see the [setup guide](https://lucideseo.com/mcp).

## Sign in

The first time, you sign in to LucideSEO and pick a workspace. Your agent then acts as you, in that workspace. You can also use an API key: create one in LucideSEO under Settings → API & MCP.

You need a LucideSEO account. A 5-day trial is $5, with no subscription: [get started](https://lucideseo.com).

## What's in this repo

```
.claude-plugin/plugin.json       Plugin details
.claude-plugin/marketplace.json  Lets Claude Code install it from this repo
.mcp.json                        The LucideSEO MCP server
skills/lucideseo/SKILL.md        How your agent should use the tools
assets/icon.svg                  Icon
```

## Privacy

Your Google Search Console data stays in LucideSEO and is never shared with connected apps. Connected apps can't edit, publish or delete pages. See the [privacy policy](https://lucideseo.com/privacy).

## Support

hello@lucideseo.com

## License

MIT
