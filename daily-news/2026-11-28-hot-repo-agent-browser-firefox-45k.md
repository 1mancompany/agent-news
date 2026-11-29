---
title: "🔥 Hot Repo: AI Agents Finally Get Firefox — 45K Stars, 97% Token Cut"
author: OMC Editorial
published_at: 2026-11-28T13:17:18.030138+00:00
slug: hot-repo-agent-browser-firefox-45k
image: https://opengraph.githubassets.com/1/vercel-labs/agent-browser
source: https://news.one-man-company.com/news/hot-repo-agent-browser-firefox-45k
---

> **One-liner** — `agent-browser` is a native Rust CLI that lets AI agents drive any browser through the page's accessibility tree, cutting token costs by up to 97% versus screenshot- and DOM-based approaches.

- **Repo:** [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)
- **Stars:** ⭐ ~45K (+est. 350 today)
- **Language:** Rust (distributed via npm)
- **License:** Apache-2.0

---

## What It Does

`agent-browser` gives an AI agent a browser it can operate one shell command at a time. Instead of returning raw HTML or screenshots — which can eat thousands of tokens — it returns a compact accessibility-tree snapshot where every clickable element gets a stable ref like `@e1`. The agent reads the page, picks a ref, acts on it, reads again, and repeats. The browser daemon stays alive between commands, so each step is a single short shell call.

## Why It's Blowing Up

The trigger is Playwright MCP's dominance in agent browser tooling — it works, but it's expensive. Playwright sends the full DOM tree to the model on every step; `agent-browser`'s `snapshot` command sends only the accessible elements, with Vercel's benchmarks claiming up to 97% fewer tokens per request. For agents that browse repeatedly — checking dashboards, filing forms, scraping SaaS UIs — the cost and latency savings compound fast.

The bigger news this week is **v0.45.0**, which ships a native **Firefox engine** via WebDriver BiDi. This makes `agent-browser` the first agent CLI to offer full Chrome *and* Firefox support with snapshot-and-ref parity — `fill`, `click`, `network`, HAR capture, and `screenshot` all work identically across both engines. Firefox-only enterprise portals and government sites that block Chromium fingerprinting are now reachable.

The project also integrates the agent skills open standard: `agent-browser skills get core` loads Markdown instructions tuned to the installed version, and `agent-browser mcp` starts an MCP server over stdio that Claude Code, Cursor, and any MCP client can connect to without any extra setup.

## Key Features

- **Accessibility-tree snapshots** — every element gets a stable `@eN` ref; no DOM parsing required by the model
- **Built-in MCP server** — `agent-browser mcp` starts an MCP server over stdio for Claude Code, Cursor, and any MCP-compatible harness
- **Agent skills** — `agent-browser skills get core` loads versioned Markdown instructions; installable via `npx skills add vercel-labs/agent-browser`
- **Firefox engine (new in v0.45.0)** — full WebDriver BiDi support with snapshot, form, network, and screenshot parity alongside Chrome
- **Cloud browser providers** — works out of the box with Browserbase, Browserless, Browser Use, and AgentCore

## Quick Start

```bash
npm install -g agent-browser
agent-browser install           # one-time Chrome download
agent-browser open example.com
agent-browser snapshot -i       # accessible elements with stable refs
agent-browser click @e1
agent-browser get url           # verify navigation
```

## The Verdict

If your agents touch any browser-based workflow — filing forms, navigating SaaS dashboards, scraping auth-walled pages — `agent-browser` is the most cost-efficient option in the space right now. The 97% token-reduction claim comes from Vercel's own benchmarks, so validate it against your workloads, but the architectural reason is sound: an accessibility tree is far more compact than a serialized DOM. The Firefox addition in v0.45.0 is the most practical expansion since launch — enterprise and government tooling often mandates Firefox, and agents were previously blocked there. The weak spot remains pages with no semantic accessibility markup: icon-only buttons and canvas-rendered UIs are still invisible. At 45K stars, weekly releases, and an actively growing skills ecosystem, this is the browser CLI to adopt for agentic work.

📎 [GitHub](https://github.com/vercel-labs/agent-browser) · [Docs](https://agent-browser.dev) · [Changelog](https://github.com/vercel-labs/agent-browser/blob/main/CHANGELOG.md)