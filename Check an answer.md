---
title: "How to check an AI answer against your notes"
niv:
  version: 1
  icon: ph:check-circle:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-ai-with-your-notes-practice.png
  properties:
    - id: title
      label: Title
      type: text
      value: "How to check an AI answer against your notes"
---

> [!tip] How to use this note (delete this box)
> Run this on any answer before you use it. Open each note the answer names: a check only counts if you read the line yourself.
> **Done when:** every date, name and number is traced to a line, and the edge test changes the answer where the notes say it should.
> **Common mistake:** checking only that the quotes exist. A real quote can still be from the wrong note, an old date, or a rule that doesn't apply.

The prompts are in [[Prompts]]. Real wrong answers, and which check catches each, are in [[Failure gallery]].

## 0. Predict first

Before you ask, write your own answer in one line, from the notes. You'll see what the agent got wrong faster, and you'll notice when your own reading was wrong too.

## 1. Every fact has a note and a line

- [ ] Each date, name and number names a note.
- [ ] The quoted line is really in that note, word for word.
- [ ] Anything worked out, such as a deadline, shows each step and where each piece came from.

A fact with no source is a guess. Ask: "Which note and which line does this come from?"

## 2. The edges are right

- [ ] Rules in the notes were applied: "the week before", "only if", "from".
- [ ] If two notes give different values, the answer used the one that applies, and said why.
- [ ] The answer changes on the side of the edge where the notes say it should.

Ask the same question again from the other side of the edge. For the practice notes: the professor's email arrived in week 6, so ask again "as of week 5". The presentation goes back to week 10 and drafts to week 9.

## 3. Nothing was added

- [ ] No owners, dates or tasks that aren't in the notes.
- [ ] Gaps are marked "The notes don't say", not filled in.
- [ ] The answer says which notes it read. If it skipped some, ask it to read them.

If something appears that isn't in the notes, ask where it came from. Then run prompt 7 in [[Prompts]].

## When an answer passes

Write it down with its sources, using [[Decision template]].
