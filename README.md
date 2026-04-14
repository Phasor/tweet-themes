# tweet-themes

A Claude Code skill that scrapes tweets from any X/Twitter handle and produces two artefacts:

1. `<handle>_tweets.md` — chronological tweet dump (date + text + link, no engagement metrics)
2. `<handle>_themes.md` — thematic analysis written for a purpose you specify at runtime

## Install

Clone or copy this directory to `~/.claude/skills/tweet-themes/`:

```bash
git clone <repo-url> ~/.claude/skills/tweet-themes
```

Copy the example config and add your Apify API token:

```bash
cp ~/.claude/skills/tweet-themes/config.example ~/.claude/skills/tweet-themes/config
# then edit the config file and paste in your token
```

Get an Apify token from the [API & Integrations section](https://console.apify.com/settings/integrations) of the Apify Console. A paid plan is required — the `apidojo/tweet-scraper` actor does not run on the free tier. Cost is ~$0.40 per 1,000 tweets.

## Use

In any Claude Code session, say something like:

- *"Pull tweets from @VitalikButerin for the last 90 days and extract themes"*
- *"Analyse @jack's X over the past 30 days"*
- *"Get the last 6 months of tweets from @pmarca"*

Claude will load the skill automatically, confirm the cost before scraping, ask you the analytical lens before writing the themes doc, and place both files in your current working directory.

## Files

- `SKILL.md` — the instructions Claude follows
- `config.example` — template for your Apify token
- `config` — your actual token (gitignored, create from `config.example`)
- `.gitignore` — excludes `config` and generated `*_tweets.md` / `*_themes.md` outputs
