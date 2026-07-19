---
name: hermes-tweet
description: "Native Hermes Agent plugin for X/Twitter search, account reads, posting, replies, likes, retweets, follows, DMs, monitors, webhooks, draws, extraction jobs, media, and trend reads through Xquik."
allowed-tools: [tweet_explore, tweet_read, tweet_action]
license: MIT
metadata:
  version: 0.1.8
  author: Burak Bayır (@kriptoburak), Xquik
  keywords: [hermes-tweet, x, twitter, social, xquik, hermes-plugin, automation]
  github:
    repository: https://github.com/Xquik-dev/hermes-tweet
  pypi: https://pypi.org/project/hermes-tweet/
---

# Hermes Tweet

Hermes Tweet is a native Hermes Agent plugin for X/Twitter automation through Xquik.
Use it when a Hermes session needs current social context, authenticated account reads,
or explicit operator-approved account actions.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.

## Install

Recommended Hermes plugin install:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

PyPI install into an existing Hermes Python environment:

```bash
uv pip install --python ~/.hermes/hermes-agent/venv/bin/python hermes-tweet
hermes plugins enable hermes-tweet
```

Hermes prompts for `XQUIK_API_KEY` during interactive install. For non-interactive
installs, set it in the runtime environment or `~/.hermes/.env` before calling
read tools.

## Tool Model

| Tool | Purpose |
|------|---------|
| `tweet_explore` | Search the bundled endpoint catalog. No network call or key required. |
| `tweet_read` | Call catalog-listed read-only endpoints. Requires `XQUIK_API_KEY`. |
| `tweet_action` | Call write-like or private endpoints. Requires `XQUIK_API_KEY` and `HERMES_TWEET_ENABLE_ACTIONS=true`. |

Use `tweet_explore` first, then call `tweet_read` or `tweet_action` with a
concrete `/api/v1/...` catalog path. Keep action calls explicit and approval-gated.

## Safe Defaults

- `tweet_explore` stays available without credentials.
- `tweet_read` stays hidden until `XQUIK_API_KEY` is configured.
- `tweet_action` stays hidden unless `HERMES_TWEET_ENABLE_ACTIONS=true`.
- Tool arguments never accept credentials. Set secrets only in the runtime environment.
- If `~/.hermes/.env` changes during an active session, run `/reload` or restart
  gateway and cron sessions before using the plugin again.

## Good Fits

- Social listening and launch monitoring
- Creator, brand, and market research
- Support triage from public mentions and timelines
- Giveaway and community audits
- Controlled publishing from reviewed Hermes sessions
- Remote gateway teams that keep credentials on the runtime host

## References

- Repository: https://github.com/Xquik-dev/hermes-tweet
- PyPI: https://pypi.org/project/hermes-tweet/
- Hermes Agent: https://github.com/NousResearch/hermes-agent
