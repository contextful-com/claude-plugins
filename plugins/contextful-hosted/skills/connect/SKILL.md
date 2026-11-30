---
name: connect
description: Connects a Contextful account and chooses which projects it may read, then asks a first question that cites its sources. Use when someone asks to connect or sign in to Contextful, when the Contextful tools are missing or report that sign-in is needed, when an answer says no project or no prepared context, or when someone asks what this plugin can and cannot do. Works before sign-in.
---

# Connect your Contextful account

This plugin reads what a team has already prepared in Contextful: the Relevance Model and the cited committed source of the projects a person allows. It runs nothing on this machine, sees no local files and changes nothing in Contextful.

This guide does not run by itself when the plugin is installed. Use it when someone asks to connect, or when a Contextful tool is missing or reports sign-in. The person takes the sign-in steps themselves: you cannot type slash commands or approve a browser page for them.

## 1. Connect

If `contextful_projects` is in your tools and answers, go to step 3.

**Claude Code.** Installing the plugin does not sign in, and no sign-in prompt appears by itself. Ask the person to:

1. Type `/mcp`, choose the Contextful server, then choose Authenticate. A browser page opens.
2. When the browser page finishes, the tools work in the same session. If they are still not listed, type `/reload-plugins` or start a new session.

A first sign-in cannot happen under `claude -p`: use an interactive session.

**ChatGPT and Codex.** Connect Contextful where the host offers the plugin's connection, and finish the sign-in in the browser page it opens. A new conversation is sometimes needed before the tools appear.

**claude.ai and Claude Desktop chat.** Connect Contextful from the connector or plugin settings, and finish the sign-in in the browser page they open.

## 2. Choose project access

On the Contextful page, the person signs in with their Contextful account, chooses a Hub, and gives this connection general access or selected projects. Nothing is connected unless they approve it. Declining, closing the page or letting it expire saves nothing: start again from step 1 when ready.

Connecting again shows the access already given and never widens it unless the person chooses to. To review or remove a connection, they open `https://app.contextful.com/-/connections`.

## 3. Ask a first question

1. Call `contextful_projects`. It lists the projects this connection may read and whether each has prepared context.
2. Ask what the person wants to understand in one of those projects, then call `contextful_context` with that project and their task. `contextful_model` reads the Relevance Model, `contextful_grep` finds an exact word or identifier in every project at once, and `contextful_source` reads cited committed source.
3. Cite what you use: `model:<id>` for a Relevance Model node, `path:lines` for source. Answers read committed history and name the commit they serve (`revision`); they never describe the person's uncommitted work.

## When an answer says something else

| Answer | Say to the person |
|---|---|
| `connected_empty` or `no_accessible_context` | Connected, but this account has no Hub it can read yet. Once a team adds them to a Hub, connect again and choose it. |
| `no_prepared_context` | That project has no prepared context yet. It can be asked again after the team's training finishes. |
| `project_not_granted` | That project is outside this connection. Connect again and add it, or ask about one that is listed. |
| `role_cannot_read` | Their role in this Hub cannot read prepared context. A Hub admin can change it. |
| `hub_unavailable`, `knowledge_warming`, `model_unavailable`, `rate_limited` | Contextful is busy or still opening this project. Try again shortly. |
| The server needs sign-in | The connection expired or was removed. Sign in again from step 1. |

## What this plugin does not do

It reads committed history only. It does not see the working tree, run hooks, upload a repository, start training or collect transcripts; those tools do not exist here.

## Optional: the full local integration

Only if the person asks for hooks, repository onboarding or automatic updates, point them to the Contextful installer. It is separate, has its own sign-in, and asks before uploading anything. They run it themselves from a project folder, with the command Hub web's Connect page shows or:

```sh
curl -fsSL https://app.contextful.com/-/install.sh | sh -s -- install --hub https://app.contextful.com/YOUR-ORG
```

In PowerShell on Windows:

```powershell
& ([scriptblock]::Create((irm https://app.contextful.com/-/install.ps1))) install --hub https://app.contextful.com/YOUR-ORG
```

Neither needs Node.js.

Declining it, or a failed attempt, leaves this connection as it is. If Claude Code ends up with both, the installer offers to turn the hosted plugin off, and uninstalling it turns the hosted plugin back on. In Codex it does the same for a Contextful plugin or server set in Codex's settings files, but it cannot yet see a plugin added from the Codex plugin directory: if two sets of Contextful tools appear there, turn the hosted plugin off in Codex.
