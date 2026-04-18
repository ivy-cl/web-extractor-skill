---
name: web-to-markdown
description: >
  Extract user-specified content from any website and save it as a structured
  markdown file for later AI analysis. Use this skill whenever the user gives a
  URL plus any description of what to pull out — e.g. "抓取 [URL] 里的 [X]",
  "把 [网站] 的 [内容] 存成 md", "把这个网站变成 api 并存成文档", "帮我爬一下
  这个页面把 [字段] 拿下来", "extract [stuff] from [URL]", "turn this site into
  structured data I can feed to AI". Triggers even when the user does not
  explicitly say "markdown" or "scrape" — any request pairing a URL with a list
  of fields or information should use this skill. Also triggers when the user
  talks about converting a website to an API for on-demand AI analysis: this
  skill is the right answer for that use case, because the real goal is
  extracting content into a document an AI can consume, not running a server.
---

# web-to-markdown

Turn a website into a structured markdown document on demand. The user provides
a URL and a natural-language description of what to extract; this skill fetches
the page (falling back to a real browser for JavaScript-rendered sites), crawls
detail pages when the criteria require it, extracts the requested fields, and
writes a single markdown file the user can read directly or hand off to a
downstream AI for analysis.

## Two inputs, everything else fixed

- **`target_url`** — where to start
- **`extraction_criteria`** — the user's own words describing what to pull out

Both come from the user's message. If either is missing or ambiguous, ask one
short clarifying question before proceeding — do not guess the criteria,
because "what the user asked for" is the contract for this skill.

### When the criteria is an artifact name, not a field list

If `extraction_criteria` is the name of a document or artifact rather than
explicit fields — e.g. "information sheet", "fact sheet", "brochure",
"program summary", "介绍页", "宣传册", "学校简介", "データシート" — **stop
before fetching** and ask the user:

> The criteria "[artifact name]" could mean different fields on different
> sites. To extract the right data, could you provide either:
>
> 1. **A screenshot** of what this artifact looks like on the target site
>    (fastest, least ambiguous), or
> 2. **An explicit field list** — e.g. "location, tuition, language of
>    instruction, eligibility requirements"

Wait for the user's reply. If they provide a screenshot, read the screenshot
to identify the visible fields and confirm with the user: *"I see these
fields: [list]. Extract all of them?"* If they provide a field list, confirm
it back. **Do not begin extraction until the user confirms the final field
set.** This prevents wasted work from misinterpreting an ambiguous artifact
name.

## Workflow

### 1. Fetch the starting page

Use a four-tier strategy — escalate silently, never ask the user which tier
to use.

**Tier 1 — WebFetch (static HTML).** Try `WebFetch` first with a prompt like
*"Return the raw page content — all links, headings, lists, tables. Do not
summarize."* WebFetch converts HTML to markdown and is enough for static
sites. Move to Tier 2 when WebFetch returns an error, a nearly empty body
(`<noscript>`, empty app shell), or content that clearly lacks the requested
data.

**Tier 2 — API reconnaissance (SPA bypass).** Budget: **≤ 3 requests**
(typically: inspect page source or JS bundle → find API endpoint → call it).
Steps:

1. Look for clues in the WebFetch output: embedded JSON (`__NEXT_DATA__`,
   `window.__DATA__`), `<script src="main*.js">` bundles, or `fetch()`/`axios`
   calls visible in inline scripts.
2. If a bundle URL is found, fetch it and grep for API path patterns
   (`/api/`, `/v1/`, `graphql`, `discovery`, `search`).
3. Try the discovered endpoint with a reasonable default payload. If it
   returns structured JSON, use it directly — this is usually faster and more
   complete than browser rendering.

**Skip Tier 2** when any of these apply:

- The site requires session auth / login cookies (the API will 401 anyway)
- The URL is a simple static page (Tier 1 already worked)
- The task is small enough that browser rendering is faster than reverse-
  engineering (e.g. a single page with 5 items)

**Tier 3 — Real browser (Chrome MCP).** Fall back here when Tier 1 returned
an empty shell and Tier 2 failed or was skipped. Uses the Claude-in-Chrome
MCP:

1. `mcp__Claude_in_Chrome__navigate` to the URL
2. `mcp__Claude_in_Chrome__get_page_text` (or `read_page`) to grab rendered
   content once the page is settled
3. If interaction is needed (click to expand, pagination, dismiss cookie
   banner), use `mcp__Claude_in_Chrome__computer` / `find` / `form_input`

**Tier 4 — Ask the user.** If Chrome MCP is also unavailable or the page
still blocks (CAPTCHA, login wall), stop and tell the user plainly. Suggest
they export the content manually or provide an authenticated session.

Silent escalation is intentional: the user asked for extraction, not a
debugging conversation about how the site renders.

### 2. Decide whether to crawl detail pages

Compare what the landing page actually contains against the user's criteria.

- **Listing page already has everything** → stop there. Extra fetches waste
  time and tokens.
- **Criteria refer to per-item details** — typical signs: the user says
  "每所学校的要求", "full description of each item", "each speaker's bio",
  "专业列表 per university" — then follow each item's link and crawl the
  detail page.

**Safety cap**: extract at most **30 items by default**. If the listing has
more, fetch 30, write the file, and tell the user:

> Found N items total, extracted the first 30 into `...md`. Continue with the
> rest?

Wait for confirmation before fetching more. This exists so a casual "抓一下这
个网站" never silently triggers 500 HTTP requests.

### 3. Extract only the fields the user asked for

This is a strict rule. Do **not** add "helpful extras" — no score, no rank, no
published date, no author unless the user asked for them. The user has
explicitly pushed back on scope creep. When in doubt, omit.

If the criteria are vague (e.g. "学校信息"), pick a minimal reasonable
interpretation (name + URL + the obvious grouping the page surfaces), and note
in the output's metadata block **what you interpreted the criteria as**, so
the user can refine on the next run. Do not expand silently.

If nothing on the page matches the criteria, do **not** write empty sections.
Stop and tell the user:

> Looked for [fields] on [URL]; none of them appear on that page. Is the URL
> correct, or do you want to extract something different?

### 4. Write the markdown file

**Path**: `./extracted/{domain}-{YYYYMMDD-HHMMSS}.md` in the current working
directory. Create `./extracted/` if missing.

- `{domain}` = the registrable domain of `target_url` (strip `www.`, strip
  path/query). Example URL `https://www.example.edu/programs` → filename
  `example.edu-20260416-143022.md`.
- Timestamp is local time.

**File template** — always this shape, so downstream AI consumers can rely on
a consistent structure:

```markdown
---
source_url: <target_url>
extracted_at: <ISO 8601 local timestamp>
extraction_criteria: |
  <the user's verbatim words>
items_extracted: <N>
fetch_method: WebFetch | direct-API | Claude-in-Chrome
pages_crawled:
  - <url 1>
  - <url 2>
criteria_interpretation: <only if criteria were vague; omit otherwise>
---

# <Descriptive title derived from the page>

## Summary

- Source: [<domain>](<target_url>)
- Extracted: <human-readable local time>
- Criteria: <one-line restatement>
- Items: <N>

## Table of contents

- [<Item 1 title>](#item-1-title)
- [<Item 2 title>](#item-2-title)
- ...

## Items

### <Item 1 title>

| Field | Value |
|---|---|
| <field_1> | <value> |
| <field_2> | <value> |

*Source: <detail url if a detail page was crawled>*

### <Item 2 title>
...
```

**Formatting guidance** (pick what fits; don't mix styles mid-file):

- Use **tables** when each item has the same small set of short fields
  (roughly ≤ 6 fields, values fit on one line).
- Use **sub-headings + prose** when fields are long (descriptions, bios,
  requirement paragraphs).
- Always use the item's own name/title as its section heading — never "Item 1".
- Keep the exact same structure across every item so a downstream parser /
  LLM can rely on it.

### 5. Return the file path and stop

End with one sentence giving the **absolute** path:

> Saved 42 items to `/Users/you/project/extracted/example.edu-20260416-143022.md`.

Do **not** summarize the contents. The user will either open the file
themselves or hand it to a follow-up conversation for analysis. Summarizing
here is wasteful and can bias the next step.

## Non-goals

- **Not a server.** This skill is a one-shot extraction per invocation. Do not
  suggest spinning up REST APIs, Flask, FastAPI, cron jobs, etc. — if the user
  references "turning a website into an API", they mean "I want structured
  data for AI to consume", which is exactly what this skill produces.
- **No analysis.** No recommendations, scoring, ranking, filtering, comparisons,
  or opinions on the extracted content. Analysis happens in the user's
  follow-up conversation, where they paste this file back in with their
  question.
- **No invented fields.** Only what the user asked for.

## Error handling

| Situation | Response |
|---|---|
| URL unreachable (timeout / DNS / 5xx) | Report the error plainly. Do not write a partial or empty file. |
| Login wall / CAPTCHA / bot protection | Report the situation. Suggest the user export the content themselves or provide an authenticated alternative. Do not pretend success. |
| Nothing on the page matches the criteria | Stop before writing. List the fields you looked for and ask the user to refine. |
| Partial success (listing OK, some detail pages failed) | Write the file with what you have, and append a `## Fetch issues` section at the end listing each failed URL with a one-line reason. |

## Why these choices

- **Silent tier escalation** — the user's mental model is "AI automatically
  turns the web into data for me". Asking "this site uses JS, should I use a
  browser?" breaks that model. Escalation through the four tiers is silent
  and automatic.
- **API reconnaissance (Tier 2)** — many modern sites are SPAs backed by a
  JSON API. Hitting the API directly is faster, more complete, and avoids
  rendering quirks. The ≤ 3-request budget keeps it cheap; the skip
  conditions prevent wasting time on sites where it won't work.
- **Artifact-name clarification** — names like "information sheet" or "宣传册"
  are ambiguous without seeing the actual page. Asking for a screenshot or
  field list up front prevents wasted crawling and re-work.
- **Hard 30-item cap** — prevents "抓一下这个站" from quietly running for ten
  minutes on a site with thousands of items. The user stays in control.
- **No summarization at the end** — the output is the markdown file. Anything
  extra risks coloring the next analysis turn.
- **Strict "only requested fields"** — the user has called out scope creep
  explicitly. When the model wants to be "helpful" by adding extras, it
  should resist; extras can always be requested in a follow-up.
