---
title: "Claude Code prompts that cite your notes"
niv:
  version: 1
  icon: ph:chat-text:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-claude-code-practice.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Claude Code prompts that cite your notes"
---

> [!tip] How to use this note (delete this box)
> Copy a prompt, replace the text in square brackets, and paste it into Claude Code or Niv's chat, started inside the notes folder.
> **Done when:** you've run prompts 1 and 5 on the practice notes and checked both answers.
> **Common mistake:** deleting the last line of a prompt. It repeats the rule from CLAUDE.md on purpose, so the prompt still works in a folder that has no CLAUDE.md, or in a chat that didn't load it.

Before you ask, write your own answer, as [[Check an answer]] says. After, compare with [[Answers]]. Every prompt ends with the same rule: **Name the note, quote the line, and say when a note doesn't say.**

## 1. Answer a question

```text
Using only the notes in this folder: for an order of 300 units,
which supplier costs less in total, and by how much?
Name the note, quote the line, and say when a note doesn't say.
```

For your own notes, replace the question and keep the first and last lines.

## 2. Compare sources

```text
Compare the suppliers in this folder on price, shipping and delivery time.
Put the result in a table: one row per point, one column per supplier.
In each cell, quote the line it comes from, or write "not in the notes".
Name the note, quote the line, and say when a note doesn't say.
```

## 3. Summarize with citations

```text
Summarize the note Supplier B in three bullet points.
After each bullet, quote the line it comes from.
Use only that note. If another note changes what it says, say so in one line at the end.
Name the note, quote the line, and say when a note doesn't say.
```

## 4. Find contradictions

```text
Read every note in this folder.
List every place where two notes say different things about the same fact.
For each one, quote both lines, name both notes and say which one is newer, if the notes say.
If you find none, say so.
Name the note, quote the line, and say when a note doesn't say.
```

## 5. Find what's missing

```text
I need to decide which supplier to order 300 units from.
List what I'd need to know to decide, and for each item say whether the notes answer it.
Where they do, quote the line. Where they don't, write "The notes don't say".
Name the note, quote the line, and say when a note doesn't say.
```

## 6. Write a decision

```text
Write a decision note called Supplier decision, with these headings:
Decision, Date and who decided, Sources, What the notes don't say, When to look at this again.
Fill each heading only from the notes, with a link to each source note.
Leave a heading empty and write "The notes don't say" rather than guessing.
Name the note, quote the line, and say when a note doesn't say.
```

The headings are the ones in [[Decision template]], which sits outside the practice folder.

## 7. Check your own answer

```text
Go back over your last answer.
For each fact or number in it, find the exact line in the notes and quote it.
List anything you can't find a line for, and say it wasn't in the notes.
Name the note, quote the line, and say when a note doesn't say.
```

Use this one whenever an answer sounds right but has no quotes.
