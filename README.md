# PageText skill for AI agents

An agent skill that lets coding agents (Claude Code, Cursor, Codex and others that read `SKILL.md` skills) use
[PageText](https://pagetext.yashil.workers.dev): 31 pay-per-call web, data and AI tools, paid per request in USDC
on Base with [x402](https://x402.org). No API key or account; failed calls are not charged.

What the agent can do with it: read web pages and PDFs as Markdown, summarize or question a page, search Wikipedia,
get US company financials and SEC filings, see who owns an IP address, check DNS/WHOIS/security headers/uptime,
weather and air quality, currency and crypto prices, wallet balances and other blockchain reads, translation and
OpenAI-compatible chat.

## Install

```bash
npx skills add Yashil/pagetext-skills
```

Or copy `skills/pagetext/` into your agent's skills folder (for Claude Code: `~/.claude/skills/pagetext/`).

The skill uses an x402 wallet to pay. The easiest is [AgentCash](https://agentcash.dev)
(`npx agentcash@latest install --client claude-code -y`); see
[getting started](skills/pagetext/rules/getting-started.md) for other options.

## Links

- Service and quick start: https://pagetext.yashil.workers.dev
- OpenAPI 3.1: https://pagetext.yashil.workers.dev/openapi.json
- MCP: https://pagetext-mcp.yashil.workers.dev/mcp
- x402scan: https://www.x402scan.com/server/145e0a6c-e2ab-4e33-b91c-d18ad23a3d32

## License

MIT
