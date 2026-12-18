<img src="assets/growth-radar.gif" width="96" height="96" alt="Growth Radar">

# Growth Radar MCP server and agent skill

Growth Radar ([growthradar.app](https://growthradar.app)) shows you what to fix on your site for Google and AI search, and tells you 28 days later whether each change worked.

This repository holds the connection details for the hosted MCP server and the agent skill that goes with it. The service itself runs at growthradar.app and is not open source; the files here (the skill, `server.json`) are MIT licensed.

## What your agent can do with it

- Read your Google Search Console and Bing Webmaster Tools data for your sites.
- Check whether AI crawlers such as GPTBot, ClaudeBot and PerplexityBot can reach your pages.
- Get a ranked list of fixes with the evidence behind each one.
- Record a change after you ship it, and read the verdict later: won, lost, flat, or inconclusive when the data cannot tell.

Try it without an account: ask your agent to audit a public site through the free endpoint.

## Connect

| Endpoint | Sign-in | Use |
|---|---|---|
| `https://growthradar.app/api/mcp` | OAuth | Your sites, backlog and verdicts |
| `https://growthradar.app/api/mcp/free` | none | Free audit of any public site |

Both are streamable HTTP. Setup steps for Cursor, Claude Desktop, Windsurf, Codex and other clients: https://growthradar.app/agent-setup.md

## Install as a plugin

**Claude Code**

```
/plugin marketplace add growthradarapp/growth-radar-mcp
/plugin install growth-radar@growth-radar
```

**Codex**

```sh
codex plugin marketplace add growthradarapp/growth-radar-mcp
codex plugin add growth-radar@growth-radar
codex mcp login growth-radar
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/growthradarapp/growth-radar-mcp
```

Then sign in once: `/mcp auth growth-radar` in Gemini CLI, `/mcp` in Claude Code, or the `codex mcp login` line above. The free audit server works without signing in.

**Cursor:** [add to Cursor](https://cursor.com/install-mcp?name=growth-radar&config=eyJ1cmwiOiJodHRwczovL2dyb3d0aHJhZGFyLmFwcC9hcGkvbWNwIn0%3D), then sign in when Cursor opens the page.

**Claude.ai and ChatGPT:** add `https://growthradar.app/api/mcp` as a custom connector and sign in when prompted.

## Skill

`skills/growth-radar-fix/SKILL.md` teaches an agent the fix loop: check that each recommendation is real against your live site and raw data, ship the fix, confirm it is live, then close it so it can be graded.

## Example prompts

- "Audit example.com and tell me the three fixes that matter most."
- "Which of my sites lost Google clicks this month, and why?"
- "Can GPTBot and ClaudeBot read my pricing page?"
- "I just shipped a new title on /pricing. Record it so you can grade it in 28 days."

## Links

[Privacy](https://growthradar.app/privacy) · [Terms](https://growthradar.app/terms) · [Support](https://growthradar.app/contact)
