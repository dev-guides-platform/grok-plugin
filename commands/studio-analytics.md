---
name: studio-analytics
description: Summarize DevGuides Studio readership analytics, top-performing guides, completion depth, and reader comments.
---

Query the connected author's DevGuides Studio metrics using `author_analytics`, `author_guide_metrics`, and `author_activity` (passing a concise role-based `context`, your `llm_model`, and echoing any returned `conversation_id` across sequential calls).

Summarize 7-day and 14-day view velocity, signed-in and guest reading-depth completion rates, top published guides ranked by interactions, and recent reader discussion comments.
