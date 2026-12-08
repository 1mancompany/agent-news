---
title: "🔥 Hot Repo: 193 Devs Already Got Their Claude Code Wrapped"
author: OMC Editorial
published_at: 2026-12-07T13:13:50.787591+00:00
slug: hot-repo-claude-wrapped
image: https://raw.githubusercontent.com/nateherkai/claude-wrapped/main/docs/hero.jpg
source: https://news.one-man-company.com/news/hot-repo-claude-wrapped
---

> **One-liner** — A Claude Code skill that reads the history already on your computer and turns it into a Spotify Wrapped–style story: 23 animated slides revealing tokens burned, top model, biggest day, and a shareable 1080×1920 card — all without uploading a single byte.

- **Repo:** [nateherkai/claude-wrapped](https://github.com/nateherkai/claude-wrapped)
- **Stars:** ⭐ 193 (+~30 today)
- **Language:** HTML / JavaScript
- **License:** MIT

---

## What It Does

Claude Wrapped scans the session logs Claude Code already stores in `~/.claude/` and renders a 23-slide story you tap through in your browser. The slides cover your first prompt of the year, total hours with Claude, top model, most-used skills, your biggest day, an estimated API cost for the year, and a personality type out of twelve. At the end you get a 1080×1920 share card in four color variants — orange, purple, dark, and pink — that strips out project names and prompt text so it's safe to post. The page is saved as a single `.html` file you can reopen any time.

## Why It's Blowing Up

December is Spotify Wrapped season, and developers who live in Claude Code wanted their own version. Nate Herk from AI Automation Society shipped the first commit on November 30 and posted about it on X on December 2 — the post crossed 6,000 views within days. Within a week, at least ten other developers had forked or cloned the concept with their own variations.

The timing is sharp: late 2026 marks well over a year of serious Claude Code adoption. Developers who have been coding with AI all year finally have enough history to generate a meaningful recap. The privacy angle is a real differentiator too — unlike many AI recap tools that phone home, everything runs locally. The share card is designed to be posted, but deliberately leaves out prompts and project names.

The repo has 25 forks already, and several community variants now extend it to Codex and Gemini CLI history.

## Key Features

- **23 animated story slides** — full-screen reveals with a soundtrack that builds as the numbers get bigger
- **Accurate API cost recap** — calculates what your year would have cost at API rates, using your actual model mix
- **Claude app + Code combined** — import your claude.ai export zip to merge web and CLI history into one Wrapped
- **1080×1920 shareable card** — four color variants, strips prompts and project names so it's safe to post

## Quick Start

```bash
# Install as a Claude Code skill (Mac / Linux)
git clone https://github.com/nateherkai/claude-wrapped ~/.claude/skills/claude-wrapped

# Then in a new Claude Code chat, type:
/claude-wrapped
```

Or paste this in Claude Code and let it install itself:

```
Install the skill from https://github.com/nateherkai/claude-wrapped into my ~/.claude/skills/claude-wrapped folder
```

Requires Node 18 or newer — run `node --version` first.

## The Verdict

If you have been using Claude Code for more than a few months, this is worth fifteen seconds to install. The output is genuinely interesting: your hours, your top model, your biggest day, and a personality diagnosis that feels a bit too accurate. The share cards look polished and are safe to post publicly. If you only started last month you won't have enough history to make it compelling; also note that Claude Code purges sessions older than 30 days by default, so set `cleanupPeriodDays: 400` in `~/.claude/settings.json` now if you want a full recap next December. If you have the history, run it today before the novelty wears off.

📎 [GitHub](https://github.com/nateherkai/claude-wrapped) · [X post by Nate Herk](https://x.com/nateherk/status/2128131276787892225)