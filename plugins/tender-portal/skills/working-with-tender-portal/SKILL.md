---
name: working-with-tender-portal
description: >
  Use whenever you read or write data in a tender portal through its MCP tools:
  checking which account and environment you are signed in to, creating or
  updating tenders, attaching tender documents, reading long tender documents,
  saving assessments or awards, or when the user mentions whoami, get_schema,
  upsert_tender, get_tender, list_tenders, attach_document, create_upload_link,
  save_assessment, set_award, read_case_text or get_file_link. Covers checking
  the signed-in account first, the order of calls, the optional writer label,
  how to send original documents, and what access errors mean.
---

# Working with a tender portal

The portal stores tenders with their documents, assessments and awards, and
records every write in a change log. Its tools come from the portal's own
connector, which each person connects with their own account. You see and
change only what that account may see. Follow these rules in order.

## 1. Check who and where you are

Call `whoami` before any other portal tool. It returns the signed-in account
(email, tenant, account type, tabs, auth) and the environment: stage or
production. Confirm the account and the environment are the ones the user
means, then apply exactly one of these cases:

- If the user named an environment and `whoami` shows another, **stop** and say which environment it shows. Do not call any other portal tool.
- If the user named no environment and `whoami` shows production, continue, and name the environment in your answer. Unattended runs (a scheduled task, for example) must not stall here.
- If the user named no environment and `whoami` shows stage or a test environment, **stop** and ask the user whether to continue there.

If several portal connectors are connected (one per environment, say), use the
one whose `whoami` shows the environment the user named.

## 2. Read the format first

Call `get_schema` before your first write in a session. It returns the JSON
Schema every tender record must match. Write records in that format. A record
that does not match is refused, and the error names the failing field. Fix that
field instead of guessing at others.

## 3. Label your writes (optional)

The write tools (`upsert_tender`, `attach_document`, `create_upload_link`,
`save_assessment`, `set_award`) take an optional `writer` argument. It is an
agent label for the change log, of the form `<surface>:<agent>`, for example
`claude-code:bid-review` or `cowork:tender-collector`. When you give it, it
must match `^[a-z][a-z0-9-]*:[a-z0-9][a-z0-9._-]*$`: lowercase, no spaces, one
colon. Use the same label for the whole task. The person's identity comes from
the sign-in, so never put a person's name or email in it.

## 4. Look before you create

Before creating a tender, check whether it already exists:

- `get_tender` with the id when you know it;
- otherwise `list_tenders` with filters such as `updated_since` or `source`.

`NOT_FOUND` from `get_tender` can mean the tender is outside what you may see,
not only that it does not exist. If the user expects it to exist, ask them
before you create one with the same id.

`upsert_tender` creates the record or merges the given fields into the
existing one with the same id. Group objects merge key by key, and `null`
deletes a field. Send only the fields you mean to change.

## 5. Send documents the right way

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

## 6. Read long documents in pages

Use `read_case_text` with the tender id and the document name as `part`. Keep
calling with `offset` set to the returned `next_offset` until it is null.
Don't try to read a whole large document in one call. For a download link to a
stored file, use `get_file_link`. Its links are short-lived and read-only.

## 7. Assessments and awards

`save_assessment` replaces the assessment that is shown. Earlier assessments
stay in the change log, so write the complete assessment each time.
`set_award` merges keys into the award group.

## 8. Errors and access

Errors come back as `{error: {code, message}}`. Read the `message`: it usually
names what to fix.

- `NOT_FOUND`: the record is not there, or it is outside what you may see.
- `FORBIDDEN`: your account has no access to it at all. Tell the user; do not
  retry with other ids.
- An authorization failure (the sign-in is missing or expired): tell the user
  to reconnect the portal connector in their client's connector settings, then
  try again.

Never ask the user for a password or any other credential. Signing in happens
only in the connector.
