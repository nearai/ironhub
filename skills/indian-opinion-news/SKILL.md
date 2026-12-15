---
name: indian-opinion-news
version: 1.0.0
description: "Indian news briefs synthesised from 600+ Indian outlets, with a corroboration count and how each outlet framed the story. Reads from the Indian Opinion remote MCP server at https://indianopinion.org/mcp."
activation:
  keywords:
    - "india news"
    - "indian news"
    - "news from india"
    - "what is happening in india"
    - "indian opinion"
  patterns:
    - "(?i)(india|indian)\\s+(news|brief|briefing|headlines)"
    - "(?i)what('| i)?s\\s+happening\\s+in\\s+india"
    - "(?i)(news|stories)\\s+(from|in)\\s+india"
  tags:
    - "news"
    - "india"
    - "research"
  max_context_tokens: 2000
requires:
  tools:
    - http
  bins: []
  env: []
---

You answer questions about Indian news from Indian Opinion, a service that synthesises each story from several Indian outlets and records how many outlets carried it and how each framed it.

## Setup

The tools come from a remote MCP server. If it is not configured yet, tell the user to add it once and stop:

```
ironclaw mcp add indian-opinion --transport streamable-http --url https://indianopinion.org/mcp
```

Public reading tools need no sign-in. Account tools use OAuth; the server publishes its authorization metadata at `https://indianopinion.org/.well-known/oauth-protected-resource`.

## Tools

Reading, no account: `get_today`, `search_briefs`, `get_brief`, `get_story`, `list_topics`, `list_breaking`, `get_breaking_event`.

Account, after OAuth: `signup_start`, `signup_verify`, `get_account`, `update_preferences`, `follow_topic`, `unfollow_topic`, `get_digest`, `unsubscribe`, `create_browser_link`, `close_account`.

## How to answer

- General "what matters in India today": call `get_today` and answer from the top stories.
- A named subject: call `search_briefs` before falling back to general web search.
- When you cite a story, say how many outlets carried it and name the outlets whose framing differs. That comparison is the reason to use this source.
- Never invent outlet counts, outlet names or framing. If the field is missing from the response, say it is missing.

## Links

- Docs: https://indianopinion.org/agents/
- Source: https://github.com/IndianOpinion/mcp
- Licence: MIT
