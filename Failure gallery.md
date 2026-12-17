---
title: "Five wrong AI answers and the checks that catch them"
niv:
  version: 1
  icon: ph:warning-octagon:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-ai-with-your-notes-practice.png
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

## 2. The old date

**The answer.** "The presentation is in week 10 (Brief: "Presentation: week 10."), so drafts are due in week 9."

**Why it's wrong.** The quote is real, but a newer note replaces it: the professor's email moves the presentation to week 9, so drafts are due in week 8.

**The check that catches it.** Check 2: if two notes give different values, the answer used the one that applies. Prompt 4 in [[Prompts]] finds the newer note.

## 3. The swapped owner

**The answer.** "Kai is drafting the case study."

**Why it's wrong.** Who does what gives the case study to Ben, and Kai has the slides.

**The check that catches it.** Check 1: the quoted line is really in the note it names. Open the note and look.

## 4. The invented owner and date

**The answer.** "Ben will write the conclusion after the case study, and the final report is due in week 10."

**Why it's wrong.** The conclusion has no owner in the notes, and no note gives a final report date. Both were filled in from what seemed likely.

**The check that catches it.** Check 3: no owners, dates or tasks that aren't in the notes. The agent rules ask for "The notes don't say" instead.

## 5. The missed rule

**The answer.** "Drafts are due in week 9, with the presentation."

**Why it's wrong.** The Brief says drafts are due the week before the presentation. With the presentation in week 9, that's week 8.

**The check that catches it.** Check 2: rules like "the week before" were applied. Ask the agent to show the step from the presentation date to the drafts date.
