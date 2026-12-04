# Rivora plugins

Plugins that connect coding agents to [Rivora Product OS](https://rivoraconnect.com.au).

Rivora turns a feature request into a reviewed feature pack, and keeps the decisions, rules and
answers your team confirms as the product's memory. When a pack is approved, Rivora freezes it
into a version-pinned handoff. These plugins let your coding agent build from that handoff, and
work with your Rivora workspace from where you already are: see what's waiting on you, capture
ideas, answer questions and add context for review. You sign in with your Rivora account; no
token is copied.

| Tool | Folder | Install |
|---|---|---|
| Claude Code | [`claude-rivora`](claude-rivora) | `claude plugin marketplace add anurag-rivora/rivora-plugins`, then `claude plugin install rivora@rivora` |
| Cursor | [`cursor-rivora`](cursor-rivora) | From the Cursor Marketplace, or see the folder's README |

Claude (claude.ai), ChatGPT and Codex connect straight to the Rivora server:
`https://api.rivoraconnect.com.au/mcp/`

## Skills

| Skill | What it does |
|---|---|
| `implement-from-handoff` | Builds a feature in the open repository from its approved handoff |
| `whats-waiting` | Shows your ideas, your features and the questions waiting for an answer, with links |
| `answer-my-questions` | Goes through a feature's questions one at a time and saves your answers |
| `capture-idea` | Captures a new idea on a product and gives you its link |
| `add-context` | Sends notes, or the text of files you name, to the Memory Inbox for review |

## What a connected agent can do

When you sign in, you choose the workspace and tick what the agent may do. Your role in the
workspace decides which boxes you can tick; a Reviewer can only allow reading.

- **Read** approved handoffs in that workspace. If you allow it, also its memory, business rules
  and questions: only what Rivora's own AI may use. Drafts never leave Rivora.
- **Send**, only what you allowed: ideas, answers to questions under your name, context for the
  Memory Inbox, and suggestions on an approved handoff. Each one returns a link to the Rivora
  screen where a person reviews it.
- **Never** approve, publish, regenerate an approved part or push to Jira. Those stay in Rivora.

A connection made before a permission existed keeps what it had. The agent then says "Reconnect
Rivora to allow …": sign in again and tick the new box.

## What the plugins install

Each plugin adds one MCP server, `https://api.rivoraconnect.com.au/mcp/`, and the five skills
above. You sign in on the Rivora page in your browser. The plugins add no hooks, commands, scripts
or tool permissions, so your coding agent's own permission settings still apply.

## Security

To report a security problem, follow [SECURITY.md](SECURITY.md). Please keep reports out of
public issues.

## Support

- Contact: https://rivoraconnect.com.au/contact
- Privacy: https://rivoraconnect.com.au/privacy
- Terms: https://rivoraconnect.com.au/terms
