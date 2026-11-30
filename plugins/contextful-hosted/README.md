# Contextful (hosted plugin)

Read what your team has already prepared in Contextful from Claude: the Relevance Model and the cited
committed source of the projects you allow. The plugin connects to `https://mcp.contextful.com/mcp`. It runs
nothing on this machine and changes nothing in Contextful.

## Install

In Claude Code, add this marketplace and install the plugin in one step:

```text
/plugin install contextful-hosted --marketplace contextful-com/claude-plugins
```

Or add the marketplace first with `/plugin marketplace add contextful-com/claude-plugins`, then run
`/plugin install contextful-hosted@contextful`. If you have no SSH key for GitHub, set
`CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` so the marketplace is cloned over HTTPS.

The claude.ai directory listing installs the same plugin.

Updates from this marketplace are off by default. To receive them, run `/plugin`, open the **Marketplaces** tab,
select `contextful` and choose **Enable auto-update**.

## Connect

Installing does not sign you in. In Claude Code, type `/mcp`, choose the Contextful server and choose
Authenticate. Sign in with your Contextful account in the browser page that opens, then choose which projects
this connection may read. If you get stuck, ask Claude for the `connect` skill.

To review or remove the connection later, open `https://app.contextful.com/-/connections`.

## What it sends and reads

- **Sends to Contextful**, only when Claude calls one of the plugin's tools: the project IDs, the task or question
  text, the search words, and the paths, lines or symbols to read. Sign-in tokens travel with each call.
- **Reads back**: the Relevance Model and committed source of the projects this connection may read. Each
  answer names the commit it was read from.
- **Never touches** your local files, working tree or uncommitted changes. It runs no hooks and no local process,
  uploads no repository, starts no training and collects no transcripts.

How Contextful handles what it receives is in the [privacy notice](https://contextful.com/privacy).

## Tools

All five tools are read-only: `contextful_projects`, `contextful_context`, `contextful_model`,
`contextful_grep` (an exact word or identifier in every granted project at once) and `contextful_source`.

## Version

The version is the Contextful client release that was current when this package last changed. The package
contains no code from that client: its tools come from `https://mcp.contextful.com/mcp`, so they change with
Contextful, not with this version.

## License

Apache License 2.0 (`LICENSE`). The license grants no rights to the Contextful name or logo.
