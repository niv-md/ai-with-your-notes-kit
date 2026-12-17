---
title: "How to check an AI answer against your notes"
niv:
  version: 1
  icon: ph:check-circle:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-claude-code-practice.png
  properties:
    - id: title
      label: Title
      type: text
      value: "How to check an AI answer against your notes"
---

> [!tip] How to use this note (delete this box)
> Run this on any answer before you use it. Open each note the answer names: a check only counts if you read the line yourself.
> **Done when:** every number is traced to a line, and the edge test changes the answer where the notes say it should.
> **Common mistake:** checking only that the quotes exist. A real quote can still be the wrong note, an old price, or a condition that doesn't apply.

The prompts are in [[Prompts]]. Real wrong answers, and which check catches each, are in [[Failure gallery]].

## 0. Predict first

Before you ask, write your own answer in one line, from the notes. You'll see what Claude got wrong faster, and you'll notice when your own reading was wrong too.

## 1. Every number has a note and a line

- [ ] Each fact or number names a note.
- [ ] The quoted line is really in that note, word for word.
- [ ] Calculations show where each number came from, and the arithmetic is right.

A number with no source is a guess. Ask: "Which note and which line does this number come from?"

## 2. The edges are right

- [ ] Conditions in the notes were applied: minimums, dates, "only if", "below that".
- [ ] The answer changes on the side of the edge where the notes say it should.
- [ ] If two notes give different values, the answer used the one that applies, and said why.

Ask the same question again with a number on the other side of the edge. For the practice notes: Supplier B includes shipping from 300 units, so ask for 300 units, then for 299. Its price changes on 1 April, so ask for an order before that date, then after.

## 3. Nothing was added

- [ ] No taxes, discounts, currencies, dates or names that aren't in the notes.
- [ ] Gaps are marked "The notes don't say", not filled in.
- [ ] The answer says which notes it read. If it skipped some, ask it to read them.

If something appears that isn't in the notes, ask where it came from. Then run prompt 7 in [[Prompts]].

## When an answer passes

Write it down with its sources, using [[Decision template]].
