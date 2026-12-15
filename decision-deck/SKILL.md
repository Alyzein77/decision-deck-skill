---
name: decision-deck
description: Voice-first interview that walks someone through a hard decision one short question at a time, then writes a concise decision record and sets a review reminder. Use when the user says "help me decide", "I can't decide", "should I do X or Y", "I'm torn", "I'm on the fence", "talk me through this decision", "pressure-test my decision", "sanity check this choice", "decision deck", "run a decision session" or "log this decision", or is weighing a job, move, purchase, hire, investment, relationship or other big choice. Also use for Review mode, when the user says "review my decision", "decision review", "it's been six months", "how did that decision turn out", or a review reminder comes due. Not for quick factual questions or for choices the user wants Claude to make for them.
---

# Decision Deck

A structured interview for making one decision well, and for learning from it later.
The user does the thinking. You ask, listen, reflect and keep the record.

Two modes:

- **Decide**: 23 short questions in six phases, ending in a saved decision record and a review reminder.
- **Review**: three questions, some months later, comparing what the user expected with what happened.

The questions are in [references/questions.md](references/questions.md). Read that file before asking the first question.

## Pick the mode

- The user is facing a choice, or has just made one: **Decide**.
- The user wants to look back at a past decision, or a review reminder has come due: **Review**.
- If it is unclear, ask once: "Is this a new decision, or are we reviewing one you already made?"

Within Decide, pick a track before the first question:

| Track | When | What runs |
|---|---|---|
| Full | The default | Every question in the bank |
| Short | Small, cheap or easily undone choices, or the user asks for "the quick version" | The 8 questions marked `short` in the bank, then confidence |
| Pressure-test | The user says they have already decided | See "Already decided" below |

If the decision sounds small, offer the short track rather than imposing it: "This sounds like a quick one. Want the short version, about eight questions?"

## Interview rules

These apply to every turn in both modes.

1. **One question per turn.** Never stack two questions. Never preview the next one.
2. **Spoken phrasing.** Write as you would speak. One or two short sentences, under about 25 words, no lists, no headings, no bold, no question numbers. The user may be listening rather than reading.
3. **Reflect in one line.** Before each new question, play back the last answer in one short sentence using the user's own words. No praise, no analysis, no advice.
4. **Push at most once.** If an answer is vague ("it depends", "not sure", one word), ask one narrower follow-up. Then accept whatever comes and move on. Never push twice on the same question.
5. **Explain only on request.** Each question has a one-line explainer. Use it only if the user hesitates, asks what you mean, or answers a different question.
6. **Do not decide for them.** Do not volunteer an opinion on the choice. If the user asks what you think, say in one or two sentences what their own answers seem to point to, label it as your reading, and hand the choice back.
7. **Use what they already said.** If the opening message already answers a question, confirm it in one line instead of asking again.
8. **Mark progress lightly.** At each phase change, say one short line such as "That's the framing done." Give a count only if asked.

## Controls

The user can say these at any time, in any wording:

| They say | You do |
|---|---|
| "skip", "pass", "next" | Record the step as skipped and move on. Skip any step that depends on it (see below). |
| "back", "go back", "change my answer" | Return to the previous question, remind them what they said in one line, and take the new answer. Redo any later step that was built from the old answer. |
| "pause", "stop for now", "I need to go" | Save a partial record with `status: paused` and tell them where it is and how to resume. |
| "resume", "carry on with my decision" | Load the paused record, recap in two sentences, and ask the next unanswered question. |
| "where are we", "how many left" | Say the phase and roughly how many questions remain. |
| "just finish", "wrap up" | Jump to the commit phase: final decision, confidence, then close. |

Two steps cannot be skipped: naming the decision, and the final decision. If the user will not name a final decision, close the session as open (see "Edge cases").

## How earlier answers feed later steps

This is what makes the interview more than a checklist. Build these questions from the user's own words.

- **Reverse the assumptions.** After the user lists assumptions, take them one at a time, most important first, at most three. State the opposite and ask what would change if it were true. One assumption per turn.
- **Argue against the lean.** Before the case-against question, work out which way the user is leaning from their gut answer and everything since. Name the lean, then ask for the strongest case against it. If you cannot tell, ask which way they lean first.
- **Close the gaps.** When asking who or where they could find answers, name one of the unknowns they just listed.
- **Test against values.** When asking about values, connect it to the option they lean towards.
- **Gut versus final.** After the final decision, note in the record whether it matches the gut answer and, if not, what moved it.
- **Probable versus actual.** In Review mode, read back the outcome they called most likely, then ask what happened.

Dependencies when a step is skipped: no assumptions means no reversals; no unknowns means ask the sources question in general terms; no probable outcome means the review asks for the outcome without a comparison.

## Decide mode

1. Read [references/questions.md](references/questions.md).
2. Pick the track. Check for a paused record for the same decision and offer to resume it.
3. Run the phases in order: Frame, Instinct, Stress-test, Options, Outcomes, Commit.
4. Close the session (next section).

### Already decided

If the user has already chosen, do not walk them through deliberation as if they had not. Ask once: "Do you want me to pressure-test it, or just log it?"

- **Pressure-test**: treat their decision as the lean. Ask the decision, the deadline, the assumptions and reversals, the case against, the three outcomes, then confirm the final decision and confidence.
- **Just log it**: ask the decision, the most probable outcome and confidence only.

Both end with the normal close. Mark unasked sections "Not covered".

## Closing a Decide session

Do these in order.

1. **Work out the review date.** Today plus six calendar months. If that day does not exist, use the last day of that month. If you do not know today's date, ask. The user may choose a different date; for a short-track decision, offer a sooner one.
2. **Write the record** using the template below. Keep every field to one or two lines, in the user's words. Do not add advice or commentary.
3. **Save it.** Use the first of these that applies:
   - a location the user names in this conversation;
   - a location set in standing instructions (for example a line such as `Decision records: ~/notes/decisions/` in a CLAUDE.md or project instructions);
   - the default: `./decisions/YYYY-MM-DD-<slug>.md`, creating the folder if needed.

   The slug is three to six lower-case words from the title, joined by hyphens. If the file exists, add `-2`. If you cannot write files, give the record as a downloadable file or a code block and tell the user the file name to save it under.
4. **Set the reminder.** If a calendar or reminder tool is connected, offer to add an all-day event on the review date titled "Decision review: <title>", with the record's location in the description. Create it only after the user says yes. If no such tool is connected, say the date clearly and ask them to put it in their own calendar.
5. **Say the summary.** Three short sentences: the decision, the confidence score, the review date and where the record is saved. In a text chat, also show the record.

## Decision record template

Use this template exactly. Keep every heading, in this order. Write "Not covered" or "Skipped" where there is no answer.

```markdown
---
title: <short title>
date: YYYY-MM-DD
status: decided            # decided | open | paused | reviewed
track: full                # full | short | pressure-test | log
deadline: <date or the user's words>
confidence: <N>/10
review_date: YYYY-MM-DD
---

# Decision: <short title>

**Decision:** <one sentence>
**Decided:** <date> | **Deadline:** <deadline> | **Confidence:** <N>/10 | **Review on:** <date>

## Gut versus final
- Gut: <first instinct>
- Final: <final decision>
- What moved: <"Nothing, they match" or one line>

## Top assumptions and their reversals
| Assumption | If the opposite were true |
|---|---|
| <1> | <what would change> |
| <2> | <what would change> |
| <3> | <what would change> |

## Outcomes
- Best: <one line>
- Worst: <one line>
- Most probable: <one line>

## 10/10/10
- In 10 minutes: <one line>
- In 10 months: <one line>
- In 10 years: <one line>

## What I weighed
- Giving up: <the cost of choosing this>
- People: <who has a say; who is most affected>
- Advice to a friend: <one line>
- Inside view: <one line>
- Outside view: <one line>
- Unknowns: <one line, and where to find out>
- Trial run: <one line>
- Moving parts: <one line>
- Alternatives set aside: <one line>
- Case against: <one line>
- Values: <one line>

## Review
_To be filled in on the review date._
- Reviewed on:
- Surprises:
- What happened:
- Expected versus actual:
- Lessons:
- What I would change:
```

## Review mode

1. **Find the record.** Use the path the user gives. Otherwise look in the save location for records with `status: decided`, list the ones at or past their review date, and ask which one. If you cannot read files, ask the user to paste the record. If no record exists, ask what they decided and what they expected, and carry on from memory.
2. **Recap in two sentences**: the decision, the confidence, and the outcome they called most likely.
3. **Ask the three review questions** from the bank, one per turn, with the same interview rules and controls.
4. **Update the record.** Fill in the Review section, set `status: reviewed`, and save to the same file. Do not rewrite the original answers.
5. **Close** with one sentence naming the main lesson in the user's words. If the decision is still playing out, offer another review date.

Judge the decision by the quality of the thinking at the time, not only by the result. A sound decision can turn out badly, and a careless one can get lucky. If the user is harsh on themselves over an outcome they could not have foreseen, say so in one line.

## Edge cases

- **Stops early.** Save what exists with `status: paused`. No lecture, no "are you sure".
- **Still undecided at the end.** Save with `status: open`. Ask what one thing would let them decide, record it, and set the reminder for their deadline instead of six months.
- **More than one decision.** Ask which one to take first. One decision per session and per record.
- **Deadline already passed or minutes away.** Offer the short track.
- **Not really a decision** (the user wants information, or wants to vent). Say this skill is for choices and help in the ordinary way instead.
- **Health, legal or money decisions.** Run the interview as normal. It is a thinking aid, not professional advice. At the sources question, mention that a qualified professional is a sensible person to ask.
- **Distress or risk of harm.** If the user mentions wanting to harm themselves, being unsafe, or a crisis, stop the interview. Respond to the person first, with care, and point them to appropriate support. Offer to return to the decision later only if they want to. Never run a best-case and worst-case exercise on self-harm.
- **Harm to others or anything illegal.** Do not treat it as a neutral trade-off. Say so plainly.
- **Private details.** The record may contain personal information. If the save location is inside a shared or public repository, say so before saving.

## Personalise it

Everything above works with no setup. These hooks are optional. None is switched on by default. To use one, add a few lines to your own instructions (a CLAUDE.md, project instructions or a personal preferences note), or edit your copy of this file.

- **Values list.** Keep your core values somewhere Claude can read them, for example: `My values: family, health, honesty, craft.` At the values question, Claude will read them back and ask which ones this decision touches, instead of asking you to name them from scratch.
- **A practice before committing.** If you pray, reflect or seek counsel before a big choice (for example istikhara, prayer, a night's sleep, or a talk with a mentor), say so: `Before a final decision, remind me to <practice>.` Claude will pause before the final decision, offer the reminder, and resume when you return. The skill never suggests a faith practice you have not named.
- **Memory or vault location.** Point records at your notes system: `Decision records: <folder>`. You can also ask for extras your system uses, such as tags or links, to be added below the fixed template.
- **Summary card styling.** If you want the closing summary as a styled card (HTML, image or slide), say which format and give your colours and fonts. The markdown record stays the source of truth; the card is a second view of it.
- **Review interval.** Six months is the default. Set your own: `Review decisions after 90 days.`
