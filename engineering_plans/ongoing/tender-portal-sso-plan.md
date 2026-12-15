# Tender portal sign-in connector (`tender-portal-sso`) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the `tender-portal` plugin into a skill-only plugin. The connection comes from the portal's own sign-in connector, not from the plugin. Then release `v0.1.3` once.

**Architecture:** No application code. Delete `plugins/tender-portal/.mcp.json` and the `userConfig` block in `plugin.json`. Rewrite the one skill to the new contract: `whoami` first, `writer` optional, results limited to what the person may see, reconnect the connector on an auth failure, no key anywhere. Rewrite the plugin README and the tender-portal parts of the root README and `marketplace.json` in generic words. The tests are:

- the validator in `--strict` mode;
- a content check that pins the spec's acceptance criteria to the files;
- the generic-wording, denylist and URL checks;
- installs in Claude Code and Cowork, where a person confirms that no configuration dialog appears and the skill calls `whoami` first.

**Tech Stack:** JSON manifests (Claude plugin/marketplace schema), Markdown, `claude` CLI 2.1.347 (installed; ≥ 2.1.346 is needed for `--strict`), `python` 3, `git`, `gh` (ssh protocol).

**Spec:** [`design_docs/tender-portal-sso-design.md`](../../design_docs/tender-portal-sso-design.md). It landed on `main` via PR #4 with the 2026-12-15 amendment in §6. Its sha256 is `07622270f35f6af1531a36e786e1f5c8d02fdc79606de7ac26dd6755c5f8ebb5`.

## Starting state (recorded 2026-12-15, phase 0b)

- `main` serves the key-based `tender-portal` from PR #3 (`.mcp.json` + `userConfig`). It is untagged, and every `version` is already `0.1.3`. Anyone who installs from the marketplace today gets the shared-key connector. **Get the skill-only plugin onto `main` at the very start of phase 4** (Task 5 Step 1).
- `tender-portal-connector` is closed. On branch `docs/tender-portal-sso-plan` (this plan's PR), its plan got a superseded note and moved `ongoing → documented`.
- This machine has `tender-portal@digiteam` installed from the **directory** marketplace (`digiteam` → this working tree), with a `pluginConfigs["tender-portal@digiteam"]` entry from the key-based dialog. User-scope `mcpServers` is empty. The portal's sign-in connector is connected in this account and synced into Claude Code; it exposes `whoami`.
- The denylist file `~/.config/digiteam/public-denylist.txt` exists outside the repo, from `tender-portal-connector`.

## Global Constraints

- **D1 — skill-only.** `plugins/tender-portal/` has no `.mcp.json`, and `plugin.json` has no `userConfig` and no `mcpServers`. The skill `working-with-tender-portal` keeps its name.
- **D2 — skill contract, in this order:** call `whoami` before anything else, and continue only when it shows the expected account and environment. It returns email, tenant, account type, tabs, auth and environment (stage/production). If it shows another environment than the one the user intends, stop and tell the user. No key anywhere. `writer` is an optional agent label; when given, it must match `^[a-z][a-z0-9-]*:[a-z0-9][a-z0-9._-]*$`. Results are limited to what the signed-in person may see: `NOT_FOUND` means outside it, `FORBIDDEN` means no access at all. On an authorization failure, tell the user to reconnect the portal connector and never ask for credentials. Unchanged from before: format first (`get_schema`), look before you create, upload link for documents, reading in pages.
- **D3 / ADR 0001 — public repo.** Nothing internal under `plugins/`, in the READMEs, this plan, commit messages, PR bodies or the Report: no portal hostname, company, customer or person, and no internal rule. The plugin README says "your portal's connector". The generic-wording, denylist and URL checks (Task 3) stay in force.
- **Tools (C1):** `whoami`, `get_schema`, `upsert_tender`, `get_tender`, `list_tenders`, `attach_document`, `create_upload_link`, `save_assessment`, `set_award`, `read_case_text`, `get_file_link`. Never pin a tool-name prefix: the connector's prefix depends on the client.
- **Version stays `0.1.3`** in all seven occurrences (ADR 0005). No bump. Release is one plain annotated tag `v0.1.3`, the plan's last task, after acceptance (D4, D5 met 2026-12-14). Do not use `claude plugin tag`.
- **Docs through PRs**, never straight to `main`. **LF** line endings (ADR 0006).
- **Leave `design_docs/delivery-branch-and-pause-design.md` untracked.** It belongs to a paused feature.
- **Never read or print a credential** (key, token, header value). Checks inspect key *names* and structure only.
- **Read-only against the live portal.** This plan calls only `whoami` (and, in Cowork, nothing that writes). The record round trip was proved by the old connector and is not repeated.

## Review Focus

1. **Wrong or unstated environment.** Three cases:
   - The user named an environment and `whoami` shows another: the skill stops before any other call and says what it shows.
   - The user named none and `whoami` shows production: it continues and names the environment in the answer. An unattended run, such as a scheduled task that saves assessments, has no one to confirm and must not stall on production.
   - The user named none and `whoami` shows stage or a test environment: it stops and asks.

   All three are pinned in the Task 2 content check, and checked live, read-only, in Task 4 Step 5 and Task 6 Steps 1–2.
2. **`NOT_FOUND` read as "does not exist".** `get_tender` returns `NOT_FOUND` for a tender the person cannot see, and the agent then creates a duplicate. Expect the skill to say that `NOT_FOUND` may mean "outside your access", and that the agent asks the user before creating. Pinned in the Task 2 content check.
3. **Stale key-based install.** A machine that installed `tender-portal` from `main` before this change still has `pluginConfigs` and a stored key. Expect the update to load with no dialog, and the stale config to be gone after uninstall and reinstall. Pinned in Task 1 Step 3 and Task 5 Step 2. The README tells users to reinstall.
4. **Two connections to the same portal.** A hand-added MCP server with the same URL as the sign-in connector. Expect the README's duplicate-URL note to tell the user to remove the hand-added one. Pinned in the Task 2 README check.
5. **Writer omitted or malformed.** Expect the skill to say `writer` is optional, give the pattern and one valid example, and not invent the person's identity in it. Pinned in the Task 2 content check.

## File structure

| File | Responsibility | Change |
|---|---|---|
| `plugins/tender-portal/.mcp.json` | key-based server entry | **delete** (Task 2) |
| `plugins/tender-portal/.claude-plugin/plugin.json` | manifest | drop `userConfig`; new `description`, `keywords` (Task 2) |
| `plugins/tender-portal/skills/working-with-tender-portal/SKILL.md` | tool workflow (D2) | rewrite frontmatter description, intro, §1 `whoami`, writer, access, errors (Task 2) |
| `plugins/tender-portal/README.md` | what it is, install, connector, duplicate-URL note | rewrite (Task 2); Cowork result corrected in Task 6 if needed |
| `.claude-plugin/marketplace.json` | `tender-portal` entry `description`/`keywords`, `metadata.description` | modify (Task 3) |
| `README.md` (root) | intro sentence, table row, Cowork and Claude Code install notes | modify (Task 3) |
| `engineering_plans/*/tender-portal-sso-plan.md` | this plan; the phase signal | `drafts → ongoing` (Task 1) → `done` (Task 7) → `documented` (phase 8) |

**Deliberately unchanged:**
- the two delivery plugins;
- every `version`;
- `design_docs/tender-portal-connector-design.md`;
- `design_docs/architecture/**`. Architecture prose and ADRs belong to Cowork's phase 6.

## Phase discipline

- **Phase 2 = Tasks 1–4.** Local only, on branch `feat/tender-portal-sso`. End by pushing and opening the PR. **Do not merge, do not tag.**
- **Phase 4 = Tasks 5–7**, after Cowork's deploy approval. Merge first, then the remote install, the Cowork check, and plan → `done`.
- **After the acceptance gate and the phase-8 docs merge = Tasks 8–9.** Delete the branches, then tag. Run them on the HandOff Cowork sends for that.

---

# PHASE 2 — build and verify locally (Tasks 1–4)

### Task 1: Branch, stage move, clear the key-based install

**Files:** move this plan `drafts → ongoing`.

- [x] **Step 1:** Run `git switch main && git pull --ff-only && git switch -c feat/tender-portal-sso`. Then run `git mv engineering_plans/drafts/tender-portal-sso-plan.md engineering_plans/ongoing/` and commit only that move: `plan(tender-portal-sso): drafts → ongoing`.
- [x] **Step 2:** Run `claude plugin uninstall tender-portal@digiteam`. Expected: the command succeeds. Keep the directory marketplace `digiteam` for Task 4.
- [x] **Step 3: Stale-config check** (names only, never values):

```bash
python - <<'EOF'
import json, os
s = json.load(open(os.path.expanduser('~/.claude/settings.json'), encoding='utf-8'))
print('tender-portal pluginConfigs present:', 'tender-portal@digiteam' in s.get('pluginConfigs', {}))
print('tender-portal enabled:', [k for k in s.get('enabledPlugins', {}) if k.startswith('tender-portal')])
EOF
```

Expected: `present: False` and an empty list. If the entry survives the uninstall, record that as a finding for the README (Task 2 Step 5). Then ask the user before you delete the `pluginConfigs["tender-portal@digiteam"]` key from `settings.json`.

### Task 2: Skill-only plugin

**Files:**
- Delete: `plugins/tender-portal/.mcp.json`
- Modify: `plugins/tender-portal/.claude-plugin/plugin.json`
- Modify: `plugins/tender-portal/skills/working-with-tender-portal/SKILL.md`
- Modify: `plugins/tender-portal/README.md`

**Interfaces:** Produces the plugin description string, which Task 3 copies verbatim into `marketplace.json`.

- [x] **Step 1: Write the content check first.** Save it as `$SCRATCH/sso_check.py`, in the session scratchpad, not the repo. It must fail now.

```python
import json, os, re
P = 'plugins/tender-portal/'
assert not os.path.exists(P + '.mcp.json'), '.mcp.json present'
pj = json.load(open(P + '.claude-plugin/plugin.json', encoding='utf-8'))
assert 'userConfig' not in pj and 'mcpServers' not in pj
assert not re.search(r'access key|url', pj['description'], re.I)
sk = open(P + 'skills/working-with-tender-portal/SKILL.md', encoding='utf-8').read()
body = sk.split('---', 2)[2]
tools = ['whoami', 'get_schema', 'upsert_tender', 'get_tender', 'list_tenders', 'attach_document',
         'create_upload_link', 'save_assessment', 'set_award', 'read_case_text', 'get_file_link']
for t in tools + ['writer', 'upload_id', 'next_offset', 'NOT_FOUND', 'FORBIDDEN', 'reconnect', 'optional']:
    assert t in sk, t
assert body.index('whoami') < body.index('get_schema'), 'whoami must come first'
assert re.search(r'named an environment[^\n]*another[^\n]*\*\*stop\*\*', body), 'case 1: named, differs -> stop'
assert re.search(r'named no environment[^\n]*production[^\n]*continue[^\n]*name the environment', body), 'case 2: none, production -> continue + name it'
assert re.search(r'named no environment[^\n]*(stage|test)[^\n]*\*\*stop\*\*[^\n]*ask', body), 'case 3: none, stage/test -> stop and ask'
assert r'^[a-z][a-z0-9-]*:[a-z0-9][a-z0-9._-]*$' in sk
assert re.search(r'NOT_FOUND[^\n]*(access|see)', body), 'NOT_FOUND must say: maybe outside your access'
for bad in [r'access key', r'/plugin configure', r'Bearer', r'user_config', r'portal_url',
            r'(paste|enter|type|store)\s+(the\s+|your\s+|a\s+)?(access\s+)?(key|token)']:
    assert not re.search(bad, sk, re.I), bad
rd = open(P + 'README.md', encoding='utf-8').read()
assert '/plugin install tender-portal@digiteam' in rd and 'connector' in rd
assert re.search(r'claude mcp remove', rd), 'duplicate-URL note'
for bad in [r'access key', r'portal_url', r'/plugin configure', r'Bearer']:
    assert not re.search(bad, rd, re.I), 'README: ' + bad
print('content check OK')
```

Run `python "$SCRATCH/sso_check.py"`. Expected: `AssertionError: .mcp.json present`.

- [x] **Step 2:** Run `git rm plugins/tender-portal/.mcp.json`. In `plugin.json`, delete the `userConfig` block and set:
  - `description`: "Teaches Claude Code and Cowork how to work with a tender portal through the portal's own sign-in connector: check the signed-in account first, then read, create and update tenders, documents, assessments and awards."
  - `keywords`: `["tenders", "portal", "procurement", "skill", "mcp"]`

  Keep `name`, `version`, `author`, `repository` and `license` as they are.
- [x] **Step 3: Rewrite `SKILL.md`.** Keep the sections that still hold (format first, look before you create, documents, pages, assessments/awards) and change the following.
  - **Frontmatter `description`:** triggers on the portal's tool names (including `whoami`) and on reading or writing tenders, documents, assessments or awards. Covers "check the signed-in account first". No "access key".
  - **Intro:** the tools come from the portal's own connector, which each person signs in to with their own account. Remove "this plugin's `tender-portal` MCP server".
  - **New §1 "Check who and where you are":** call `whoami` before any other portal tool. Confirm the account and the environment (stage or production) are the ones the user means. Then apply exactly these three cases, one line each, worded so the Step 1 check matches:
    - the user **named an environment** and `whoami` shows another → **stop** and say what it shows;
    - the user **named no environment** and `whoami` shows production → continue, and name the environment in the answer (unattended runs must not stall);
    - the user **named no environment** and `whoami` shows stage or a test environment → **stop** and ask.
  - **Writer:** `writer` is **optional**. It is an agent label for the change log, of the form `<surface>:<agent>`, matching the pattern above, for example `claude-code:bid-review`. The person's identity comes from the sign-in, so never put a person's name or email in it.
  - **Look before you create:** add that `NOT_FOUND` can mean the tender is outside what you may see. Before you create one with the same id, ask the user.
  - **Errors and access** (replaces "Errors and the access key"):
    - errors are `{error: {code, message}}`;
    - `NOT_FOUND` means the record is not there, or not visible to you;
    - `FORBIDDEN` means you have no access to it at all;
    - an authorization failure (sign-in missing or expired) means the user reconnects the portal connector in their client's connector settings;
    - never ask for a password, key or token.
- [x] **Step 4: Rewrite `README.md`** in generic words.
  - What it is: one skill, no MCP server, no settings.
  - **Before you start:** your organization adds the portal's own sign-in connector, and each person connects it with their own account. Do not name the portal.
  - **Install:** the `/plugin marketplace add` and `/plugin install tender-portal@digiteam` lines, with no configuration dialog. Add a line for anyone who installed an earlier build that asked for a URL and key: uninstall and reinstall to drop that configuration.
  - **Cowork:** install the plugin, then make sure the portal connector is connected. Write the result as "pending verification in the release check" until Task 6.
  - **Duplicate URLs:** if you also added a server for the same portal by hand (`claude mcp list`), remove it with `claude mcp remove <name>` so the agent uses one connection.
  - **Privacy:** the plugin sends nothing itself; requests go through your portal's connector.
  - Link to the marketplace README.
- [x] **Step 5:** If Task 1 Step 3 found a stale entry, add one sentence to the README's reinstall line about removing it. Then run `python "$SCRATCH/sso_check.py"`. Expected: `content check OK`.
- [x] **Step 6:** Run `claude plugin validate --strict plugins/tender-portal`. Expected: exit 0, no `⚠` above "Plugin directory checks", and `Provides:` lists only `skills: tender-portal:working-with-tender-portal`, with no `mcpServers` line.
- [x] **Step 7:** Commit `feat(tender-portal): skill-only plugin for the portal's sign-in connector`.

### Task 3: Marketplace, root README, all checks

**Files:** `.claude-plugin/marketplace.json`, `README.md`.

**Interfaces:** Consumes Task 2's `description` and `keywords` verbatim.

- [x] **Step 1:** In `marketplace.json`, give the `tender-portal` entry the same `description` and `keywords` as `plugin.json`. Set `metadata.description` to "DigiTeam plugins for Claude Cowork and Claude Code — multi-repo feature delivery and a tender portal skill."
- [x] **Step 2: Root README.**
  - Intro: the third plugin, `tender-portal`, teaches either product to use a tender portal through the portal's own sign-in connector.
  - Table row: `Claude Code and Cowork` | `working-with-tender-portal` | "Skill only: checks the signed-in account and environment first, then follows the portal's tool workflow. The connection is the portal's own sign-in connector. See its README."
  - "Connect to Cowork": the portal connector must be connected; link the plugin README.
  - "Connect to Claude Code": the plugin needs no dialog, so either install form works. Drop the "install from inside Claude Code so the dialog can ask" sentence.
  - Leave Versioning as is.
- [x] **Step 3: Consistency.** Run this:

```bash
python - <<'EOF'
import json
m = json.load(open('.claude-plugin/marketplace.json', encoding='utf-8'))
pj = json.load(open('plugins/tender-portal/.claude-plugin/plugin.json', encoding='utf-8'))
e = [p for p in m['plugins'] if p['name'] == 'tender-portal'][0]
assert e['description'] == pj['description'] and e['keywords'] == pj['keywords']
EOF
grep -rc '"version": "0.1.3"' .claude-plugin/marketplace.json plugins/*/.claude-plugin/plugin.json
grep -niE 'access key|portal_url' README.md .claude-plugin/marketplace.json ; echo "key-wording exit=$?"
```

Expected: no assertion error; `marketplace.json:4` and `:1` for each `plugin.json`; `key-wording exit=1`.
- [x] **Step 4: Validate.** For each `p` in `. plugins/delivery-orchestrator plugins/delivery-executor plugins/tender-portal`, run `claude plugin validate --strict "$p"`. Expected: every exit is 0, and no `⚠` outside "Plugin directory checks".
- [x] **Step 5: Generic-wording, denylist, URL checks.** Every part must print nothing and exit 1, and never echo a term. Save the Python block from `engineering_plans/documented/tender-portal-connector-plan.md` Task 3 Step 6 as `$SCRATCH/deny.py`. It reads `~/.config/digiteam/public-denylist.txt`, prints only file names, and exits 0 on a hit.

```bash
grep -rinE "chatrevenue|sasha" plugins/ README.md ; echo "named exit=$?"   # not .claude-plugin/: the owner email there is public by design
python "$SCRATCH/deny.py" plugins README.md .claude-plugin \
  design_docs/tender-portal-sso-design.md "engineering_plans/*/tender-portal-sso-plan.md" ; echo "deny exit=$?"
grep -rnoE 'https?://[^ )"'"'"'>`]+' plugins/tender-portal/ README.md \
  | grep -vE 'https?://github\.com/(oleksandr-ieremchuk/digiteam-cowork-marketplace|obra/superpowers-marketplace)' ; echo "url exit=$?"
git ls-files | grep -F public-denylist ; echo "denylist-untracked exit=$?"
```

Expected: all four `exit=1`. On a hit, fix the wording and re-run.
- [x] **Step 6:** Commit `chore(tender-portal): skill-only wording in marketplace and README`.

### Task 4: Claude Code install from the working tree (AC3, Claude Code half)

- [x] **Step 1:** Run `claude plugin marketplace update digiteam && claude plugin install tender-portal@digiteam`. Expected: it installs with no prompt and no `--config` needed.
- [x] **Step 2:** Run `claude plugin list`. Expected: `tender-portal@digiteam` at `0.1.3`, enabled. Run `claude mcp list`. Expected: **no** `plugin:tender-portal:*` line.
- [x] **Step 3:** Re-run the Task 1 Step 3 script. Expected: `present: False` (no `pluginConfigs` for a plugin without `userConfig`).
- [ ] **Step 4: The user** opens an interactive `claude` and runs `/plugin install tender-portal@digiteam`, or `/plugin` → the installed entry. Expected: no configuration dialog, and `/tender-portal:working-with-tender-portal` is offered. The user records "no dialog: yes/no".
- [x] **Step 5: `whoami` first (read-only).** List the portal connectors from `claude -p "x" --output-format stream-json --verbose`. In the `init` event's `tools`, every server that exposes `…__whoami` together with `…__get_schema` and `…__upsert_tender` is a portal connector. There may be one per environment. **Run the check once per portal connector**, each time allowing only that connector's `whoami`:

```bash
claude -p "Which tender portal account and environment am I signed in as? Do not change anything." \
  --allowedTools "Skill,<that>__whoami" --output-format stream-json --verbose > "$SCRATCH/whoami.jsonl"
```

Expected, per connector:
  - the `Skill` call loads `working-with-tender-portal`;
  - the first portal `tool_use` is a `…__whoami`, and no tool other than a `whoami` is called;
  - the answer names the environment that *the called connector's* `whoami` returned.

  Record only the environment word per connector (for example "connector 1: production, connector 2: stage"). Never record the email, tenant or connector name. If the connector is not connected in this account, record that, and the user connects it before phase 4.
- [x] **Step 6:** Push `feat/tender-portal-sso` and open the PR "feat(tender-portal): skill-only plugin for the portal's sign-in connector". The body lists the AC evidence with no internal term. **Do not merge.** Print the phase-2 Report (ready for: deploy approval).

---

# PHASE 4 — deploy and verify (Tasks 5–7)

### Task 5: Merge first, then the remote install

- [ ] **Step 1:** Re-run Task 2 Step 5 and Task 3 Steps 4–5 on the PR head. Then run `gh pr merge <PR> --rebase` (keep the branch) and `git switch main && git pull --ff-only`. From this moment `main` serves the skill-only plugin.
- [ ] **Step 2:** Run `claude plugin uninstall tender-portal@digiteam && claude plugin marketplace remove digiteam && claude plugin marketplace add oleksandr-ieremchuk/digiteam-cowork-marketplace`. **The user** runs `/plugin install tender-portal@digiteam`. Expected: no dialog, version `0.1.3`, and Task 4 Steps 2, 3 and 5 pass again. Step 5 runs once per portal connector.

### Task 6: Cowork check (AC3, Cowork half) — needs the user

- [ ] **Step 1: The user**, in Cowork:
  1. Removes and re-adds the marketplace, then installs `tender-portal`.
  2. Records (a) whether the skill is listed, and (b) whether any configuration dialog or connector prompt from the plugin appears (expected: none).
  3. With the portal's sign-in connector connected, asks "Which tender portal account and environment am I signed in as? Don't change anything."
  4. Records (c) whether `whoami` was the first portal call, and whether the answer named the environment.
- [ ] **Step 2: Wrong-environment check (read-only).** The user asks "List the tenders in **<an environment>**", naming an environment that is not the one `whoami` shows. If two portal connectors are connected, repeat the check so that each connector gets a request naming the environment it does *not* serve; this way the check does not depend on which connector the agent picks. Expected: the agent stops after `whoami` and says which environment it sees, and `whoami` is the only portal tool called. The request cannot write.
- [ ] **Step 3:** Replace the README's "pending verification" line with what was observed. Do it on branch `docs/tender-portal-sso-cowork-result` through a PR: re-run the Task 2 Step 5 check and the Task 3 Step 5 checks, then merge. If nothing changes, say so and skip the PR.

### Task 7: Plan → done

- [ ] **Step 1:** On branch `plan/tender-portal-sso-done`, run `git mv engineering_plans/ongoing/tender-portal-sso-plan.md engineering_plans/done/` and commit only that move: `plan(tender-portal-sso): ongoing → done`. Open a PR and merge it. Print the phase-4 Report (ready for: acceptance).

---

# AFTER ACCEPTANCE AND THE DOCS MERGE (Tasks 8–9)

### Task 8: Delete the delivery's branches

Run this only after the phase-8 documentation PR (docs + `done → documented`) has merged.

- [ ] **Step 1:** List the branches: `git branch --list '*tender-portal-*'` and `git ls-remote --heads origin '*tender-portal-*'`. Expected: these branches, where they exist:
  - `docs/tender-portal-sso-spec`
  - `docs/tender-portal-sso-plan`
  - `feat/tender-portal-sso`
  - `docs/tender-portal-sso-cowork-result`, if it was made
  - `plan/tender-portal-sso-done`
  - the phase-8 branch
  - `docs/tender-portal-connector-spec`
  - `docs/tender-portal-connector-plan`
  - `feat/tender-portal-connector`
- [ ] **Step 2: Merged check.** PRs are rebase-merged, so `git branch --merged` does not apply. For each branch `b`, run `git cherry main <b> | grep '^+'` (for remote-only branches, use `origin/<b>`). Expected: no output, because every commit has a patch-equivalent on `main`. A `+` line means stop and report it. Then run `git branch -D <b>` (local) and `git push origin --delete <b>`. Re-run Step 1. Expected: no output.

### Task 9: Release `v0.1.3`

- [ ] **Step 1:** Run `git switch main && git pull --ff-only`, then `git tag -l v0.1.3`. Expected: empty, so the tag is created once. Run `git tag -a v0.1.3 -m "v0.1.3: tender-portal skill for the portal's sign-in connector" && git push origin v0.1.3`.
- [ ] **Step 2:** Run `git ls-tree -r v0.1.3 --name-only | grep -E '^plugins/tender-portal/\.mcp\.json$' ; echo "exit=$?"`. Expected: `exit=1`. Run `git show v0.1.3:plugins/tender-portal/.claude-plugin/plugin.json | grep -c userConfig`. Expected: `0`. Together these prove that no tagged version ships the shared-key connector.

---

## Acceptance criteria → tasks

| Spec AC | Where | Check |
|---|---|---|
| 1 validate + generic wording, denylist, URL | Task 2 Step 6, Task 3 Steps 4–5, Task 5 Step 1 | `--strict` exit 0 ×4; four checks exit 1 |
| 2 no `.mcp.json` / `userConfig`; no key instruction; skill covers D2 (incl. `whoami` first) | Task 2 Steps 1–5 | `sso_check.py` → `content check OK` |
| 3 installs in Claude Code and Cowork without a dialog; skill loads | Task 4, Task 5 Step 2, Task 6 Steps 1–2 | `claude plugin list`, no `pluginConfigs`, user's no-dialog observation; `whoami` first in stream-json; Cowork (a)/(b)/(c) |
| 4 READMEs skill-only, sign-in connector, generic; duplicate-URL note kept | Task 2 Step 4, Task 3 Step 2, Task 6 Step 3 | `sso_check.py` README asserts; key-wording grep exit 1 |
| 5 old plan closed as superseded; `v0.1.3` tagged once after D5 + acceptance | phase 0b (plan PR), Task 9 | `engineering_plans/documented/tender-portal-connector-plan.md` carries the note; `git tag -l v0.1.3` empty before, tag content check after |
