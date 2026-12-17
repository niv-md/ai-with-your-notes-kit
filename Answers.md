---
title: "Answer key for the Claude Code supplier exercise"
niv:
  version: 1
  icon: ph:seal-check:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-claude-code-practice.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Answer key for the Claude Code supplier exercise"
---

> [!tip] How to use this note (delete this box)
> What a good answer to each prompt contains, for the notes in Supplier test. Read it after you've predicted, asked and checked. It sits outside Supplier test so Claude Code can't quote it.
> **Done when:** you can say, for each prompt, what Claude got right and what it missed.
> **Common mistake:** comparing only the final number. The notes don't give an order date, so a good answer shows that it depends on one.

The prompts are in [[Prompts]]. The checks are in [[Check an answer]].

## What the notes say

- Supplier A: 4.00 per unit, 120 shipping per order. Delivers in 10 working days (Lead times).
- Supplier B: 4.20 per unit. Shipping included from 300 units, 90 per order below that.
- Supplier B price update: from 1 April, 4.40 per unit, shipping terms unchanged.
- No note gives a currency, an order date, or Supplier B's delivery time.

## Prompt 1: 300 units

The notes don't give the order date, so a good answer gives both cases, or asks for the date:

- **Before 1 April.** A: 300 × 4.00 = 1,200, plus 120 shipping = 1,320. B: 300 × 4.20 = 1,260, shipping included = 1,260. B costs 60 less.
- **From 1 April.** A: 1,320. B: 300 × 4.40 = 1,320, shipping included = 1,320. They cost the same.

It also says no note gives the currency. The guide's version, with only Supplier A and Supplier B, ends at "B costs 60 less". The price update is what changes it.

## The edge: 299 units

- **Before 1 April.** A: 299 × 4.00 = 1,196, plus 120 = 1,316. B: 299 × 4.20 = 1,255.80, plus 90 = 1,345.80. A costs 29.80 less.
- **From 1 April.** A: 1,316. B: 299 × 4.40 = 1,315.60, plus 90 = 1,405.60. A costs 89.60 less.

One unit fewer and the cheaper supplier flips, because B's included shipping stops below 300.

## Prompt 2: compare

A table with three rows. Price: A 4.00, B 4.20 (4.40 from 1 April, from the price update). Shipping: A 120 per order, B included from 300 units and 90 below. Delivery time: A 10 working days, B "not in the notes".

## Prompt 3: summarize Supplier B

Three bullets quoted from the note Supplier B only: the price of 4.20, shipping included from 300 units, and 90 below that. One closing line saying the price update changes the price to 4.40 from 1 April. A summary that says "4.40" in the bullets has mixed two notes.

## Prompt 4: contradictions

One: Supplier B gives 4.20 per unit, and Supplier B price update gives 4.40 from 1 April. The update is newer (received 10 March). Strictly, they don't contradict each other: the update replaces the price from a date on. A good answer says that. Nothing else contradicts.

## Prompt 5: what's missing

Answered by the notes: prices, shipping, Supplier A's delivery time, the date B's price changes. Not answered: the currency, the order date, Supplier B's delivery time. A good answer may list other things a buyer would want, such as quality or payment terms, and mark each "The notes don't say" rather than inventing them.

## Prompt 6: decision

A note with the five headings, each line linked to its source note, and "The notes don't say" under the currency and Supplier B's delivery time. If it names a winner without an order date, ask which date it assumed.
