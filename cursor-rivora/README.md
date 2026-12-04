# Rivora Cursor plugin

Cursor plugin for Rivora: build from a published feature-pack handoff, and work with your Rivora workspace from Cursor. See what's waiting on you, answer questions, capture ideas and add context for review.

Connecting opens Rivora in the browser. The person signs in with their Rivora account, and Cursor keeps the access token from that login. The plugin does not ask for a pasted token.

## The Rivora address

The plugin connects to `https://api.rivoraconnect.com.au/mcp/`. Keep the slash at the end.

## Connect

If you already added Rivora to Cursor with a workspace token, remove that entry from your MCP settings first. An older token entry stops the sign-in from starting.

1. Reload Cursor after installing the plugin (**Developer: Reload Window**).
2. Open Customize and choose Connect on the Rivora MCP server.
3. Sign in on the Rivora page with the same account used in Rivora. Choose the workspace when more than one is available, tick what Cursor may do, and press Allow.
4. Return to Cursor. The Rivora server should show as connected.

The access token follows that person and the workspace they confirmed. Reading approved handoffs is always included. The other permissions are granted only when the person ticks them and their role allows them: reading memory, rules and questions; sending suggestions; capturing ideas and adding context; answering questions. A Reviewer can only allow reading.

## Reconnect to allow more

A connection keeps what was allowed when it was made. If the agent says "Reconnect Rivora to allow …", disconnect Rivora in Cursor's MCP settings, connect it again and tick the box the message names.

## Use

In a repository you are allowed to change, type `/implement-from-handoff`, or type `@` and attach that skill. You can also name a Rivora feature, handoff id, or version pin. The agent should state the version pin and content hash, then edit the open repository.

The other skills:

- `/whats-waiting`: your ideas, your features and the questions waiting for an answer, with links.
- `/answer-my-questions`: go through a feature's questions one at a time and save your answers.
- `/capture-idea`: capture a new idea on a product and get its link.
- `/add-context`: send notes, or the text of files you name, to the Memory Inbox for review.

Nothing here approves or publishes. Each change returns a link to the Rivora screen where a person reviews it.

Useful checks:

1. List the Rivora MCP tools.
2. Find the latest handoff for a feature and product.
3. Read that handoff and report its version pin, content hash, and open questions.

## Install

Install **Rivora** from the Cursor Marketplace. To try it before it is listed, use a local install.

## Local install

Cursor loads unpackaged plugins from the user plugins directory. From a clone of this repository, copy the folder. A link that points outside that directory is skipped.

```powershell
$dest = Join-Path $env:USERPROFILE ".cursor\plugins\local\rivora"
New-Item -ItemType Directory -Force (Split-Path $dest) | Out-Null
if (Test-Path $dest) { Remove-Item -LiteralPath $dest -Recurse -Force }
Copy-Item -LiteralPath "$PWD\cursor-rivora" -Destination $dest -Recurse
```

## Layout

```text
cursor-rivora/
  .cursor-plugin/plugin.json
  assets/logo.png
  mcp.json
  skills/implement-from-handoff/SKILL.md
  skills/whats-waiting/SKILL.md
  skills/answer-my-questions/SKILL.md
  skills/capture-idea/SKILL.md
  skills/add-context/SKILL.md
  README.md
```

The MCP server name is `rivora`. The public OAuth client id is `rivora-cursor`. Tools are `find_handoffs`, `get_handoff`, `get_handoff_section`, `list_handoff_citations`, `search_handoff_evidence`, `list_handoff_open_questions`, `propose_handoff_changes`, `search_context`, `my_work`, `list_questions`, `capture_idea`, `answer_question`, and `add_context`.
