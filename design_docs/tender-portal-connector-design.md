# Tender portal connector plugin — design

- **Slug:** `tender-portal-connector`
- **Status:** spec — approved by Sasha 2026-12-12 (option "a": generic plugin, nothing internal)
- **Author:** Cowork (orchestrator), 2026-12-12
- **Target repos:** this repo only — single-repo feature, so this file is also the feature record
- **Release:** next shared version after `v0.1.2` (see D6)

## 1. Problem

A team runs a tender portal: a web app that stores public tenders with their documents, assessments and the team's progress, and exposes a remote MCP server so agents can write into it. Today each person who wants an agent to write there (in Claude Code or Cowork) has to wire the connector by hand: find the URL, paste a shared access key into a command or a dialog, and learn from scratch how the tools are meant to be used (read the format first, name the writer, send large files through an upload link rather than inline). Pasting the key by hand has already leaked it once into a chat screenshot.

We want one plugin in this marketplace that connects Claude Code and Cowork to such a portal and teaches the agent how to use its tools, without the key ever being typed into a chat or stored in this repository.

## 2. Decisions (Sasha, 2026-12-12)

| # | Decision | Alternative rejected | Why |
|---|---|---|---|
| D1 | **Generic plugin, nothing internal.** This repo is public (ADR 0001): no portal hostname, company name, customer, partner, person or internal process rule goes into `plugins/`. | a plugin carrying the team's URL and lead-handling rules | Anything committed here is world-readable. Internal rules stay where the team keeps them today, outside this repo. |
| D2 | **Both the server URL and the access key are `userConfig`**, the key `sensitive: true`; no default URL. The plugin's MCP server entry is a remote `http` server whose `url` and `Authorization` header (`Bearer <key>`) are filled from those values. | URL hard-coded; key in an env var the user sets | Keeps the hostname out of the repo (D1); Claude Code prompts once and keeps the key in its credential store, not in `settings.json` or a chat. |
| D3 | **One skill: how to work with the portal's tools.** It covers: call `get_schema` first and write records in that format; every write carries a `writer` name of the form `<surface>:<agent>` that lands in the portal's change log; check for an existing record (`list_tenders`/`get_tender`) before creating one; original documents go through `create_upload_link` + upload + `attach_document`, inline content only for small files or extracted text; read long documents in pages with `read_case_text`; never paste the access key into a chat or a file. Wording stays generic (D1). | no skill, tools only | The tools' correct order and limits are not obvious from their names; the leak in §1 came from doing this by hand. |
| D4 | **New plugin, installed into both products.** A third plugin next to `delivery-orchestrator` and `delivery-executor`, usable in Claude Code and in Cowork. | adding it to an existing plugin | The existing two are split by tool (ADR 0002) and are about delivery, not about a data portal. |
| D5 | **Cowork is verified, not assumed.** The documentation describes `userConfig` substitution into remote MCP `headers` for Claude Code; for Cowork it doesn't. The builder checks whether a Cowork install prompts for the values and sends the header. If it doesn't, the plugin README says so and names the fallback (an organization Owner adds the same server as a custom connector with a request header), and the skill still loads in Cowork. | promise Cowork support blind | Avoids shipping a connector that silently fails in one product. |
| D6 | **Versioning per ADR 0005:** all plugins and `metadata.version` share the next version and one repo tag. The paused `delivery-branch-and-pause` feature takes the version after this one when resumed (versions follow release order, as in `repo-local-docs` D13). | independent version for the new plugin | ADR 0005 is the standing rule; changing it needs its own ADR. |

## 3. Contracts & integrations (this repo)

**Provides:** a plugin in the `digiteam` marketplace with one MCP server entry and one skill (D2, D3).

**Consumes:**

| Counterparty | Kind | Shape | Auth | Errors |
|---|---|---|---|---|
| A tender portal's remote MCP server (URL supplied by the user) | MCP over streamable HTTP | Tools the skill relies on: `get_schema`, `upsert_tender`, `get_tender`, `list_tenders`, `attach_document`, `create_upload_link`, `save_assessment`, `set_award`, `read_case_text`, `get_file_link`. Every write tool takes `writer` (pattern `^[a-z][a-z0-9-]*:[a-z0-9][a-z0-9._-]*$`). `create_upload_link` returns `{upload_id, url, expires_at, method: "PUT", headers}`; `attach_document` takes exactly one of `content_base64`, `content_text`, `upload_id`. | `Authorization: Bearer <key>` on every request | JSON `{error: {code, message}}`; `UNAUTHORIZED` on a missing/wrong key |

## 4. Acceptance criteria

1. `claude plugin validate` passes (no warnings) for the new plugin and the marketplace; the generic-wording check finds no portal hostname, company, customer or person names under `plugins/` (extend the existing grep to the new plugin).
2. In Claude Code: installing the plugin from the marketplace prompts for URL and key (key masked); afterwards the server is connected and its tools list without anyone typing the key into a command or chat; the key is not in `settings.json`.
3. In Claude Code, following the skill, an agent creates a test record, uploads a document through the upload link, saves an assessment, and the portal's change log shows the declared writer. (Test data is the portal owner's to clean up.)
4. In Cowork: the plugin installs and the skill loads; whether the connector works is verified and the README states the result and, if needed, the fallback (D5).
5. README of the marketplace lists the third plugin with where to install it; the new plugin has its own README.
6. Version bumped in every place ADR 0005 names; one repo tag.

## 5. Left to the builder

Plugin and skill names (kebab-case, no reserved words), the userConfig keys, the skill's structure and wording within D1/D3, how the Cowork check is run, and whether the architecture docs need a new ADR (decided at the documentation pass).
