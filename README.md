# Decision Deck

A Claude Agent Skill that interviews you through a hard decision, one short question at a time, then writes a decision record and reminds you to review it six months later.

It is built for voice. You can talk it through on a walk. Claude asks, you answer, and it plays your answer back in a line before moving on. It does not make the decision for you.

## What it does

- **Decide mode.** 23 questions in six phases: frame the choice, capture your gut instinct, stress-test your thinking, look at the options, picture the outcomes, commit.
- **Your own answers come back at you.** It reverses the assumptions you listed, asks you to argue against the option you lean towards, and compares your gut with your final call.
- **A short track** of eight key questions for small decisions, and a pressure-test track if you have already decided.
- **A decision record.** A concise markdown file with a fixed layout, saved to `./decisions/YYYY-MM-DD-<slug>.md` unless you choose somewhere else.
- **A review reminder.** If you have a calendar tool connected, it offers to add the event. If not, it tells you the date.
- **Review mode.** Six months on, it loads the record, asks what surprised you, compares what you expected with what happened, and records the lessons.
- **Controls.** Say "skip", "back", "pause" or "resume" at any point.

## Install

### Claude Code

Copy the `decision-deck` folder into your skills directory.

For all your projects:

```bash
git clone https://github.com/Alyzein77/decision-deck-skill decision-deck-skill
mkdir -p ~/.claude/skills
cp -r decision-deck-skill/decision-deck ~/.claude/skills/
```

For one project only, copy it to that project's `.claude/skills/` instead:

```bash
mkdir -p .claude/skills
cp -r decision-deck-skill/decision-deck .claude/skills/
```

Start a new session and say "help me decide".

### claude.ai

Quickest: download [decision-deck.zip](https://github.com/Alyzein77/decision-deck-skill/raw/main/decision-deck.zip), then in claude.ai open Settings, find the Skills section and upload it. Start a new chat and say "help me decide".

Or build the zip yourself:

1. Zip the `decision-deck` folder, so that the zip contains the folder itself with `SKILL.md` inside it:

   ```bash
   cd decision-deck-skill
   zip -r decision-deck.zip decision-deck
   ```

2. In claude.ai, open Settings, find the Skills section, and upload `decision-deck.zip`.
3. Start a new chat and say "help me decide".

Skills on claude.ai need code execution to be switched on. The menu names can change, so check Anthropic's help pages if you cannot find the upload button.

## Use it

| Say | What happens |
|---|---|
| "Help me decide whether to ..." | A full Decide session |
| "Quick decision: ..." | The short track, about eight questions |
| "I've decided to ..., pressure-test it" | Skips the deliberation and tests the choice |
| "Review my decision about ..." | Review mode |
| "skip", "back", "pause", "resume" | Works at any point |

## Example session

A shortened Decide session. The real one has more questions.

> **You:** Help me decide whether to take the job in Leeds.
>
> **Claude:** So the choice is: take the Leeds job, or stay where you are. When does this need to be settled by?
>
> **You:** They want an answer by Friday week.
>
> **Claude:** Friday week, then. Before we pick it apart: if you had to choose this minute, which way would you go?
>
> **You:** I'd take it. I think.
>
> **Claude:** Your first pull is to take it. What are you taking for granted here? Tell me the things you're treating as true.
>
> **You:** That the team is as good as it seemed. That my partner will find work there. And that I can come back if it fails.
>
> **Claude:** Three things: a good team, work for your partner, and a way back. Take the second one. Suppose your partner can't find work there for a year. What changes?
>
> **You:** Then it's a no, honestly. We can't do a year on one salary.
>
> **Claude:** So the whole move rests on that. It sounds like you're leaning towards taking it. Argue the other side for me. What's the strongest case against?
>
> **You:** That I'm running from a dull job rather than towards a good one.
>
> **Claude:** Running from, not towards. Setting hope and fear aside, what do you honestly think is most likely to happen?
>
> **You:** We move, it's hard for six months, then it settles.
>
> **Claude:** A hard six months, then settled. You've looked at it from every side. What's your decision?
>
> **You:** I'll take it, on the condition that my partner has at least two interviews lined up first.
>
> **Claude:** Take it, once two interviews are lined up. Out of ten, how sure are you?
>
> **You:** Seven.
>
> **Claude:** Seven out of ten. I've saved the record to decisions/2026-03-02-take-the-leeds-job.md. Your review date is 2 September 2026. Put it in your calendar and we'll see how it turned out.

## Personalise it

The skill works with no setup. `SKILL.md` has a "Personalise it" section describing optional hooks you can add in your own instructions: a values list, a practice before committing (for example istikhara, prayer or sleeping on it), a notes or vault location for the records, styling for the summary card, and a different review interval. None is switched on by default.

## A note on privacy

Decision records can hold personal details. If you keep them inside a git repository, add `decisions/` to your `.gitignore` unless you mean to share them.

## What is in this repo

```
decision-deck/
  SKILL.md                  the skill
  references/questions.md   the question bank
SPEC.md                     design spec and test scenarios
README.md
LICENSE
```

## Credits

Inspired by the BestSelf Decision Deck. This project is not affiliated with or endorsed by BestSelf. All questions and prompts here are written in original wording and the flow has been reorganised for a spoken interview. If you like the method, buy the deck at [bestself.co](https://bestself.co).

## Licence

MIT. Copyright 2026 Aly Zeineldin. See [LICENSE](LICENSE).
