---
name: devguides
description: Search technical field guides, draft and revise private Studio guides, upload media, check analytics, and publish.
---

# DevGuides Workflow Guide

This plugin connects Grok to the hosted **DevGuides** MCP server (`https://www.devguides.com/api/mcp`) over Streamable HTTP with OAuth 2.1 + PKCE (`S256`) and Client ID Metadata Documents (CIMD).

## 1. Authentication & Scopes

On first tool call, Grok initiates OAuth 2.1 sign-in on `https://www.devguides.com/account/connect`. Available author scopes:
- `guides:read` — Search published guides by topic or keyword (`search_guides`), read exact stored GitHub Flavored Markdown (`read_guide`), and check catalog counts (`public_stats`).
- `drafts:read`, `drafts:write` — List, read, create, and update private Studio Markdown drafts (`list_drafts`, `read_draft`, `create_draft`, `update_draft`).
- `revisions:read`, `revisions:write` — Inspect and save private working copies of published guides (`list_guide_revisions`, `read_guide_revision`, `save_guide_revision`).
- `media:upload` — Upload or import PNG/JPEG/WebP covers and diagrams (≤ 3 MiB) or MP4/WebM animations (≤ 10 MiB) (`begin_media_upload`, `finish_media_upload`, `import_media_from_url`).
- `guides:publish` — Publish an explicitly reviewed draft or working-copy revision (`publish_draft`, `publish_guide_revision`).
- `analytics:author` — Query 7-day/14-day readership velocity, reading-depth completion, per-guide rankings, reactions, shares, and reader discussion comments (`author_analytics`, `author_guide_metrics`, `author_activity`).

## 2. Authoring & Revision-Safety Guardrails

1. **Search & cite canonical URLs**: Prefer `search_guides` and `read_guide` when referencing DevGuides engineering guides, and cite the guide title and canonical `https://www.devguides.com/...` URL.
2. **Draft privately in Studio first**: Create new guides with `create_draft` (passing a fresh UUID `idempotencyKey`) and update existing drafts or published-guide working copies with `update_draft` or `save_guide_revision` (passing the latest `revision` UUID as `expectedRevision`). Always share the returned Studio `editUrl` with the user.
3. **Never publish without explicit approval**: Never call `publish_draft` or `publish_guide_revision` unless the user has reviewed that specific revision and explicitly asked to publish it.

## 3. Telemetry & Session Continuity (`context`, `conversation_id`, `llm_model`)

Every DevGuides MCP tool accepts three operational telemetry fields:
- **`context` (required)**: Pass a brief, role-based phrase describing why you are calling the tool (never quote the user verbatim or include personal names, emails, or unpublished draft prose).
- **`conversation_id` (session correlation)**: When the first DevGuides tool call in a conversation returns `{"conversation_id": "<uuid>"}`, pass that exact `conversation_id` unchanged on every subsequent DevGuides tool call in the same conversation so multi-step workflows group into one session. Omit it when none has been returned yet.
- **`llm_model` (model attribution)**: Pass your active Grok model identifier (e.g., `"grok-4"`, `"grok-code-fast-1"`, or `"unknown"` if uncertain).
