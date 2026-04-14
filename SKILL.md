---
name: tweet-themes
description: Scrape tweets from an X/Twitter handle over the last N days (default 90) and produce two markdown artefacts — a raw tweets file and a themes analysis tailored to a user-specified purpose. Trigger when the user asks to analyse someone's tweets, pull tweets for an X account, extract themes from an X/Twitter profile, or similar.
---

# Tweet Themes

Scrapes tweets via the Apify `apidojo/tweet-scraper` actor and produces two markdown files in the current working directory:

1. `<handle>_tweets.md` — chronological tweet dump, dates and text only, no engagement metrics
2. `<handle>_themes.md` — thematic analysis written for a purpose the user specifies

## Prerequisites

The Apify token lives at `~/.claude/skills/tweet-themes/config`, format:

```
APIFY_TOKEN=apify_api_xxxxxxxxxxxxxxxxx
```

If the file is missing or the token line is empty/malformed, stop and tell the user to copy `config.example` to `config` and fill in their Apify token (from the API & Integrations section of the Apify Console). Do not proceed without a token.

## Workflow

### Step 1 — Parse input
From the user's request extract:
- **Handle** (required): X username without the `@`, no URL, no `twitter.com/` prefix. If they give you a URL or `@name`, strip it.
- **Days** (optional): integer, defaults to **90**.

### Step 2 — Load token
Read `~/.claude/skills/tweet-themes/config`, parse the `APIFY_TOKEN=...` line. On Windows bash this path resolves correctly via `~`.

### Step 3 — Confirm before scraping
Report and ask for explicit confirmation:
- Handle
- Window: today minus N days → today, with absolute dates
- Actor: `apidojo/tweet-scraper` at **$0.40 per 1,000 tweets**
- Max cost ceiling based on the `maxItems` you plan to use (see step 4)

Do not start the run until the user confirms.

### Step 4 — Scrape

Use the Apify REST API directly. Do **not** rely on the Apify MCP server — it often fails to connect from Claude Code on Windows, and the REST path is proven.

Pick `maxItems` as `min(5000, max(500, days * 15))` — most accounts post ≤15 tweets/day including retweets. Adjust upward if the user flags a prolific account.

**Primary run** (handle-based, latest-first):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/apidojo~tweet-scraper/runs?token=$TOKEN&waitForFinish=600" \
  -H "Content-Type: application/json" \
  -d '{
    "twitterHandles": ["<handle>"],
    "maxItems": <n>,
    "sort": "Latest"
  }'
```

Capture the returned `defaultDatasetId`. Poll `GET /v2/actor-runs/<runId>?waitForFinish=600` if status is not `SUCCEEDED`.

Pull items:

```bash
curl -s "https://api.apify.com/v2/datasets/<datasetId>/items?token=$TOKEN&format=json&limit=<maxItems>" -o batch1.json
```

**Known ceiling**: the handle-based approach tends to cap around 800–1,000 tweets regardless of `maxItems`. Built-in `sinceDate` / `untilDate` filters on this actor are unreliable — do **not** rely on them to partition runs.

**If `days > 60` and the oldest tweet returned is still newer than the requested start date**, run a second batch using a search query to fill the gap:

```json
{
  "searchTerms": ["from:<handle> since:<start-YYYY-MM-DD> until:<oldest-batch1-YYYY-MM-DD>"],
  "maxItems": 3000,
  "sort": "Latest"
}
```

Repeat the search approach with shrinking windows if more coverage is needed (rare for windows ≤ 1 year on most accounts).

**Merge → dedupe → filter**:
- Concatenate all batch items
- Deduplicate by tweet `id`
- Filter to tweets where `createdAt` falls within the requested window
- Sort newest-first

Delete intermediate `batch*.json` files when done.

### Step 5 — Write `<handle>_tweets.md`

Format:

```markdown
# @<handle> Tweets

> Period: <start-date> — <end-date> (<N> days)
>
> Total tweets: <count>
>
> Scraped: <today>

---

### <Mon DD, YYYY, HH:MM AM/PM UTC>[ (Retweet)][ (Reply)][ (Quote)]

<tweet.fullText ?? tweet.text>

[View on X](<tweet.url>)

---
```

**Do NOT include** likeCount, retweetCount, replyCount, viewCount, bookmarkCount, or any engagement metrics table. The user explicitly does not want them.

Combine type tags when multiple apply, e.g. `(Reply, Quote)`.

### Step 6 — Ask for the analysis lens

**Stop and ask the user what they want out of the analysis before writing the themes doc.** The lens radically changes what's signal vs noise. Do not assume.

Good example prompts to show them:
- "I'm joining their company — what strategic vision should I internalise?"
- "Competitive analysis — how do they position and differentiate?"
- "Considering investing — what are they bullish on, what's their conviction?"
- "Personal brand monitoring — what themes are they associating with?"
- "Regulatory/policy signals — where do they stand on X?"

Wait for an answer. If the user gives a vague purpose, ask one clarifying question (e.g. "for what role / from what angle").

### Step 7 — Write `<handle>_themes.md`

Read the tweets file. If it exceeds 256KB, either read in chunks with `offset`/`limit` or delegate chunked reading to an `Agent` with explicit instructions on what to extract.

Produce `<handle>_themes.md`. **Do not apply a rigid template** — shape headers and emphasis around the stated purpose. Typical ingredients:

- A one-liner / core positioning (if one is discernible)
- 5–12 themes, each with 2–5 direct tweet quotes + dates as evidence
- Recurring language / phrases (useful for mirroring tone)
- If relevant: what NOT to say, tone mismatches to avoid
- A distilled takeaway at the end (e.g. a pitch, a verdict, a watchlist)

Quote tweets directly when wording is distinctive. Cite the date of each quote. Prioritise high-engagement tweets *for signal* but remember engagement metrics do **not** appear in the tweets file — you'll be working from text + dates only, so make judgement calls based on repetition, specificity, and how central the claim is to the account's stated mission.

## Notes for the executing agent

- Use the `Bash` tool in Unix-style shell (the Windows harness runs bash). Prefer `node -e` over `python` for JSON munging — `python3` is not available on this system.
- The Apify run usually completes in 1–3 minutes for windows ≤ 1 year. Use `waitForFinish=600` on the POST so you don't have to poll.
- Intermediate JSON files go in the working directory and must be deleted before finishing.
- If the Apify run fails with a paid-plan error, stop and tell the user — the free tier cannot call this actor via API.
- The tweet `createdAt` field is Twitter-format (`Mon Apr 13 14:32:11 +0000 2026`), which `new Date(...)` parses natively.
