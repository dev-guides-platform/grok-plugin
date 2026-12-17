# DevGuides Plugin for Grok

Connect **Grok** and **Grok Build** to **[DevGuides](https://www.devguides.com)** (`https://www.devguides.com/api/mcp`) — a library and authoring studio for practical software engineering field guides written in clean GitHub Flavored Markdown.

Search and read published guides, author and revise private Markdown drafts in DevGuides Studio, upload cover banners, diagrams, and short animations, query account-scoped Studio readership analytics and reader discussions, and publish reviewed revisions.

---

## Installation

In **Grok Build**, open `/plugin`, search for **devguides**, and install.

On first connection, Grok opens the DevGuides OAuth 2.1 consent screen in your browser (`https://www.devguides.com/account/connect`). Sign in with your DevGuides account, click **Enable all** (or select individual scopes), and click **Allow access**. No API keys or secrets are stored in `.mcp.json` or pasted into chat.

---

## Included Components

- **Hosted MCP Server (`devguides`)** — `https://www.devguides.com/api/mcp` (`http` / Streamable HTTP, OAuth 2.1 + PKCE + CIMD).
- **Skill (`devguides`)** — Authoring workflow, presigned media upload flow, and revision-gated publishing guardrails.
- **Slash Commands (`commands/`)**:
  - `search-guides` — Search published engineering guides and summarize canonical Markdown patterns.
  - `draft-guide` — Create a private Markdown draft in DevGuides Studio with a hands-on `Lab:` exercise and return its Studio review link.
  - `studio-analytics` — Report 7-day/14-day views, reading-depth completion, top guides, and reader discussion comments.

---

## MCP Tools & OAuth Scopes (18 Author Tools)

Every tool carries MCP safety annotations (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) so Grok distinguishes read-only lookups from Studio writes and live publication:

| Scope | Tools | Capabilities |
| --- | --- | --- |
| `guides:read` | `search_guides`, `read_guide`, `public_stats` | Search published guides by topic/keyword, read exact stored GitHub Flavored Markdown with canonical URLs, and inspect catalog counts. |
| `drafts:read` | `list_drafts`, `read_draft` | List and read your private unpublished Studio drafts and `editUrl` review links. |
| `drafts:write` | `create_draft`, `update_draft` | Create and update private Studio drafts with UUID `idempotencyKey` and `expectedRevision` optimistic concurrency protection. |
| `media:upload` | `begin_media_upload`, `finish_media_upload`, `import_media_from_url` | Upload static images (PNG/JPEG/WebP ≤ 3 MiB) and short animations (MP4/WebM ≤ 10 MiB), or import directly from a public HTTPS URL. |
| `guides:publish` | `publish_draft` | Publish an explicitly approved draft revision to a live canonical URL. |
| `revisions:read` | `list_guide_revisions`, `read_guide_revision` | Inspect pending private working copies of already-published guides. |
| `revisions:write` | `save_guide_revision` | Save edits to a published guide's private working copy without modifying the live page. |
| `revisions:read` + `guides:publish` | `publish_guide_revision` | Release an explicitly approved working-copy revision to the live guide URL. |
| `analytics:author` | `author_analytics`, `author_guide_metrics`, `author_activity` | Query 7-day/14-day view velocity, signed-in and guest reading-depth completion, reaction breakdowns, share counts, per-guide rankings, and reader comments. |

---

## Example Prompts

- *"Search DevGuides for a guide on remote MCP OAuth 2.1 servers and summarize its PKCE architecture."*
- *"Create a private DevGuides Studio draft on Postgres row-level security with a hands-on Lab section and share the Studio review link."*
- *"Check my DevGuides Studio analytics, rank my published guides by interactions, and summarize recent reader comments."*

---

## Authentication, Network Endpoints & Security

This plugin ships **no shell hooks (`hooks.json`), no local binaries, and no `postinstall` scripts**, and it requests **no local filesystem secret access**. All operations execute over authenticated HTTPS against DevGuides' first-party endpoints:

- `https://www.devguides.com/api/mcp` — Hosted Streamable HTTP MCP endpoint (`Authorization: Bearer <access_token>`).
- `https://www.devguides.com/.well-known/oauth-protected-resource/api/mcp` & `https://www.devguides.com/.well-known/oauth-authorization-server` — RFC 9728 / RFC 8414 OAuth 2.1 discovery metadata (`client_id_metadata_document_supported: true`, `code_challenge_methods_supported: ["S256"]`).
- `https://www.devguides.com/account/connect` & `https://www.devguides.com/api/oauth/token` — Browser consent screen and PKCE token exchange.
- First-party presigned object-storage `uploadUrl` (returned only when `begin_media_upload` is invoked with `media:upload` scope).

Connected sessions can be inspected or revoked anytime at [Account → Connected clients](https://www.devguides.com/account#connections-heading).

---

## Documentation, Support & License

- **Documentation:** [Connect to DevGuides](https://www.devguides.com/docs/connect) · [MCP Tool Reference](https://www.devguides.com/docs/tools)
- **Support:** [devguides.com/support](https://www.devguides.com/support) (`support@devguides.com`)
- **Policies:** [Privacy Policy](https://www.devguides.com/privacy) · [Terms of Service](https://www.devguides.com/terms)
- **License:** Plugin files are distributed under the [MIT License](LICENSE) (`Copyright (c) 2026 WellSpun LLC`).
