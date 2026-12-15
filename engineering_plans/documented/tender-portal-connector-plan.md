# Tender portal connector plugin (`tender-portal-connector`) Implementation Plan

> **Closed — superseded by `tender-portal-sso` (2026-12-15).** Per that spec's D4
> (`design_docs/tender-portal-sso-design.md`), this delivery stopped after phase 2
> and the merge of PR #3: Task 4 Steps 2–5 and Tasks 5–9 were **not run**, and
> `v0.1.3` was **not tagged** from it. Its key-based plugin content (`.mcp.json`,
> `userConfig`) is replaced on `main` by `tender-portal-sso` before any tag, so no
> version ships the shared-key connector. The plan moved `ongoing → documented`
> directly because `documented` is the stage this repo treats as "no further
> phases"; it never reached `done`. Its branch `feat/tender-portal-connector` and
> the other `*tender-portal-connector*` branches are deleted in
> `tender-portal-sso`'s Task 8, after its documentation merges.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `v0.1.3` of the `digiteam` marketplace with a third plugin, `tender-portal`. The plugin connects Claude Code (and Cowork, if Cowork supports it) to a tender portal's remote MCP server, takes the URL and access key from `userConfig`, and carries one skill that teaches the agent how to use the portal's tools.

**Architecture:** No application code. The plugin has three parts. A manifest declares two `userConfig` options. A `.mcp.json` file declares one remote `http` server whose `url` and `Authorization` header are filled from those options. One `SKILL.md` describes how to use the tools. The marketplace and the root README gain the third entry, and every `version` moves to `0.1.3`. The tests are the current validator in `--strict` mode, a generic-wording check that never writes the internal terms into the repo, and live checks that need a person: an install in Claude Code, a portal round trip, and an install in Cowork.

**Tech Stack:** JSON manifests (Claude plugin/marketplace schema), Markdown, `claude` CLI **≥ 2.1.346** (the machine has 2.1.118, which is too old; see Task 1), `python` 3, `curl`, `git` 2.46, `gh` (authenticated, ssh protocol).

**Spec:** [`design_docs/tender-portal-connector-design.md`](../../design_docs/tender-portal-connector-design.md) (landed on `main` via PR #1, sha256 `4359b2c27bf7c4d40531292f1bce0f9fedf4724816fcba71d72780a679bba92e`)

## Verified platform facts (recorded 2026-12-12, phase 0b)

The HandOff asked for these to be checked before planning. "Docs" means code.claude.com / claude.com docs fetched 2026-12-12. "Probe" means a scratch plugin run through `npx -y @anthropic-ai/claude-code@2.1.346 plugin validate --strict`.

| # | Fact | Source |
|---|---|---|
| F1 | `userConfig` option = strict object: `type` (`string`\|`number`\|`boolean`\|`directory`\|`file`), `title` and `description` required; optional `required`, `default`, `sensitive`, … Keys `[A-Za-z0-9_]`, not starting with a digit. | docs: plugins/manifest-reference; probe (a bad `type` or `sensitive` is an error) |
| F2 | Non-sensitive values are stored under `pluginConfigs` in the user's `settings.json`. Sensitive values go to Claude Code's credential store. | docs: manifest-reference |
| F3 | The configuration dialog opens on install through `/plugin` when a `required` option has no default; `/plugin configure <plugin>@<marketplace>` reopens it. **`claude plugin install` (shell) never prompts.** Its `--config KEY=VALUE` would put the key in a command, which AC2 forbids. | docs: plugins/components |
| F4 | `${user_config.KEY}` is substituted in "MCP server config" (also LSP config, exec-form hook args, skill/agent content). For remote `http` servers, substitution applies to `url`, `headers` and `headersHelper`. The docs give no explicit `user_config` example inside `url` or `headers`: their only `user_config` MCP example is a stdio `env` value. `headersHelper` rejects `${user_config.*}`. Phase 2's live test (Task 4) is what proves header substitution. | docs: plugins/components, mcp#plugin-provided-mcp-servers |
| F5 | Validator 2.1.346: a `url` that is only `${user_config.portal_url}` **passes**. A `${user_config.X}` that is not declared is an **error**, both inline in `plugin.json` and in `.mcp.json`. `.mcp.json` **is** validated (a bad `type` is an error). A literal-looking `Authorization` value is a **warning**, which fails under `--strict`. | probe |
| F6 | Validator 2.1.118 (installed here): no `--strict`; skips `.mcp.json`; does not catch undeclared references. Its results do not count for AC1. | probe |
| F7 | `--strict` treats warnings as errors; exit 0 = pass, 1 = fail, 2 = validator crash. The **"Plugin directory checks"** section (icon, privacy URL, README install line) is separate and "do[es] not change the result" unless `--profile directory` is passed. The existing two plugins already show `ICON_MISSING` there and pass. | docs: plugins/cli-reference; probe on this repo |
| F8 | Plugin name: kebab-case. Names starting with `claude-`/`anthropic-`, or equal to `claude`/`anthropic`/`claude-code`, are errors; `claude`/`anthropic` as a whole word anywhere in the name is a warning. The skill command is `/<plugin>:<skill-dir>`. | docs: manifest-reference |
| F9 | Cowork: "Installing doesn't add or sign you in to any connector. If the plugin includes connectors, open its Connectors tab afterward." For organizations, an Owner adds the connector under Organization settings > Connectors. The docs are **silent** on whether Cowork prompts for `userConfig`. A plugin's remote `https://` server is offered as a connector. A custom connector must be reachable from Anthropic's IP ranges. | docs: cowork/guide/plugins, plugins/admin, support article 13837440 |
| F10 | Custom connectors take an API key or bearer token under **Request headers**, and auth cannot be edited after creation. **Source: a search snippet only** (claude.com/docs/connectors/custom/add-unlisted), not a full page read. Task 7 confirms it in the UI. | search snippet |

**How AC4 is tested (D5):** the user installs the plugin in Cowork from the pushed public repo and records three things: (a) whether the skill appears, (b) whether Cowork asks for the URL and key, (c) whether the connector lists the portal's tools. If (c) fails, the user checks the custom-connector fallback (F10). The README is then corrected to match what happened. Cowork installs only from the public GitHub repo, so this check runs in phase 4, after merge and before the tag.

## Global Constraints

- **Public repository (D1, ADR 0001).** Nothing internal goes into `plugins/`, and nothing internal goes into this plan, PR bodies, commit messages or the Report either: no portal hostname, company, customer, partner or person names, and no internal process rules. The generic-wording check (Task 3) reads those terms from a file **outside the repo** and never prints them.
- **Plugin name `tender-portal`**, skill `working-with-tender-portal`, MCP server key `tender-portal`. Tools therefore appear as `mcp__plugin_tender-portal_tender-portal__<tool>`.
- **`userConfig` keys:** `portal_url` (string, required, not sensitive, **no default**) and `access_key` (string, required, `sensitive: true`, no default) (D2).
- **The server entry lives in `plugins/tender-portal/.mcp.json`**: `"type": "http"`, `"url": "${user_config.portal_url}"`, `"headers": {"Authorization": "Bearer ${user_config.access_key}"}`. `.mcp.json` is validated (F5) and is the file Cowork has been observed to surface in its Connectors tab.
- **Lean (HandOff):** one MCP server entry, one skill (no `references/`), two READMEs touched (the new plugin's and the root one), version bump. No hooks, commands, agents or scripts in the plugin.
- **Release `0.1.3`** in all **seven** `version` occurrences: `metadata.version` + three plugin entries in `marketplace.json` + three `plugin.json` (ADR 0005, D6). **Plain annotated tag `v0.1.3`** on the verified commit, phase 4 only. Do not use `claude plugin tag`.
- **`plugin.json` shape** follows the existing two: `author: {"name": "Oleksandr Ieremchuk"}` with no email, `repository`, `license: "MIT"`, `keywords`. No `$schema` in `marketplace.json`.
- **AC1 bar:** `claude plugin validate --strict` (CLI ≥ 2.1.346) exits 0 for `.` and for each `plugins/*`, and its result section has no `⚠`. Notices in the "Plugin directory checks" section are out of scope because we do not submit to the directory (F7). They are listed in the Report, not fixed.
- **Docs go through PRs**, never straight to `main`. Phase 2 commits on branch `feat/tender-portal-connector`; the PR merges only in phase 4.
- **LF line endings** (ADR 0006).
- **Leave `design_docs/delivery-branch-and-pause-design.md` untracked.** It belongs to a paused feature.
- **Never read or print the access key.** Do not open the `headers` of any existing MCP entry in `~/.claude.json`. Checks inspect key *names* and structure, never key values.

## Review Focus

1. **Hand-wired server gives a false pass.** `~/.claude.json` already has a user-scope `digiteam-tenders` http entry pointing at the same portal. Expect AC2/AC3 to count only the plugin's namespaced tools (`mcp__plugin_tender-portal_tender-portal__*`). Pinned in Task 4, Step 4 and Task 5, Step 1.
2. **URL entered with or without `/mcp`, or with a trailing slash.** Expect the README and the dialog `description` to say "the full MCP endpoint URL, as the portal shows it". Task 4, Step 3 enters it the way the portal shows it.
3. **Wrong or expired key.** Expect the skill to say that `UNAUTHORIZED` means "fix the key with `/plugin configure`, never paste it into chat". The skill text check is in Task 2, Step 1.
4. **Upload link expiry and the one-of rule in `attach_document`.** Expect the skill to say: upload right after `create_upload_link`, send the returned `headers` with the PUT, then call `attach_document` with only `upload_id`. Exercised live in Task 5, Step 2.
5. **Writer string that fails the pattern** (`^[a-z][a-z0-9-]*:[a-z0-9][a-z0-9._-]*$`), for example uppercase or a space. Expect the skill to give the pattern and one valid example. The test writer is `claude-code:tender-portal-acceptance` (Task 5).

## File structure

| File | Responsibility | Change |
|---|---|---|
| `plugins/tender-portal/.claude-plugin/plugin.json` | manifest + `userConfig` | create (Task 2) |
| `plugins/tender-portal/.mcp.json` | the one remote server entry | create (Task 2) |
| `plugins/tender-portal/skills/working-with-tender-portal/SKILL.md` | tool usage rules (D3) | create (Task 2) |
| `plugins/tender-portal/README.md` | install in both products, config, Cowork result/fallback | create (Task 2); Cowork result corrected in Task 7 |
| `.claude-plugin/marketplace.json` | third entry, seven versions, `metadata.description` broadened | modify (Task 3) |
| `plugins/delivery-{orchestrator,executor}/.claude-plugin/plugin.json` | `version` only | modify (Task 3) |
| `README.md` (root) | intro + table list the third plugin and where to install it; Versioning note | modify (Task 3) |
| `engineering_plans/*/tender-portal-connector-plan.md` | this plan; the phase signal | `drafts → ongoing` (Task 1) → `done` (Task 8) → `documented` (phase 8) |

**Deliberately unchanged:** both existing skills and their READMEs; `design_docs/architecture/**`. Architecture prose, and any ADR (for example, ADR 0005 still says "both plugins"), are Cowork's phase 6.

## Phase discipline

- **Phase 2 = Tasks 1–5**, local only, on branch `feat/tender-portal-connector`. Push the branch and open the PR at the end; **do not merge, do not tag**. The plan ends in `ongoing/` on that branch.
- **Phase 4 = Tasks 6–8**, after Cowork's deploy approval: merge, remote install round trip, Cowork check, README correction, tag, plan → `done`.
- **Phase 8 tail = Task 9**: delete the delivery's branches after the documentation PR has merged.

---

# PHASE 2 — build and verify locally (Tasks 1–5)

### Task 1: Branch, stage move, current CLI, private denylist

**Files:** move the plan `drafts → ongoing`. Create `~/.config/digiteam/public-denylist.txt` **outside the repo**.

**Interfaces:** Produces the branch, a CLI ≥ 2.1.346 on `PATH`, and the denylist file that Task 3's check reads.

- [x] **Step 1:** `git switch main && git pull --ff-only && git switch -c feat/tender-portal-connector`, then `git mv engineering_plans/drafts/tender-portal-connector-plan.md engineering_plans/ongoing/` and commit that move on its own: `plan(tender-portal-connector): drafts → ongoing`.
- [x] **Step 2: Upgrade the CLI.** This changes the machine, so ask the user first. Run `npm i -g @anthropic-ai/claude-code@latest`, then `claude --version`. Expected: ≥ 2.1.346. If the user declines, prefix every `claude plugin validate` in this plan with `npx -y @anthropic-ai/claude-code@latest`, and report it as a deviation. The interactive installs in Tasks 4 and 6 still need a current `claude`.
- [x] **Step 3: Seed the denylist.** Write the portal hostname into the file without printing it:

```bash
mkdir -p ~/.config/digiteam
python - <<'EOF'
import json, os, urllib.parse
d = json.load(open(os.path.expanduser('~/.claude.json'), encoding='utf-8'))
host = urllib.parse.urlparse(d['mcpServers']['digiteam-tenders']['url']).hostname
p = os.path.expanduser('~/.config/digiteam/public-denylist.txt')
lines = set(open(p, encoding='utf-8').read().split('\n')) if os.path.exists(p) else set()
lines.add(host)  # full hostname only: its labels can be public words (e.g. the marketplace name)
open(p, 'w', encoding='utf-8').write('\n'.join(sorted(l for l in lines if l)) + '\n')
print('denylist entries:', len([l for l in lines if l]))
EOF
```

Then ask the user to append, one per line, the company, customer, partner and person names that must never appear in this repo. They must not add words that are legitimately public here, such as `digiteam`. Expected: the file exists, has at least one line, and `git status` does not list it.

### Task 2: The plugin

**Files:** create the four files under `plugins/tender-portal/` named in the file structure.

**Interfaces:** Produces the plugin `tender-portal`, server `tender-portal`, skill `working-with-tender-portal`, and options `portal_url` / `access_key`, which Tasks 3–7 use.

- [x] **Step 1: Write the content check first** (`$S` = scratchpad). It must fail now because the files are absent:

```bash
python - <<'EOF'
import json, re
P = 'plugins/tender-portal/'
pj = json.load(open(P + '.claude-plugin/plugin.json'))
uc = pj['userConfig']
assert set(uc) == {'portal_url', 'access_key'}
assert uc['access_key']['sensitive'] is True and uc['access_key']['required'] is True
assert uc['portal_url'].get('sensitive') in (None, False) and 'default' not in uc['portal_url']
assert 'mcpServers' not in pj
srv = json.load(open(P + '.mcp.json'))['mcpServers']
assert list(srv) == ['tender-portal']
s = srv['tender-portal']
assert s == {'type': 'http', 'url': '${user_config.portal_url}',
             'headers': {'Authorization': 'Bearer ${user_config.access_key}'}}
sk = open(P + 'skills/working-with-tender-portal/SKILL.md', encoding='utf-8').read()
for t in ['get_schema', 'upsert_tender', 'get_tender', 'list_tenders', 'attach_document',
          'create_upload_link', 'save_assessment', 'set_award', 'read_case_text', 'get_file_link',
          'writer', 'upload_id', 'UNAUTHORIZED', '/plugin configure']:
    assert t in sk, t
assert r'^[a-z][a-z0-9-]*:[a-z0-9][a-z0-9._-]*$' in sk
print('content check OK')
EOF
```

- [x] **Step 2: Write `plugin.json`.** Use `name`, `version: "0.1.3"`, `description` (one sentence: connects Claude to a tender portal's MCP server and teaches its tool workflow), `author`, `repository`, `license`, `keywords` (`["mcp", "tenders", "connector", "portal", "procurement"]`), and the two `userConfig` options with `title`/`description`. The `portal_url` description reads: "Full MCP endpoint URL of your tender portal, exactly as the portal shows it (https)". The `access_key` description reads: "The portal's access key. Stored in Claude Code's credential store; never paste it into a chat".
- [x] **Step 3: Write `.mcp.json`** exactly as the Step 1 assertion pins.
- [x] **Step 4: Write `SKILL.md`.** Frontmatter: `name: working-with-tender-portal`, and a `description` that triggers on reading or writing tenders, cases, assessments, awards, or tender documents in the portal, and on the portal's tool names. The body is generic wording only (D1), with one short section per D3 rule, in this order:
  1. call `get_schema` first and write in that format;
  2. `writer` on every write, `<surface>:<agent>`, with the pattern and an example such as `claude-code:bid-review`;
  3. look up before creating (`list_tenders` / `get_tender`), then `upsert_tender`;
  4. documents: `create_upload_link` → PUT the file to `url` with the returned `headers` before `expires_at` → `attach_document` with only `upload_id`. Use `content_text`/`content_base64` only for small files or extracted text, and exactly one of the three per call;
  5. read long documents in pages with `read_case_text`; use `get_file_link` for a download link;
  6. `save_assessment` / `set_award` also carry `writer`;
  7. errors are `{error: {code, message}}`. On `UNAUTHORIZED`, tell the user to run `/plugin configure tender-portal@digiteam` (in Cowork: re-enter the key in the connector), and **never** ask for, paste or store the key.
- [x] **Step 5: Write `README.md`.** Cover: what the plugin is; the install line `/plugin install tender-portal@digiteam` (the validator looks for it, F7); that the dialog asks for URL and key and the key goes to the credential store; `/plugin configure tender-portal@digiteam` to change them; a note that a previously hand-added server for the same portal can be removed afterwards (`claude mcp remove <name>`); a **Cowork** section written from F9/F10 as "Cowork result: pending verification in the release check; documented path: …", which Task 7 replaces with the observed result; a Privacy line saying requests go only to the URL you configure.
- [x] **Step 6:** Re-run the Step 1 check → `content check OK`. Run `claude plugin validate --strict plugins/tender-portal`. Expected: exit 0, no `⚠` above "Plugin directory checks", and `Provides:` lists `mcpServers: tender-portal http ${user_config.portal_url}` and `skills: tender-portal:working-with-tender-portal`.
- [x] **Step 7:** Commit `feat(tender-portal): plugin with userConfig MCP server and usage skill`.

### Task 3: Marketplace entry, version 0.1.3, root README, generic-wording check

**Files:** `.claude-plugin/marketplace.json`, the two existing `plugin.json`, `README.md`.

**Interfaces:** Consumes Task 2's plugin name, description and keywords. Produces the release state that Task 4 installs.

- [x] **Step 1: Before state.** Run `grep -rn '"version"' .claude-plugin/marketplace.json plugins/*/.claude-plugin/plugin.json`. Expected: five lines at `0.1.2` (three in `marketplace.json`, one per existing `plugin.json`) and one at `0.1.3` (the new plugin).
- [x] **Step 2:** Add the entry `{name: "tender-portal", source: "./plugins/tender-portal", description: <same text as plugin.json>, version: "0.1.3", category: "productivity", keywords: <same>}`. Set the other three versions to `0.1.3`. Broaden `metadata.description` to "DigiTeam plugins for Claude Cowork and Claude Code — multi-repo feature delivery and a tender portal connector."
- [x] **Step 3: Root README.** Change the intro from "Two Claude plugins" to cover three, keeping the delivery diagram as is. Add a table row: `tender-portal` | Claude Code and Cowork | `working-with-tender-portal` | connects to a tender portal's MCP server with your URL and key, and teaches the tool workflow. Add `/plugin install tender-portal@digiteam` under "Connect to Claude Code". Under "Connect to Cowork", add one line pointing to the plugin README for connector status. In "Versioning", change "all five `version` occurrences" to "all seven", and say that `v0.1.3` added the third plugin.
- [x] **Step 4: After state.** Run `grep -rc '"version": "0.1.3"' .claude-plugin/marketplace.json plugins/*/.claude-plugin/plugin.json`. Expected: `marketplace.json:4` and each `plugin.json:1`. Then `grep -rn '0\.1\.2' .claude-plugin plugins/*/.claude-plugin ; echo "stale exit=$?"`. Expected: `stale exit=1`.
- [x] **Step 5: Validate all three plugins and the marketplace.** Loop over `. plugins/delivery-orchestrator plugins/delivery-executor plugins/tender-portal`, running `claude plugin validate --strict "$p"`. Expected: every exit is 0, and no `⚠` appears outside "Plugin directory checks".
- [x] **Step 6: Generic-wording check** (AC1, extended). Every part must print nothing and exit 1, and no term is ever echoed:

```bash
grep -rinE "chatrevenue|sasha" plugins/ ; echo "named exit=$?"
DENY=~/.config/digiteam/public-denylist.txt
python - plugins README.md .claude-plugin design_docs/tender-portal-connector-design.md \
  "engineering_plans/*/tender-portal-connector-plan.md" <<'PY' ; echo "deny exit=$?"
import os, sys, glob
terms = [t.strip().lower() for t in open(os.path.expanduser('~/.config/digiteam/public-denylist.txt'), encoding='utf-8') if t.strip()]
assert terms, 'denylist empty'
files = []
for p in sys.argv[1:]:
    files += [f for f in glob.glob(p + '/**', recursive=True) if os.path.isfile(f)] if os.path.isdir(p) else glob.glob(p)
hits = [f for f in files if any(t in open(f, encoding='utf-8', errors='ignore').read().lower() for t in terms)]
print(*hits, sep='\n') if hits else None
sys.exit(0 if hits else 1)
PY
grep -rnoE 'https?://[^ )"'"'"'>`]+' plugins/tender-portal/ \
  | grep -vE 'https?://github\.com/oleksandr-ieremchuk/digiteam-cowork-marketplace' ; echo "url exit=$?"
git ls-files | grep -F public-denylist ; echo "denylist-untracked exit=$?"
```

Expected: `named exit=1`, `deny exit=1` (prints only file names, never the matched term; Python because Git Bash grep 3.0 aborts on `-iF -f`), `url exit=1` (the plugin carries no URL other than the repo's own), `denylist-untracked exit=1`. A hit means: fix the wording, then re-run.
- [x] **Step 7:** Commit `chore(release): tender-portal in marketplace and README; bump to 0.1.3`.

### Task 4: Claude Code install from the working tree (AC2) — needs the user

**Interfaces:** Consumes the Task 3 tree. Produces an installed `tender-portal@digiteam` that Task 5 uses.

- [x] **Step 1:** `claude plugin marketplace add "$(pwd)"`. Expected: marketplace `digiteam` added from a directory (`digiteam` is not in `known_marketplaces.json` today).
- [ ] **Step 2: The user** opens an interactive `claude`, runs `/plugin install tender-portal@digiteam`, and types the URL and key **into the dialog**. Expected: the key field is masked.
- [ ] **Step 3: Check the server.** Run `claude mcp list`. Expected: a `plugin:tender-portal:tender-portal` line shows connected, alongside (and separate from) the hand-wired `digiteam-tenders` line.
- [ ] **Step 4: Prove the tools come from the plugin.** Run `claude -p "List the tool names you have that start with mcp__plugin_tender-portal_tender-portal__" --allowedTools "mcp__plugin_tender-portal_tender-portal__get_schema"`. Expected: the ten spec tools appear under that prefix.
- [ ] **Step 5: Check the key is not in settings** without reading it:

```bash
python - <<'EOF'
import json, os, glob
for p in glob.glob(os.path.expanduser('~/.claude/settings*.json')) + glob.glob('.claude/settings*.json'):
    d = json.load(open(p, encoding='utf-8'))
    pc = d.get('pluginConfigs', {})
    for plug, cfg in pc.items():
        if plug.startswith('tender-portal'):
            print(p, plug, 'option keys:', sorted(cfg.get('options', cfg)))
            assert 'access_key' not in json.dumps(cfg), 'sensitive key name found in settings'
    assert 'Bearer ' not in open(p, encoding='utf-8').read(), p
print('settings check OK')
EOF
```

Expected: `portal_url` appears under `pluginConfigs`, `access_key` does not, and the script prints `settings check OK`. If the stored shape differs from this guess, adapt the inspection of key names; never print values.

### Task 5: Portal round trip following the skill (AC3) — writes to the live portal

The test data is the portal owner's to clean up (spec AC3). Use writer `claude-code:tender-portal-acceptance` and a record titled `TEST tender-portal-connector 0.1.3 — delete me`.

- [ ] **Step 1:** In a fresh `claude` session, ask: "Using the tender-portal skill, create a test tender titled `TEST tender-portal-connector 0.1.3 — delete me` with writer `claude-code:tender-portal-acceptance`." Expected: the transcript shows `working-with-tender-portal` loaded, then `get_schema`, a lookup (`list_tenders`/`get_tender`) and `upsert_tender`. All calls use the `mcp__plugin_tender-portal_tender-portal__` prefix; any call to `mcp__digiteam-tenders__*` fails the step.
- [ ] **Step 2:** Ask it to attach a small generated text file to that record "as an original document". Expected: `create_upload_link` → an HTTP PUT that returns 2xx → `attach_document` with only `upload_id`.
- [ ] **Step 3:** Ask it to save a short assessment on the record with the same writer. Expected: `save_assessment` succeeds.
- [ ] **Step 4: Change log.** Read the record back with `get_tender`. If the response exposes a history or change log, expect `claude-code:tender-portal-acceptance` on the create, attach and assessment entries. If the API does not expose one, the user confirms it in the portal UI. Record which one was used.
- [ ] **Step 5:** Push the branch and open the PR "feat: tender-portal connector plugin (v0.1.3)". The body lists the AC evidence without any internal term. **Do not merge.** Print the phase-2 Report (ready for: deploy approval).

---

# PHASE 4 — deploy and verify (Tasks 6–8)

### Task 6: Merge and remote install round trip

- [ ] **Step 1:** Re-run Task 3 Steps 5–6 on the PR head. Then `gh pr merge <PR> --rebase` (keep the branch) and `git switch main && git pull --ff-only`.
- [ ] **Step 2:** Uninstall the local install, run `claude plugin marketplace remove digiteam`, then `claude plugin marketplace add oleksandr-ieremchuk/digiteam-cowork-marketplace`. **The user** re-runs `/plugin install tender-portal@digiteam` and types the values into the dialog. Expected: the version shows `0.1.3` and Task 4 Steps 3–5 pass again. Also check `claude plugin list` shows `delivery-executor` at `0.1.3` if it is installed.

### Task 7: Cowork check and README correction (AC4) — needs the user

- [ ] **Step 1: The user**, in Cowork, removes and re-adds the marketplace, installs `tender-portal`, and records (a) whether the skill is listed, (b) whether Cowork asks for URL and key, and (c) whether the Connectors tab shows the portal server with its tools. If (c) works, the user asks Cowork to call `get_schema`.
- [ ] **Step 2:** If (c) failed, the user (as Owner) tries the fallback: a custom connector with the same URL and a request header `Authorization: Bearer <key>` typed into the Cowork UI. Record whether it connects and whether the plugin's skill then drives it. This also confirms or corrects F10.
- [ ] **Step 3:** Replace the README's "pending verification" text with the observed result, on branch `docs/tender-portal-connector-cowork-result`, through a PR. Re-run the Task 3 Step 6 check, then merge. If nothing needs changing, say so and skip the PR.

### Task 8: Tag and plan → done

- [ ] **Step 1:** `git tag -a v0.1.3 -m "v0.1.3: tender-portal connector plugin"` on the verified `main` head (after Task 7), then `git push origin v0.1.3`.
- [ ] **Step 2:** On branch `plan/tender-portal-connector-done`, run `git mv engineering_plans/ongoing/tender-portal-connector-plan.md engineering_plans/done/` and commit it on its own: `plan(tender-portal-connector): ongoing → done`. Open a PR, merge it (so the tag never contains its own plan's `done` move), and print the phase-4 Report (ready for: acceptance).

---

# PHASE 8 tail

### Task 9: Delete the delivery's branches

Do this only after the phase-8 documentation PR (docs + `done → documented`) has merged.

- [ ] **Step 1:** List them: `git branch --list '*tender-portal-connector*'` and `git ls-remote --heads origin '*tender-portal-connector*'`. Expected: at least `docs/tender-portal-connector-spec`, `docs/tender-portal-connector-plan`, `feat/tender-portal-connector`, `plan/tender-portal-connector-done`, the phase-8 branch, and `docs/tender-portal-connector-cowork-result` if it was made.
- [ ] **Step 2:** For each one, confirm it is merged (`git branch --merged main`), then run `git branch -d <b>` and `git push origin --delete <b>`. Re-run Step 1. Expected: no output.

---

## Acceptance criteria → tasks

| Spec AC | Where | Check |
|---|---|---|
| 1 validate + generic wording | Task 2 Step 6, Task 3 Steps 5–6, Task 6 Step 1 | `--strict` exit 0 ×4, no `⚠` in the result section; four greps exit 1 |
| 2 Claude Code prompt, connected, key not in settings | Task 4 (repeated in Task 6 Step 2) | masked dialog; `claude mcp list`; prefixed tools; settings script |
| 3 record + upload + assessment + writer in change log | Task 5 | transcript tool sequence; `get_tender` history or portal UI |
| 4 Cowork installs, skill loads, connector verified, README states it | Task 7 | user's (a)/(b)/(c) observations; README PR |
| 5 root README lists third plugin; plugin README exists | Task 2 Step 5, Task 3 Step 3 | file diff; validator's README install-line notice is gone for `tender-portal` |
| 6 version everywhere, one tag | Task 3 Steps 1/4, Task 8 Step 1 | seven `0.1.3`, stale grep exit 1; `git tag -l v0.1.3` |
