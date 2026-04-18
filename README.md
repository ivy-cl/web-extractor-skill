# web-extractor-skill

A Claude Code skill that extracts user-specified content from any website and saves it as a structured markdown file — ready for AI analysis.

Give it a URL + what you want to extract. It handles the rest: fetching, JS rendering, SPA API discovery, detail-page crawling, and structured output.

## Quick start

### Install

Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/web-to-markdown
cp SKILL.md ~/.claude/skills/web-to-markdown/SKILL.md
```

### Use

In Claude Code, just describe what you want:

```
extract all university names and requirements from https://example.edu/programs
```

```
抓取 https://example.com/products 里的所有产品名称和价格
```

```
把这个网站的内容变成结构化文档：https://example.org/speakers
```

The skill triggers automatically — no slash command needed.

## How it works

**Two inputs, everything else automatic:**

| Input | Description |
|---|---|
| `target_url` | The starting URL |
| `extraction_criteria` | Natural-language description of what to pull out |

**Four-tier fetch strategy** (escalates silently):

1. **WebFetch** — static HTML, fastest path
2. **API reconnaissance** — discovers and calls the SPA's underlying JSON API (≤ 3 probe requests)
3. **Chrome browser** — full JS rendering via Claude-in-Chrome MCP
4. **Ask user** — when all automated paths fail (CAPTCHA, login wall, etc.)

**Smart clarification:** When the extraction criteria is an artifact name (e.g. "information sheet", "brochure", "宣传册") rather than explicit fields, the skill asks for a screenshot or field list before starting — prevents wasted work from misinterpreting ambiguous names.

## Output

Files are saved to `./extracted/{domain}-{YYYYMMDD-HHMMSS}.md` with:

- YAML frontmatter (source URL, timestamp, criteria, fetch method)
- Summary section
- Table of contents
- Structured items with consistent field layout

Example output structure:

```markdown
---
source_url: https://example.edu/programs
extracted_at: 2026-04-16T14:30:22
extraction_criteria: |
  all university names and requirements
items_extracted: 38
fetch_method: direct-API
---

# Exchange Programs — Example University

## Items

### Boston College

| Field | Value |
|---|---|
| Location | Boston, United States |
| Terms | Semester 1, Semester 2 |
| Requirements | WAM 65% |

### University of Michigan
...
```

## Design principles

- **No scope creep** — extracts only what you asked for, never adds "helpful" extra fields
- **No analysis** — the output is raw structured data; analysis happens in your follow-up conversation
- **Not a server** — one-shot extraction, no REST APIs or cron jobs
- **30-item safety cap** — asks before fetching more to prevent runaway crawling

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI or IDE extension)
- Optional: [Claude-in-Chrome MCP](https://chromewebstore.google.com/detail/claude-in-chrome/) for JS-heavy sites

## Portability

This skill is built for Claude Code's skill format. The workflow text is portable to other AI tools (GPT, Gemini, Kimi) as a system prompt, but the tool calls (`WebFetch`, Chrome MCP) would need manual replacement with each platform's equivalents.

## License

[MIT](LICENSE)
