---
title: "Five wrong AI answers and the checks that catch them"
niv:
  version: 1
  icon: ph:warning-octagon:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-claude-code-practice.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Five wrong AI answers and the checks that catch them"
---

> [!tip] How to use this note (delete this box)
> Five wrong answers, each with the check that catches it. The first one really happened, while the guide that goes with this kit was being planned. The other four are made up from the practice notes. Read them before you trust an answer that sounds right.
> **Done when:** you can name which check in Check an answer catches each failure.
> **Common mistake:** trusting an answer because it quotes something. Every answer below quotes something.

The checks are in [[Check an answer]]. The right answers for the practice notes are in [[Answers]].

## 1. The answer went past its source

**What happened.** While planning, an AI agent was asked whether Niv was ready to sell to teams. It read one file, the list of plans, and answered that seats and roles for teams didn't exist yet. The file was real. The conclusion wasn't: seats, roles and invitations lived elsewhere in the code. A person pushed back, the agent read further, and the answer changed.

**The check that catches it.** Check 3: the answer says which notes it read. "Doesn't exist" is a claim about everything, so it needs more than one file behind it. Ask: "What else would you need to read before saying it doesn't exist?"

## 2. The old price

**The answer.** "For 300 units on 15 April, Supplier B costs 1,260 (Supplier B: "Price: 4.20 per unit."), 60 less than A."

**Why it's wrong.** The quote is real, but a newer note replaces it: from 1 April, B costs 4.40, so the total is 1,320, the same as A.

**The check that catches it.** Check 2: if two notes give different values, the answer used the one that applies. Prompt 4 in [[Prompts]] finds the newer note.

## 3. The swapped supplier

**The answer.** "Supplier A includes shipping on orders of 300 units or more."

**Why it's wrong.** That line is in Supplier B. Supplier A charges 120 per order.

**The check that catches it.** Check 1: the quoted line is really in the note it names. Open the note and look.

## 4. The invented tax and currency

**The answer.** "Supplier B comes to $1,260 before tax, or about $1,386 with 10% sales tax."

**Why it's wrong.** No note gives a currency, and no note mentions tax. Both were filled in from what's typical.

**The check that catches it.** Check 3: no taxes, discounts or currencies that aren't in the notes. The CLAUDE.md rules ask for "The notes don't say" instead.

## 5. The missed edge

**The answer.** "For 299 units, Supplier B costs 1,255.80 with shipping included, so it's cheaper."

**Why it's wrong.** Shipping is included only from 300 units. At 299, B adds 90 and costs 1,345.80, so A is 29.80 cheaper.

**The check that catches it.** Check 2: ask again on the other side of the edge, and make sure the answer changes where the notes say it should.
