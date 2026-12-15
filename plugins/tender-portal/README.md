# tender-portal

**Install this into Claude Code, and into Cowork if you use it there.** It
teaches the agent how to work with a tender portal through the portal's own
sign-in connector.

It contains one skill, **`working-with-tender-portal`**. It has no MCP server
and no settings. The skill:

- checks the signed-in account and environment first (`whoami`), and stops
  when the environment is not the one you meant;
- reads the schema before writing and looks a record up before creating it;
- sends original documents through an upload link and reads long documents in
  pages;
- explains what access errors mean.

## Before you start

The connection comes from your portal's connector, not from this plugin. Your
organization adds the portal's sign-in connector once, and each person
connects it with their own account. The agent then sees only what that account
may see.

## Install in Claude Code

```
/plugin marketplace add oleksandr-ieremchuk/digiteam-cowork-marketplace
/plugin install tender-portal@digiteam
```

No configuration dialog appears, so `claude plugin install
tender-portal@digiteam` from a shell works too. If you installed an earlier
build that asked for a portal URL and key, uninstall it and install it again
to drop that configuration.

If you also added a server for the same portal by hand (see `claude mcp
list`), remove it with `claude mcp remove <name>` so the agent uses one
connection.

## Cowork

Install `tender-portal` from the `digiteam` marketplace, then make sure your
portal's connector is connected in Cowork.

Cowork result: pending verification in the release check.

## Privacy

The plugin sends nothing itself. Requests go through your portal's connector,
under your own sign-in.

Install instructions for the other plugins, and the repo conventions, are in
the [marketplace README](../../README.md).
