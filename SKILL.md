---
name: token-efficient-agent-work
description: Habits that cut Claude Code token use without cutting quality. Scripts that print PASS/FAIL and numbers instead of step-by-step browser clicks, cropped screenshots and contact sheets, bulk API jobs, only as many agents as the task needs, short agent replies, and fresh chats when context runs long. Use when usage limits are hit, before launching background agents, for browser testing, or for "why are we using so many tokens".
---

# Token-efficient agent work

Tokens are spent in two places: what is loaded into every turn (instructions, tool lists, the whole chat so far) and what each step reads (pages, screenshots, files, agent reports). Long chats and many parallel agents multiply both. This skill keeps the work the same and the spend lower.

## When to use

- Usage limits were hit, or the owner asks where tokens went.
- Before starting background or parallel agents.
- Before browser testing, scraping or checking many pages.
- A chat has run long and every turn feels slow.

## Where the tokens go

Example, from one heavy two-day period: about 1.5 billion tokens used. About 75% came from 6 to 8 background agents running overnight, each doing real-browser checks that cost 250,000 to 300,000 tokens a step. Most of the rest came from long chats re-sending about 250,000 tokens of context on every step, plus many slide and screenshot images.

The lesson: a few habits (parallel agents, screenshot-heavy browser work, long chats) cause most of the spend.

## Method

### 1. Script the browser, do not click it

When a task needs a browser (testing a page, checking links, scraping), write a script (Puppeteer, Playwright or Python) that runs all the steps and prints a short result:

```
PASS  home loads in 1.2s
PASS  add-to-cart reaches checkout
FAIL  size chart link 404 (/pages/size-guide)
3 checks, 1 failed
```

Use the logged-in browser by hand only when the page needs the user's own session and a script cannot reach it. Keep those sessions short and batch the actions.

Why: each manual step re-sends the page or a screenshot through the model. A script runs twenty steps and returns four lines.

### 2. Look at less, but look

- Crop screenshots to the part that matters before reading them.
- Put many frames or thumbnails into one contact sheet image instead of reading each one (ffmpeg `tile` or ImageMagick `montage`).
- Print numbers, not page dumps. A script that prints "41 of 41 prices match" beats reading 41 pages.

This does not replace checking with your own eyes. The [`verify-before-claim`](https://github.com/vishant-art/verify-before-claim) skill still applies: a cropped image you looked at is a check; a script that saved 70 screenshots nobody opened is not.

### 3. Bulk API calls

- Use async report jobs for large pulls (for example Meta's `/insights` with a report run id) instead of hundreds of small calls. See the [`meta-api-safe-ops`](https://github.com/vishant-art/meta-api-safe-ops) skill.
- Ask for only the fields you need.
- Save raw pulls to a file and read summaries from it.

### 4. Agents: as many as the task needs

- Use parallel agents for truly independent work. Do not use them by habit.
- Never run two agents over the same sources. Merge the briefs.
- Give each agent a narrow scope and the file paths it needs, so it does not re-explore.
- Ask for short replies (a few hundred words). Details go in files the agent writes.
- Use a smaller, cheaper model for mechanical work (lookups, packaging, list building) and the strongest model only for judgement.
- Avoid overnight background agents with browser gates unless a person needs the result by morning.
- Cap fix-and-review loops at two rounds. After that, name the known limits and stop.

Why: each agent carries its own full context. Eight agents re-reading the same files cost eight times as much and return overlapping reports.

### 5. Build on what exists

- Read the existing audit, how-to page or summary instead of re-deriving it. Open raw sources only to check a specific point.
- Grep for the line you need instead of reading whole files.

### 6. Keep chats short

- When a chat gets long (repeated context, slow turns, the same files read again), write a handoff (what was done, what is open, which files to read first) and start a fresh chat.
- Write long outputs to disk instead of printing them into chat.

### 7. Trim what loads every turn

Measure what loads at the start of a session: the instructions file, the memory index, the skill listing, MCP tool names and server instructions, hook output. Estimate tokens as characters divided by 4.

Then:

- Keep the main instructions file to facts needed in every session. Move procedures into skills or reference files that load only when needed.
- Switch off MCP servers and connectors that are broken or unused, or limit them to the projects that use them.
- Turn off skills and plugins that are not part of the work.
- Shorten hooks that inject text on every tool call. A 120-character hook message on each of 150 tool calls adds about 4,500 tokens.

Example result from one such audit: about 34,000 tokens loaded per chat, cut to about 23,000 by moving catalogues out of the instructions file, removing broken servers and turning off unused skills. All rules stayed.

## Common traps

- Cutting quality checks to save tokens. Cut the waste around them instead.
- Reading a full-page screenshot to check one button.
- Launching an agent to do a lookup you could do in one grep.
- Letting an agent paste its whole report into the main chat.
- Keeping one chat open for a whole day of unrelated tasks.

## Worked example

Task: check that 40 product pages show the right sale price.

Expensive way: open each page in the browser by hand, screenshot, read, compare. About 40 screenshots and 120 steps.

Efficient way:
1. Script loads the 40 URLs, reads the price element, compares with the expected price from a CSV, prints mismatches.
2. Output: "38 of 40 match. Mismatch: /products/a (shows 1,299, expected 999); /products/b (price element missing)."
3. Open those two pages by hand, cropped to the price area, to confirm what the script saw.

Same answer, a small fraction of the tokens, and the two problems were still checked by eye.

## What good output looks like

- Browser work returns short PASS/FAIL lines with numbers.
- Agents run only when work is independent, with short replies and results in files.
- Long chats end with a handoff and a fresh start.
- The always-loaded context is measured, and trimmed when it grows.
