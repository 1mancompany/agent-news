---
title: "🔥 Hot Repo: This Zero-Dep MCP Plugin Cuts Google Agent Token Costs 31%"
author: OMC Editorial
published_at: 2026-12-01T13:15:35.413116+00:00
slug: hot-repo-agy-fast-zero-dep-antigravity-31pct
image: https://opengraph.githubassets.com/1/INK-Q/agy-fast
source: https://news.one-man-company.com/news/hot-repo-agy-fast-zero-dep-antigravity-31pct
---

> **One-liner** — agy-fast is a zero-dependency MCP plugin for Google Antigravity that eliminates four specific structural bottlenecks in real coding sessions, cutting LLM turn count by 34% and billable token costs by 31% — no changes to your code or workflow required.

- **Repo:** [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)
- **Stars:** ⭐ 3,050 — all 12 days since Nov 19 launch
- **Language:** TypeScript
- **License:** MIT

---

## What It Does

agy-fast is an MCP server and startup hook that runs as a persistent local process alongside Google Antigravity (the CLI `agy`, Desktop 2.0, and IDE). On session start, it injects a compressed workspace snapshot — repo tree, git state, scripts — under 1.5 KB in ~40 ms, so the agent skips its usual first-three-turns directory crawl. During coding, five composite MCP tools replace chains of native `run_command` and `read_file` calls: batch search across 20 patterns at once, atomic multi-file edits with verification, parallel build/test execution, and a quick symbol outline that skips full file reads. Everything runs locally in under 2 ms.

## Why It's Blowing Up

The README landed differently from most performance plugins because it opened with hard numbers from real work. The author analyzed **55 actual Antigravity coding sessions**, 8,446 LLM turns, and 55+ hours of active time before writing a line of optimization code.

The key finding: **79% of a median Antigravity turn is dead time waiting for the first token**, with a ~6.1 s median TTFT. And 68% of turns emit fewer than 700 tokens — meaning most round trips burn 6–8 seconds of pure overhead to deliver less than a paragraph. The fix is batching: agy-fast averages 4.89 logical operations per MCP call in main sessions and 5.95× in subagents, slashing unnecessary turn cycles without changing model behavior or bypassing Antigravity's safety evaluations.

In subagent mode the savings compound harder: **-58.8% LLM turns** and **-54% billable token quota per action**. For multi-agent pipelines that chain dozens of Antigravity subagents, that's the difference between a task being affordable or not.

## Key Features

- **`batch_search`** — runs up to 20 ripgrep patterns in one MCP call, replacing serial `run_command` round trips
- **`apply_edits`** — applies up to 50 diff hunks across files with built-in `verify` in a single tool call
- **`SessionStart` hook** — ≤1.5 KB workspace digest injected in ~40 ms, eliminating cold-start exploration turns
- **Inline output cap** — hard 8.8 KB UTF-8 limit prevents Antigravity's `output.txt` disk-spill extra turns
- **Offline benchmark CLI** — analyze your own `transcript.jsonl` to measure before/after on your actual codebase

## Quick Start

```bash
npx -y agy-fast install
```

## The Verdict

If you use Google Antigravity — CLI, Desktop 2.0, or IDE — this is the first plugin that justifies its overhead with disclosed methodology and sensitivity tables, not vendor marketing. The -34% turn reduction on main sessions translates directly to wall-clock time and API bills; the -59% in subagent mode changes whether complex multi-agent tasks are worth running at all. The limitation is narrow by design: this is Antigravity-only, with no equivalent for Claude Code, Codex, or Cursor. And at v0.2.x, rough edges remain. But for Antigravity power users who pay attention to token costs, it's the most data-backed plugin in the ecosystem right now.

📎 [GitHub](https://github.com/INK-Q/agy-fast) · [npm](https://www.npmjs.com/package/agy-fast) · [Changelog](https://github.com/INK-Q/agy-fast/blob/main/CHANGELOG.md)