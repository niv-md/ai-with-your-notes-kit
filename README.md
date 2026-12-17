---
title: "Claude Code with your notes kit: prompts, rules and checks"
niv:
  version: 1
  icon: ph:terminal-window:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-claude-code-kit.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Claude Code with your notes kit: prompts, rules and checks"
---

# Claude Code with your notes kit

Ask Claude Code about your own Markdown notes and get answers you can check. The kit has practice notes with a real gap and a real price change, prompts that force a citation, rules for your CLAUDE.md, a checklist, an answer key, and a gallery of wrong answers with the check that catches each one.

Goes with the Niv Academy guide "Use Claude Code with your Markdown notes".

## The rule

Every answer names the note it came from and quotes the line. When the notes don't say something, the answer says so instead of guessing. Everything in this kit pushes Claude Code toward that rule, and gives you a way to check it.

## What's inside

| File | What it is |
|---|---|
| `Supplier test/` | The practice notes, and the only folder Claude Code reads. Supplier A and Supplier B are the notes from the guide. A later price email and a lead-time note make the answers harder. |
| `CLAUDE.md rules.md` | Rules to paste into your CLAUDE.md: cite the note and the line, never fill a gap, no invented currency, newest note wins. |
| `Prompts.md` | Seven prompts: answer, compare, summarize, find contradictions, find what's missing, write a decision, check your own answer. |
| `Check an answer.md` | Predict first, then three checks on any answer. |
| `Answers.md` | What a good answer to each prompt contains, for the practice notes. Read it after you've tried. |
| `Failure gallery.md` | Five wrong answers and the check that catches each. |
| `Decision template.md` | Where a checked answer becomes a decision, next to its sources. |
| `Your own sources.md` | A worksheet for doing it again with two sources of your own. |

> [!tip]
> The answer key and the templates sit outside `Supplier test/` on purpose: if Claude Code could read them, it could quote the answer key instead of the notes.

## Start in 5 minutes

1. **Copy this folder** somewhere on your computer. It's plain Markdown: open it in Niv or any editor.
2. **Install Claude Code** if you don't have it:

```bash
# macOS, Linux
curl -fsSL https://claude.ai/install.sh | bash
# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex
```

Open a new terminal and run `claude` to sign in.

3. **Add the rules.** When Niv opens a folder, it creates a CLAUDE.md there if there isn't one, and it never replaces one you already have. Open that CLAUDE.md and paste the rules from **CLAUDE.md rules** at the end; don't replace the file. Not using Niv? Create a file called `CLAUDE.md` inside `Supplier test/` and paste the rules into it.
4. **Open a terminal in `Supplier test/`.** On Mac or Windows, right-click an empty spot in Niv's sidebar, choose **Open in Terminal**, then run `cd "Supplier test"`. On Linux, `cd` into it yourself. Then run `claude`. Claude Code reads CLAUDE.md files from the folder it starts in and from the folders above it.
5. **Predict, ask, check.** Write your own answer to prompt 1 first, as [[Check an answer]] asks. Then paste prompt 1 from [[Prompts]] and run the checks. Compare with [[Answers]] when you're done.

**Done when** you've run prompt 1 and prompt 5, every number in Claude's answers is traced to a line, and asking again at 299 units changed the answer.

> [!warning]
> What Claude Code reads goes to Anthropic, under its terms. Practise with the sample notes before you point it at client or personal notes.

## Optional: niv mcp

`niv mcp` gives Claude Code tools to list your notes, search them by words in their title or text, and read one by name. It can't change your notes. It can also read a Space's databases and change their rows. Claude Code reads the files without it.

From inside `Supplier test/`:

```bash
claude mcp add niv -- niv mcp --folder "$PWD"
```

This adds niv for this folder only, and only for you. Start `claude` again in the same folder. Install niv and read more at [Niv MCP server](https://niv.md/mcp).

## Using it in Niv's chat

Niv's chat runs the Claude Code you installed, on your device, with your own account. Choose a Claude Code model in the menu under the message box, type **@** to bring a note into the message, and paste a prompt.

Niv is free on Mac, Windows and Linux; iOS and Android coming soon.

```niv:button
label: Download Niv
link: https://niv.md/download
style: primary
```
