---
name: add-context
description: Send what the person knows (decisions, constraints, notes, or the text of files they name) to Rivora's Memory Inbox, where a person approves it. Use when the person says "add this to Rivora", "send this context to Rivora", "tell Rivora that …", or wants notes or documents kept as product memory.
---

# Add context to Rivora

Rivora's memory is what the team has confirmed. Context sent from here lands in the Memory Inbox, and nothing is used until a person approves it in Rivora. This skill sends it with the `add_context` tool.

Use the Rivora tools only. Never call Rivora's web address or API yourself, and never ask the person for a token, password or key.

## 1. Collect it

Take the context from the person's message, or from files they name. Read a named file with your own file tools and use its text. Send nothing from files they didn't name.

## 2. Turn it into items

Each item has:

- `title`: a short title, up to 180 characters;
- `text`: what is known, up to 2,000 characters, in the person's or the file's own words;
- `kind`: `decision` when it records a choice that was made, `constraint` for a must or a must-not, otherwise `note`.

Send up to 10 items in one call. For a long file, pick the passages that state a decision, a constraint or a fact, and tell the person what you left out.

## 3. Check before sending

- Take out passwords, keys, tokens, `.env` contents, connection strings and personal details. Rivora refuses anything that looks like a secret and adds nothing.
- Show the items and ask the person to confirm, because they leave this machine. Skip the question only when they gave you the exact text and asked you to send it.

## 4. Send it

Call `add_context` with the items. Sending the same text again adds nothing new.

## 5. Show the result

For each item, give its `status`: "Waiting for approval", "Already approved" or "Turned down earlier". Also say when:

- `personal_details_removed` is true: Rivora took personal details out before keeping it;
- `kept_from_ai` is true: the text read like instructions to an AI, so Rivora keeps it for a person to look at and never sends it to a model.

Then give `added` and `already_there`, the Memory Inbox `link` and the `next_step`.

## Approvals stay in Rivora

A person approves or turns down each item in Rivora's Memory Inbox. Until then it is not used anywhere: not in answers, not in generation, not by other agents.

## When Rivora says no

Show Rivora's message to the person as it is, then:

- **"Reconnect Rivora to allow …"**: the connection was made before this permission existed, and Rivora never widens a connection by itself. Tell the person to run `/mcp`, choose the Rivora server, clear its authentication, then authenticate again and tick the box the message names on Rivora's page. If their Rivora connection comes from claude.ai (a claude.ai connector), they disconnect and connect it again in claude.ai under Settings → Connectors instead. Try again only after they say it's done.
- **"Your role in this workspace can't do this."**: their role (for example Reviewer) can only read here, so reconnecting won't help. They can ask a workspace owner.
- **"This needs a person's sign-in."**: the connection uses a workspace key. They need to connect with their own Rivora sign-in.
- **"Rivora can't keep that: it looks like it holds a password, key or token."**: nothing was added. Remove that part and send again.
- **"Too many changes from this connection …"**: wait a minute before the next change.
- **Anything else**: say what Rivora said and stop. Don't retry in a loop or look for another way in.
