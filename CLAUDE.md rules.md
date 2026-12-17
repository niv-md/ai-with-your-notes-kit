---
title: "CLAUDE.md rules that make Claude Code cite your notes"
niv:
  version: 1
  icon: ph:gear-six:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-claude-code-practice.png
  properties:
    - id: title
      label: Title
      type: text
      value: "CLAUDE.md rules that make Claude Code cite your notes"
---

> [!tip] How to use this note (delete this box)
> Paste everything below the line at the end of the CLAUDE.md in your notes folder. Niv creates that file when it opens a folder and never replaces one you have, so add to it; don't overwrite it.
> **Done when:** you ask a question the notes can't answer, and Claude Code says "The notes don't say".
> **Common mistake:** pasting the rules into a folder above the one where you start `claude`, then starting it somewhere else. Start `claude` in the notes folder or below it.

These rules back up the prompts in [[Prompts]]. Check what they produce with [[Check an answer]].

---

## Answer only from the notes

- Use only what the notes in this folder say. Don't add facts from your own knowledge unless I ask, and when I do, mark them as not from the notes.
- For every fact or number you use, name the note and quote the line, like this: (Supplier B: "Price: 4.20 per unit.").
- If the notes don't say something, write "The notes don't say" and name what's missing. Never fill a gap with a guess, an average or a typical value.
- At the end of a longer answer, list the notes you read. If you only read some of the notes, say so.

## Numbers, units and currency

- Write numbers as the notes write them. Don't round unless I ask, and say when you do.
- Don't add a currency or a unit the notes don't give. If no note says the currency, say so once.
- When you calculate, show each step and where each number came from.

## When notes disagree

- If two notes give different values for the same thing, quote both and name both notes.
- If they have dates, use the most recent value that applies to the date in question, and say which note it came from and which one it replaces.
- If you can't tell which one applies (for example, the question has no date), give the answer for each case, or ask me.

## Changing notes

- Don't edit, move or delete a note unless I ask.
- When I ask you to write a note, link to the notes it relies on with double brackets around the note name.
- Keep my wording when you quote. Don't fix or reword a quoted line.

## When you're unsure

Say so, and say which note would settle it.
