# Tender portal sign-in connector — design (this repo)

- **Slug:** `tender-portal-sso`
- **Status:** spec — approved by Sasha 2026-12-12; amended 2026-12-15 (see §6)
- **Author:** Cowork (orchestrator), 2026-12-12
- **Release:** `v0.1.3` (the version `tender-portal-connector` prepared but never tagged)

## 1. Problem

The `tender-portal` plugin (added by `tender-portal-connector`, merged but not tagged) configures the portal's MCP server from two `userConfig` values, a URL and a shared access key. That works only in Claude Code: in Cowork and the desktop app the plugin cannot fill the values, and the only fallback spreads one key across the whole organization. The portal is moving to per-person sign-in (OAuth) through its own custom connector, so the plugin must stop configuring a connector at all and only teach the agent how to use the portal's tools.

## 2. Decisions (Sasha, 2026-12-12)

| # | Decision | Why |
|---|---|---|
| D1 | **Skill-only plugin.** Remove `.mcp.json` and the `userConfig` options (`portal_url`, `access_key`) from `tender-portal`. The skill `working-with-tender-portal` stays. | The connection now comes from the portal's sign-in connector, which an organization Owner adds once in claude.ai and each person connects with their own account; it works in Cowork, desktop, claude.ai and syncs into Claude Code. |
| D2 | **Skill follows the new contract (§3):** first, call `whoami` before anything else and continue only when it shows the expected account and environment (it returns email, tenant, account type, tabs, auth and environment stage/production); if it shows another environment than the one the user intends, stop and tell the user (wording stays generic, D3). No key anywhere; `writer` is an optional agent label; results are limited to what the signed-in person may see (`NOT_FOUND` / `FORBIDDEN` explained); on an authorization failure tell the user to reconnect the portal connector, never ask for credentials. Everything else in the skill (format first, look up before create, upload link for documents, paging) stays. | Matches the portal's contract. |
| D3 | **Nothing internal** (ADR 0001): no portal hostname, company, person or internal rule; the README says "your portal's connector" in generic words. | The repo is public. |
| D4 | **Release `v0.1.3` once.** `tender-portal-connector`'s key-based content is replaced before any tag; its plan is closed as superseded by this feature (its remaining phases — tag, remote install, Cowork check — are not run), with a note in the plan. | No version ever ships the shared-key connector. |
| D5 | **Release after the portal's sign-in connector works in production.** **Met 2026-12-14** (amendment 2026-12-15): the release is not gated any more beyond this delivery's own acceptance. | The skill-only plugin is useless without it, and the README must describe a path that exists. |

## 3. Contracts & integrations

**Provides:** the `tender-portal` plugin in the `digiteam` marketplace with one skill, no MCP server entry, no `userConfig`.

**Consumes:**

| Counterparty | Kind | Shape | Auth | Errors |
|---|---|---|---|---|
| A tender portal's MCP server, connected through the portal's own custom connector | MCP tools | Tools: `whoami` (returns the signed-in account's email, tenant, account type, tabs, auth, and the environment — stage or production), `get_schema`, `upsert_tender`, `get_tender`, `list_tenders`, `attach_document`, `create_upload_link`, `save_assessment`, `set_award`, `read_case_text`, `get_file_link`. Auth: per-person OAuth sign-in (the client handles it; no key). `writer` on write tools is **optional**, an agent label matching `^[a-z][a-z0-9-]*:[a-z0-9][a-z0-9._-]*$`; the person's identity comes from the sign-in. Results are limited to what the signed-in person may see; a tender outside that → `NOT_FOUND`; no access at all → `FORBIDDEN`. Errors `{error:{code,message}}`; an expired or missing sign-in surfaces as an authorization failure the user fixes by reconnecting the connector. | per-person OAuth via the connector | as in Shape |

## 4. Acceptance criteria

1. `claude plugin validate --strict` exits 0 for the marketplace and all three plugins; the generic-wording, denylist and URL checks find nothing.
2. `plugins/tender-portal/` has no `.mcp.json` and no `userConfig`; the skill contains no instruction to enter, paste or store a key, and covers D2.
3. Installing `tender-portal@digiteam` in Claude Code and in Cowork loads the skill without any configuration dialog.
4. READMEs (plugin and root) describe the plugin as skill-only and the connection as the portal's sign-in connector, generically; the Claude Code note on duplicate MCP URLs is kept where still relevant.
5. `tender-portal-connector`'s plan is closed as superseded with a note; `v0.1.3` is tagged once, after D5 (met 2026-12-14) and this delivery's acceptance.

## 5. Left to the builder

Skill wording within D2/D3, README layout, how the superseded plan is closed within this repo's plan-stage rules.

## 6. Amendments

**2026-12-15 (approved by Sasha), applied before the spec landed:**

- **D5 met.** The portal's sign-in connector works in production since 2026-12-14, so the release is gated only by this delivery's own acceptance.
- **D2, new first step.** The skill calls `whoami` before anything else and continues only when it shows the expected account and environment; if the environment is not the one the user intends, it stops and tells the user. Wording stays generic (D3).
- **§3 Consumes (C1).** The tool list gains `whoami`, described as above.
