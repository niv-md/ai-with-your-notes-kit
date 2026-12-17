---
title: "AI with your notes kit: prompts, rules and checks"
niv:
  version: 1
  icon: ph:terminal-window:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-ai-with-your-notes-kit.png
  properties:
    - id: title
      label: Title
      type: text
      value: "AI with your notes kit: prompts, rules and checks"
---

# AI with your notes kit

Ask any AI agent that can open a folder about your own Markdown notes, and get answers you can check. The kit has practice notes from a group project, with a changed date and a missing owner, rules your agent reads from the folder, prompts that force a citation, a checklist, an answer key, and a gallery of wrong answers with the check that catches each one.

Goes with the Niv Academy guide "Use any AI agent with your notes and make it cite sources".

```niv:button
label: Use any AI agent with your notes and make it cite sources
link: [[Use any AI agent with your notes and make it cite sources]]
```

## The rule

Every answer names the note it came from and quotes the line. When the notes don't say something, the answer says so instead of guessing. Everything in this kit pushes your agent toward that rule, and gives you a way to check it.

## What's inside

| File | What it is |
|---|---|
| `Group project/` | The practice notes, and the only folder your agent opens: Brief, Professor's email and Who does what, plus a CLAUDE.md and an AGENTS.md with the rules. |
| `Agent rules.md` | The same rules, to paste into the CLAUDE.md or AGENTS.md of your own notes folder. |
| `Prompts.md` | Seven prompts: answer, compare, summarize, find contradictions, find what's missing, write a decision, check your own answer. |
| `Check an answer.md` | Predict first, then three checks on any answer. |
| `Answers.md` | What a good answer to each prompt contains, for the practice notes. Read it after you've tried. |
| `Failure gallery.md` | Five wrong answers and the check that catches each. |
| `Decision template.md` | Where a checked answer becomes a decision, next to its sources. |
| `Your own sources.md` | A worksheet for doing it again with sources of your own. |

> [!tip]
> The answer key and the templates sit outside `Group project/` on purpose: if your agent could read them, it could quote the answer key instead of the notes.

## Start in 5 minutes

1. **Copy this folder** somewhere on your computer. It's plain Markdown: open it in Niv or any editor.
2. **Open `Group project/` in your agent.** Any agent that can open a folder on your computer works. Use the one you have; its own docs show how:
   - Claude app, in Claude Code: [Claude Code desktop docs](https://code.claude.com/docs/en/desktop)
   - Claude Code in a terminal: run `claude` in the folder. [Claude Code docs](https://code.claude.com/docs/en/setup)
   - ChatGPT app: add the folder to a project. [ChatGPT projects docs](https://learn.chatgpt.com/docs/projects)
   - Codex in a terminal: run `codex` in the folder. [Codex CLI docs](https://learn.chatgpt.com/docs/codex/cli)
   - OpenCode: run `opencode` in the folder. [OpenCode docs](https://opencode.ai/docs/)
   - Cursor: open the folder in Cursor. [Cursor docs](https://cursor.com/docs)
   - Grok: run `grok` in the folder. [Grok Build docs](https://docs.x.ai/build/overview)
   - Antigravity, from Google: open the folder in Antigravity. [Antigravity docs](https://antigravity.google/docs)
3. **The rules are already there.** `Group project/` has a CLAUDE.md, for Claude, and an AGENTS.md, for ChatGPT, Codex and OpenCode, with the same rules. Your agent reads the one it knows when it opens the folder. If your agent's docs name another file, copy the rules there.
4. **Predict, ask, check.** Write your own answer to prompt 1 first, as [[Check an answer]] asks. Then paste prompt 1 from [[Prompts]] and run the checks. Compare with [[Answers]] when you're done.
5. **Keep the decision.** Write what you decided in a note called Decisions, inside `Group project/`, with [[Decision template]].

**Done when** you've run prompts 1 and 5, every date and name in the answers is traced to a line, and asking "as of week 5" changed the answer.

On Mac or Windows, if the kit is open in Niv, right-click an empty spot in Niv's sidebar and choose **Open in Terminal**, then run `cd "Group project"`, to start a terminal agent there.

> [!warning]
> What your agent reads goes to the company that runs it, under its terms. Practise with the sample notes before you point it at client or personal notes.

## For your own notes

Open the CLAUDE.md or AGENTS.md in your own notes folder and paste the rules from [[Agent rules]] at the end. When Niv opens a folder, it creates both files if they aren't there, and it never replaces ones you already have, so add to them; don't overwrite them. Then use [[Your own sources]].

## In Niv's chat

Niv's chat runs the AI agent you already use, on your device, with your own account: Claude Code, Codex, Cursor, Grok, OpenCode or Antigravity. Choose it in the menu under the message box, type **@** to bring a note into the message, and paste a prompt.

## Optional: niv mcp

`niv mcp` lets an agent that supports MCP list your notes, search them by words in their title or text, and read one by name. It can't change your notes. Your agent reads the files without it. Setup is at [Niv MCP server](https://niv.md/mcp).

Niv is free on Mac, Windows and Linux; iOS and Android coming soon.

```niv:button
label: Download Niv
link: https://niv.md/download
style: primary
```
