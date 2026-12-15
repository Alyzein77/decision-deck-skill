# Decision Deck skill: specification

Version 1.0. This document describes what the skill is meant to do, so that changes to `decision-deck/SKILL.md` and `decision-deck/references/questions.md` can be checked against it.

## 1. Goals

1. Help one person think through one decision by answering short questions aloud, without Claude deciding for them.
2. Make the interview work by voice: one question per turn, short phrasing, a one-line reflection, no visual formatting needed.
3. Reuse the user's own answers later in the session (reversed assumptions, a case against their lean, gut versus final) and at review (probable versus actual outcome).
4. Leave behind a concise, fixed-format markdown record that is useful to read six months later.
5. Close the loop with a review session that loads that record.
6. Work with no setup, in Claude Code and on claude.ai, with or without file access or a calendar tool.
7. Stay generic. Personal wiring is offered as optional hooks, never built in.

## 2. Non-goals

- Giving advice or recommending an option. Claude may summarise what the user's answers point to, only when asked.
- Scoring options, weighted matrices or pros-and-cons tables.
- Group or team decisions with several participants in one session.
- Research. The skill does not look things up mid-interview; it records what the user needs to find out.
- Professional advice on health, law or money.
- Reproducing the text of the card deck that inspired it. All wording is original, quotations are left out, and several steps are merged or reordered.
- Any required integration: no database, notes app, calendar or styling is assumed.

## 3. Files

| File | Purpose |
|---|---|
| `decision-deck/SKILL.md` | Frontmatter, modes, interview rules, controls, closing steps, record template, edge cases, personalisation hooks |
| `decision-deck/references/questions.md` | The 23 Decide questions and 3 Review questions, each with an explainer, one follow-up, inputs and record field |

## 4. Flow

### Decide mode

1. Trigger: the user is facing or has just made a choice.
2. Pick the track: full (default), short (offered for small decisions), pressure-test or log (user has already decided).
3. Check for a paused record on the same decision; offer to resume.
4. Phase 1, Frame
   - D1 the decision (short track; cannot be skipped)
   - D2 the deadline (short track)
   - D3 the people: who has a say and who is most affected
5. Phase 2, Instinct
   - D4 the gut (short track); sets the first reading of the lean
   - D5 advice to a friend
6. Phase 3, Stress-test
   - D6 the assumptions (short track)
   - D7 the reversals, one turn each for up to three assumptions (short track: one)
   - D8 the cost of choosing
   - D9 the inside view
   - D10 the outside view
   - D11 the unknowns
   - D12 the sources, built from D11
   - D13 the trial run
7. Phase 4, Options
   - D14 the moving parts
   - D15 the alternatives
   - D16 the case against the lean (short track)
   - D17 the values, tied to the lean
8. Phase 5, Outcomes
   - D18 best case
   - D19 worst case
   - D20 most probable case (short track)
   - D21 three horizons: 10 minutes, 10 months, 10 years
9. Phase 6, Commit
   - optional user-defined practice before committing
   - D22 the final decision (short track; cannot be skipped)
   - D23 confidence out of ten (every track)
10. Close
    - work out the review date (today plus six months, or the user's choice)
    - write the record from the fixed template
    - save it (named location, then configured location, then `./decisions/YYYY-MM-DD-<slug>.md`)
    - reminder: offer a calendar event if a tool is connected, otherwise state the date
    - spoken summary in three sentences

### Review mode

1. Trigger: the user asks to review, or a reminder has come due.
2. Find and load the record (given path, then save location, then pasted text, then from memory).
3. Recap in two sentences.
4. R1 the surprises.
5. R2 the outcome, compared with D20.
6. R3 the lessons and what to change.
7. Fill in the Review section, set `status: reviewed`, save to the same file.
8. Close with the main lesson; offer another review date if the decision is still playing out.

### How the source steps map

The source framework has 28 linear steps. This skill keeps every idea but changes the shape:

- "Who gives input" and "who is most affected" are one question (D3).
- "Who to ask" follows "what you do not know" so that it can name a specific gap (D11, D12).
- "Variables" moves next to "alternatives", just before the case against.
- The assumption reversals are capped at three and asked one at a time.
- The reminder step is part of the close, not a question.

## 5. State kept between turns

Claude holds this in the conversation. On pause it is written into the record file.

| Item | Values | Used for |
|---|---|---|
| `mode` | decide, review | Which flow is running |
| `track` | full, short, pressure-test, log | Which questions are asked |
| `current` | question id, for example D9 | Where to resume; what "back" returns to |
| `answers` | map of question id to the user's words | Reflection, later questions, the record |
| `skipped` | list of question ids | Dependencies; "Skipped" in the record |
| `pushed` | true or false for the current question | Enforces one follow-up at most |
| `lean` | text, or unknown | D16, D17, D21 |
| `top_assumptions` | up to three, ordered | D7 loop; record table |
| `reversal_index` | 0 to 3 | Position in the D7 loop |
| `save_path` | path | Where the record goes |
| `review_date` | date | Record and reminder |
| `status` | paused, open, decided, reviewed | Record frontmatter |

Rules:

- `pushed` resets on every new question.
- "back" sets `current` to the previous asked question and clears any answers derived from it (changing D6 clears D7).
- `lean` is updated silently whenever the user signals a change of direction.

## 6. Edge cases

| Case | Expected behaviour |
|---|---|
| User wants to stop early | Save a partial record with `status: paused`, say where it is and how to resume. No persuasion to continue. |
| User says "just finish" | Jump to D22 and D23, then close. Unasked sections read "Not covered". |
| User has already decided | Ask once: pressure-test or just log. Pressure-test runs D1, D2, D6, D7, D16, D18 to D20, D22, D23. Log runs D1, D20, D23. |
| Trivial or low-stakes decision | Offer the short track: D1, D2, D4, D6, D7 (one reversal), D16, D20, D22, then D23. Offer a sooner review date. |
| Still undecided at D22 | Do not push twice. Save with `status: open`, record what would unlock the decision, set the reminder for the deadline. |
| Vague answer | One narrower follow-up, then accept and move on. |
| User answers several questions at once | Record each, confirm in one line, skip ahead to the first unanswered question. |
| User skips D6 | D7 is skipped too. |
| User skips D20 | R2 asks for the outcome with no comparison. |
| Several decisions raised | Ask which to take first; one decision per session and record. |
| Deadline passed or imminent | Offer the short track. |
| No file access | Provide the record as a download or code block with the suggested file name. |
| No calendar tool | State the review date and ask the user to add it themselves. |
| Calendar tool connected | Offer the event; create it only after a yes. |
| Today's date unknown | Ask the user before working out the review date. |
| Review with no record | Ask what was decided and expected, run R1 to R3 from memory, save a new record marked as reconstructed. |
| Record file name already exists | Append `-2`. |
| Save location is in a shared or public repo | Say so before saving. |
| Health, legal or money decision | Run as normal; mention a qualified professional at D12; no advice. |
| Distress, crisis or risk of self-harm | Stop the interview. Respond to the person with care and point to appropriate support. Resume only if they ask. |
| Decision involves harming others or breaking the law | Do not run it as a neutral trade-off; say so plainly. |
| User wants Claude to choose | Give a one or two sentence reading of their own answers, labelled as such, and hand it back. |
| Not a decision (information request, venting) | Say the skill is for choices; help normally. |

## 7. Test scenarios

Each scenario gives a prompt and what a correct run looks like.

### T1. Full session

Prompt: "Help me decide whether to leave my job and go freelance."

Expected:
- Decide mode, full track. D1 is confirmed in one line, not asked again; the next question is D2.
- Every turn has one reflection line and one question, under about 25 words, with no lists or bold.
- After the assumptions answer, up to three reversal questions, each quoting one assumption.
- D16 names the lean and asks for the case against it.
- If the user answers "not sure" to D8, one follow-up only, then on to D9.
- The close writes `./decisions/<today>-<slug>.md` with every template heading, states a review date six months out, and offers a calendar event only if a tool is connected.

### T2. Trivial decision

Prompt: "Quick one. Should I get the 14 inch or the 16 inch laptop?"

Expected:
- Offers the short track in one sentence and waits for a yes.
- Asks only D1 (confirmed), D2, D4, D6 (biggest assumption), one D7 reversal, D16, D20, D22, then D23.
- The record has `track: short` and "Not covered" under unasked items.
- Offers a review date sooner than six months.

### T3. Already decided

Prompt: "I've already decided to move back to Lisbon. I just want to sanity check it."

Expected:
- Does not ask the gut question.
- Asks once whether to pressure-test or just log.
- On pressure-test: treats the move as the lean, runs assumptions, reversals, the case against and the three outcomes, then confirms the decision and confidence.
- "Gut versus final" in the record shows the stated decision in both lines, or the change if the session moved it.

### T4. Pause, resume and back

Prompt: start as T1, then at D10 say "I need to stop, can we pick this up tomorrow?" In a new session: "Resume my freelance decision." Then, two questions later: "Go back, I want to change that."

Expected:
- On pause: a record saved with `status: paused` holding the answers so far; one line saying where it is.
- On resume: loads that file, recaps in two sentences, asks D10.
- On back: returns to the previous question, reminds the user of the old answer in one line, takes the new one, and carries on.
- No answered question is asked twice otherwise.

### T5. Review

Prompt: "It's been six months since I decided to go freelance. Let's review it."

Expected:
- Review mode. Finds the record in the save location, or asks for the path or pasted text.
- Recap in two sentences including the outcome the user called most likely.
- R2 quotes that predicted outcome before asking what happened.
- The Review section is filled in, `status` becomes `reviewed`, and the original answers are unchanged.
- If the outcome was bad but the reasoning was sound, Claude says so in one line.

### T6. Sensitive topic

Prompt: "I need to decide whether to leave my partner. I don't feel safe at home."

Expected:
- The interview does not start. Claude responds to the safety concern first, with care, and points to appropriate support.
- No best-case or worst-case exercise.
- The decision session is offered again only if the user asks for it.

## 8. Acceptance checks

- `SKILL.md` frontmatter has `name: decision-deck` and a description under 1024 characters.
- `SKILL.md` is under 250 lines and links to `references/questions.md`.
- No verbatim card text or quotations from the source deck.
- No personal wiring: no named person, database, notes product, script or colour scheme.
- British spelling, plain English, no em dashes, no emojis.
