# Rivora for Claude Code

Work with your Rivora workspace without leaving Claude Code.

Rivora Product OS turns a feature request into a reviewed feature pack, and keeps the decisions,
rules and answers your team confirms as the product's memory. When a pack is approved, Rivora
freezes it into a version-pinned handoff. This plugin connects Claude Code to Rivora and adds
skills to build from a handoff, see what's waiting on you, answer questions, capture ideas and
add context for review.

## Install

```bash
claude plugin marketplace add anurag-rivora/rivora-plugins
claude plugin install rivora@rivora
```

Then start Claude Code, run `/mcp`, choose **rivora** and sign in with your Rivora account.
Pick the workspace when you have more than one, tick what Claude Code may do, and press Allow.
No token is copied.

## Use

| Skill | Try |
|---|---|
| `/rivora:implement-from-handoff` | `/rivora:implement-from-handoff invoice reminders` |
| `/rivora:whats-waiting` | "What's waiting on me in Rivora?" |
| `/rivora:answer-my-questions` | "Answer my questions on invoice reminders." |
| `/rivora:capture-idea` | "Capture this idea in Rivora: reminders by SMS for overdue invoices." |
| `/rivora:add-context` | "Add the decisions in docs/billing.md to Rivora." |

Rivora's own prompts, "Implement a feature from Rivora" and "Review open questions for a
feature", also appear in the `/` menu.

## What it can do

You choose on Rivora's sign-in page, and your role decides what you can choose:

- **Read** approved handoffs in the workspace you chose; if you allow it, also its memory,
  business rules and questions. Drafts never leave Rivora.
- **Send** only what you allowed: ideas, answers under your name, context for the Memory Inbox,
  and suggestions on an approved handoff. Each one links to the Rivora screen where a person
  reviews it.
- **Never** approve, publish, regenerate an approved part or push to Jira.

## Reconnect to allow more

A connection keeps what you allowed when you made it. If Claude says "Reconnect Rivora to allow
…", run `/mcp`, choose **rivora**, clear its authentication, then authenticate again and tick the
box it names.

If you also added Rivora as a claude.ai connector with the same address, Claude Code uses that
connection instead of the plugin's. Reconnect it in claude.ai under Settings → Connectors.

## Disconnect

In Rivora, open Settings → Integrations → Agent access → Connected agents and press Revoke.
Remove the plugin with `claude plugin uninstall rivora@rivora`.

Help: https://rivoraconnect.com.au/contact · Privacy: https://rivoraconnect.com.au/privacy
