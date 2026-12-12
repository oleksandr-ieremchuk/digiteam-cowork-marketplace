---
name: working-with-tender-portal
description: >
  Use whenever you read or write data in a tender portal through its MCP tools:
  creating or updating tenders, attaching tender documents, reading long
  tender documents, saving assessments or awards, or when the user mentions
  get_schema, upsert_tender, get_tender, list_tenders, attach_document,
  create_upload_link, save_assessment, set_award, read_case_text or
  get_file_link. Covers the order of calls, the writer name every write needs,
  how to send original documents, and how to handle the access key safely.
---

# Working with a tender portal

The portal stores tenders with their documents, assessments and awards, and
records every write in a change log under the writer's name. Its tools are
provided by this plugin's `tender-portal` MCP server. Follow these rules in
order.

## 1. Read the format first

Call `get_schema` before your first write in a session. It returns the JSON
Schema every tender record must match. Write records in that format. A record
that does not match is refused, and the error names the failing field. Fix that
field instead of guessing at others.

## 2. Name yourself on every write

Every write tool (`upsert_tender`, `attach_document`, `create_upload_link`,
`save_assessment`, `set_award`) takes a `writer` argument of the form
`<surface>:<agent>`, for example `claude-code:bid-review` or
`cowork:tender-collector`. It must match
`^[a-z][a-z0-9-]*:[a-z0-9][a-z0-9._-]*$`: lowercase, no spaces, one colon. Use
the same writer for the whole task, so the change log shows one coherent
author. If the user has not given you a writer name, choose a descriptive one
and tell them which you used.

## 3. Look before you create

Before creating a tender, check whether it already exists:

- `get_tender` with the id when you know it;
- otherwise `list_tenders` with filters such as `updated_since` or `source`.

`upsert_tender` creates the record or merges the given fields into the
existing one with the same id. Group objects merge key by key, and `null`
deletes a field. Send only the fields you mean to change.

## 4. Send documents the right way

- **Original files** (PDF, DOCX, XLSX and the like), and any file larger than
  a few KB:
  1. call `create_upload_link` with the tender id and the file name;
  2. upload the file right away with an HTTP `PUT` to the returned `url`,
     sending every header the link returns, before `expires_at`. The link is
     short-lived and write-only;
  3. call `attach_document` with the same id and file name and **only**
     `upload_id`.
- **Text you already have** (extracted text, notes): `attach_document` with
  `content_text`.
- **Tiny files only:** `content_base64`. Writing base64 out costs a lot of
  output, so prefer the upload link.

Give `attach_document` exactly one of `upload_id`, `content_text` or
`content_base64`. If the name is already taken, the portal adds a suffix, so
use the file name it returns.

## 5. Read long documents in pages

Use `read_case_text` with the tender id and the document name as `part`. Keep
calling with `offset` set to the returned `next_offset` until it is null.
Don't try to read a whole large document in one call. For a download link to a
stored file, use `get_file_link`. Its links are short-lived and read-only.

## 6. Assessments and awards

`save_assessment` replaces the assessment that is shown. Earlier assessments
stay in the change log, so write the complete assessment each time.
`set_award` merges keys into the award group. Both carry `writer`.

## 7. Errors and the access key

Errors come back as `{error: {code, message}}`. Read the `message`: it usually
names what to fix.

`UNAUTHORIZED` means the access key is missing or wrong. Tell the user to fix
it outside the chat:

- in Claude Code: `/plugin configure tender-portal@digiteam`;
- in Cowork: re-enter the key in the connector's settings.

**Never** ask the user to paste the access key into the chat, and never write
it into a file, a command line, a commit or a record. The key belongs only in
the plugin's configuration dialog or the connector settings.
