# tender-portal

**Install this into Claude Code, and into Cowork if you use it there.** It
connects the agent to a tender portal's remote MCP server and teaches it how to
use the portal's tools.

It contains:

- one MCP server, **`tender-portal`**: a remote `http` server. Its URL and its
  `Authorization: Bearer <key>` header come from the values you enter at install
  time. Nothing about your portal is stored in this repository;
- one skill, **`working-with-tender-portal`**: read the schema first, put a
  `writer` name on every write, check for an existing record before creating
  one, send original documents through an upload link, read long documents in
  pages, and never paste the access key into a chat.

## Install in Claude Code

```
/plugin marketplace add oleksandr-ieremchuk/digiteam-cowork-marketplace
/plugin install tender-portal@digiteam
```

The install dialog asks for two values:

| Option | What to enter | Where it is kept |
|---|---|---|
| `portal_url` | the full MCP endpoint URL of your portal, exactly as the portal shows it (https) | `pluginConfigs` in your user `settings.json` |
| `access_key` | the portal's access key (the input is masked) | Claude Code's credential store, not `settings.json` |

Enter the key only in that dialog. The shell command `claude plugin install`
does not prompt, and passing the key with `--config` would leave it in your
shell history. To change either value later, run
`/plugin configure tender-portal@digiteam`.

After installing, `claude mcp list` shows `plugin:tender-portal:tender-portal`.
If you had already added a server for the same portal by hand, remove it
(`claude mcp remove <name>`) so the agent uses a single connection.

## Cowork

Cowork result: pending verification in the release check.

What the documentation says: installing a plugin in Cowork does not add or sign
you in to its connectors; you open the plugin's Connectors tab afterwards. In an
organization, an Owner adds the connector under Organization settings >
Connectors. If Cowork does not ask for the URL and key, the fallback is for an
Owner to add the portal as a custom connector with the same URL and a request
header `Authorization: Bearer <key>`. The plugin's skill works the same way with
that connector. The portal must be reachable from the public internet.

## Privacy

The plugin sends requests only to the URL you configure. It collects nothing
itself.

Install instructions for the other plugins, and the repo conventions, are in
the [marketplace README](../../README.md).
