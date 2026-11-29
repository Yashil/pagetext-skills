---
name: pagetext
description: |
  Pay-per-call web, data and AI tools from PageText (https://pagetext.yashil.workers.dev), paid per request in USDC on Base with x402. No API key or account; failed calls are not charged.

  USE FOR:
  - Reading a web page as clean Markdown, its metadata or its links; summarizing a page or asking one question about it
  - Reading a PDF as text
  - Searching Wikipedia in any language
  - US company financials and recent SEC filings by stock ticker
  - Who owns an IP address (network, owner, country, cloud/hosting)
  - DNS, WHOIS, website security headers, is-a-site-up checks
  - Weather and air quality by city; time zones; currency rates; secure random values
  - Crypto prices, token prices and swap quotes from DEX pools, wallet balances, transactions, gas, ENS (Base, Ethereum and 5 more chains)
  - Translation, one-shot LLM answers, OpenAI-compatible chat completions, image generation

  TRIGGERS:
  - "read this page", "page to markdown", "summarize this URL", "what does this page say about"
  - "wikipedia", "look up on wikipedia"
  - "financials for", "revenue of", "10-K", "SEC filings", "earnings of [ticker]"
  - "who owns this IP", "is this IP a cloud/hosting address", "ASN of"
  - "DNS records", "whois", "security headers", "is [site] down"
  - "weather in", "air quality in", "exchange rate", "token price", "wallet balance", "gas price", "resolve ENS"

  Call PageText endpoints with an x402-capable client such as AgentCash (`npx agentcash@latest fetch <url>`), not plain curl: unpaid requests return HTTP 402.
metadata:
  version: 1.0
---

# PageText: pay-per-call tools for agents

PageText sells 31 small tools over HTTP (and MCP). Each call costs $0.001 to $0.01 in USDC on Base, paid
per request with [x402](https://x402.org). No sign-up and no API key. Payments settle only when the call
succeeds; errors (bad input, page unreachable, unknown ticker, nothing found) are not charged.

- Origin: `https://pagetext.yashil.workers.dev`
- OpenAPI 3.1 (inputs, output schemas, prices): `https://pagetext.yashil.workers.dev/openapi.json`
- MCP (Streamable HTTP, x402-aware clients pay automatically): `https://pagetext-mcp.yashil.workers.dev/mcp`

## Setup

See [rules/getting-started.md](rules/getting-started.md) for installing AgentCash (or using another x402 client)
and funding the wallet. The wallet belongs to the user; never ask for or handle a private key.

## Workflow

1. Pick the endpoint from the Quick Reference below. For a full, live list:
   `npx agentcash@latest discover https://pagetext.yashil.workers.dev`
2. Before the first call to an endpoint, confirm its parameters and price:
   `npx agentcash@latest check 'https://pagetext.yashil.workers.dev/<path>'`
3. Call it (GET endpoints take query parameters; URL-encode values):
   `npx agentcash@latest fetch 'https://pagetext.yashil.workers.dev/extract?url=https%3A%2F%2Fexample.com'`
4. Read the JSON answer. Keep the `attribution` field when you show data to the user (some sources require it,
   e.g. Wikipedia CC BY-SA).

## Quick Reference

Required parameters are in **bold**. Blockchain tools take `chain` (default `base`).

| Endpoint | Price | What it does | Parameters |
|---|---|---|---|
| /extract | $0.002 | Web page to Markdown (title, description, word count) | **url** |
| /meta | $0.001 | Page metadata / link preview (title, Open Graph, feeds, headings) | **url** |
| /links | $0.001 | All links on a page (internal/external, nofollow) | **url** |
| /summarize | $0.005 | AI summary of a page | **url**, length (short/medium/long) |
| /ask | $0.005 | Answer one question from a page (null when the page doesn't say) | **url**, **question** |
| /pdf | $0.003 | PDF to text (up to 8 MB) | **url** |
| /wikipedia | $0.001 | Wikipedia search: top articles with intro text and URL | **q**, lang, limit |
| /company | $0.003 | US company financials and recent SEC filings | **ticker** (or cik) |
| /ip | $0.002 | IP ownership: AS number, owner, country, CIDR, cloud/hosting guess | **ip** |
| /dns | $0.001 | DNS lookup (A, AAAA, MX, TXT, NS, CNAME, SOA, CAA ...) | **name**, type |
| /whois | $0.002 | Domain registration (RDAP): registrar, dates, nameservers | **domain** |
| /headers | $0.001 | Website security headers audit, graded A+ to F, with fixes | **url** |
| /up | $0.001 | Is a website up: status, response time, redirects | **url** |
| /translate | $0.003 | Translate text (up to 4000 characters) | **text**, **to** |
| /chat | $0.003 | One-shot LLM answer (Gemma 4 26B) | **prompt**, system |
| POST /v1/chat/completions | $0.002 | OpenAI-compatible chat completions (JSON body, streaming) | messages |
| /image | $0.01 | Image generation (FLUX.1 schnell, 1024x1024) | **prompt**, steps |
| /weather | $0.002 | Forecast by city or coordinates (MET Norway) | city, country, lat, lon, hours |
| /airquality | $0.002 | PM2.5/PM10, US AQI and European AQI by city or point | city, country, lat, lon, radius |
| /geocode | $0.002 | Place name to coordinates, reverse, US addresses | q, country, limit, lat, lon, address |
| /time | $0.001 | Current time in up to 20 time zones | tz, at |
| /fx | $0.001 | Currency rates and conversion (ECB) | **from**, **to**, amount |
| /random | $0.001 | Secure random numbers, UUIDs, passwords, picks | type, min, max, count, items, length |
| /price | $0.001 | Crypto, gold and silver prices (Chainlink, on-chain) | **coins** |
| /tokenprice | $0.001 | Any ERC-20 token's price by contract (DEX pools) | **token**, chain |
| /quote | $0.002 | DEX swap quote (read-only, no transaction) | **from**, **to**, **amount**, chain |
| /balance | $0.001 | Wallet balance: native, USDC, USDT or any ERC-20 | **address**, chain, tokens |
| /token | $0.001 | ERC-20 token info (name, symbol, decimals, supply) | **address**, chain |
| /tx | $0.001 | Transaction status and details; payment verification | **hash**, chain |
| /gas | $0.001 | Live gas prices on several chains | chains |
| /ens | $0.001 | ENS and Basenames: name to address and back | name, address |

## Examples

```bash
npx agentcash@latest fetch 'https://pagetext.yashil.workers.dev/company?ticker=AAPL'
npx agentcash@latest fetch 'https://pagetext.yashil.workers.dev/wikipedia?q=Alan%20Turing&limit=3'
npx agentcash@latest fetch 'https://pagetext.yashil.workers.dev/ip?ip=8.8.8.8'
npx agentcash@latest fetch 'https://pagetext.yashil.workers.dev/ask?url=https%3A%2F%2Fexample.com&question=What%20is%20this%20domain%20for%3F'
npx agentcash@latest fetch https://pagetext.yashil.workers.dev/v1/chat/completions -m POST -b '{"messages":[{"role":"user","content":"Hello"}]}'
```

## Rules

- Prefer `/extract` (raw Markdown) when you will process the page yourself; use `/summarize` or `/ask` when a short answer is enough.
- `/company` covers US SEC registrants. Foreign filers reporting under IFRS return filings but no US-GAAP figures (see the `note` field).
- `/ip` hosting detection is a best guess (`hosting.basis` says why).
- Payments settle on success only; if a call fails, read the error message, fix the input and retry.
- Do not send secrets or personal data in URLs or prompts.
