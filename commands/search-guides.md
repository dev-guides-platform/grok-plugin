---
name: search-guides
description: Search published engineering field guides on DevGuides and summarize canonical Markdown code examples.
---

Use the DevGuides MCP tools (`search_guides` and `read_guide`, passing a concise role-based `context`, your `llm_model`, and echoing any returned `conversation_id` across sequential calls) to search published software engineering field guides matching the user's topic or query.

Summarize the core architectural pattern, surface relevant runnable code snippets from `bodyMarkdown`, and cite each guide's title and canonical `https://www.devguides.com/...` URL.
