---
name: jai-feedback
description: >
  Get feedback, critique, or validation from Agent J.ai. Use this skill when asked to
  validate a demo scenario, get JAI's opinion on content, send a prompt to JAI, or
  review demo scenarios against JAI. Requires the mcp-jai MCP server to be active.
---

## Using Agent J.ai for feedback

When asked to get feedback or validation from JAI, follow this workflow:

### 1. Start a fresh conversation (if starting a new topic)

Use the `start_new_conversation` tool from the `jai` MCP server to ensure you're
working in a clean session rather than an existing thread.

### 2. Send the prompt

Use the `send_message` tool to post your prompt to JAI. Structure prompts clearly:
- Open with the **context** (what you're building, for whom)
- State the **specific questions** you want answered (number them)
- Ask for **specific, actionable feedback** — avoid open-ended questions

Example prompt structure:
```
I'm building [description]. Here is [the thing to review]:

[content]

Please give me specific, actionable feedback on:
1. [question 1]
2. [question 2]
3. [question 3]
```

### 3. Wait for and capture the response

The `send_message` tool waits for JAI's response to stabilise before returning.
The default timeout is 120 seconds — increase `timeout_seconds` for complex prompts.

### 4. Parse and present the feedback

After receiving JAI's response:
- Extract the key points per question asked
- Flag any critical gaps or concerns JAI raised
- Summarise actionable next steps
- If JAI's response raises follow-up questions, use `send_message` again in the
  same session (without calling `start_new_conversation`)

### 5. Save to file (optional)

If the user wants to persist the feedback, write it to `scripts/jai_feedback.md`
using the format:
```markdown
# Agent J.ai Feedback — [topic]
**Date:** [date]

## Prompt
[the prompt sent]

---

## Response
[JAI's response]

---

## Action Items
[parsed action items]
```

## Caveats

- The MCP server opens a visible Microsoft Edge window on first use. The user may
  need to sign in if the session has expired.
- If `send_message` returns an input-not-found error, the JAI UI selectors may have
  changed. Ask the user to update `INPUT_SELECTORS` in the MCP server source.
- JAI may take 30–90 seconds to respond to complex prompts.
