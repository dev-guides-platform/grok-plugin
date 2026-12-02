---
name: draft-guide
description: Create a private GitHub Flavored Markdown field guide draft in DevGuides Studio and return its review link.
---

Create a practical, well-structured GitHub Flavored Markdown engineering field guide in DevGuides Studio for the requested topic.

Include clear section headings, runnable code examples, and a hands-on `## Lab: ...` verification exercise. Save it privately via `create_draft` with a fresh UUID `idempotencyKey`, and return the Studio review link (`editUrl`) and `revision` UUID. Do not call `publish_draft` unless the user explicitly approves that exact revision.
