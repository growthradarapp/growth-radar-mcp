# Growth Radar

Two MCP servers come with this extension:

- `growth-radar-free` audits any public website (`audit_site`) with no account. Use it when the user asks about a site they haven't connected.
- `growth-radar` reads the user's own sites: Search Console and Bing data, the ranked fix list, AI-crawler access, web vitals and verdicts on past changes. Run `/mcp auth growth-radar` once to sign in.

Call `list_apps` first; every other tool takes a slug it returns. When you ship a fix, close the loop with `update_recommendation` (complete) and `record_intervention`, or nothing gets graded. The full loop is in `skills/growth-radar-fix/SKILL.md`.
