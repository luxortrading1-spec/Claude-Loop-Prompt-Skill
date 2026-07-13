# Loop Prompt — a Claude Skill

A skill for Claude that generates ready-to-paste **iterative prompts** — instruction sets that make Claude do the work, check its own result against explicit success criteria, fix what failed, and stop honestly when it can't.

One-shot prompts produce one shot. For substantial work, a loop produces something better.

## What it does

When you're about to hand Claude a meaty task, this skill:

1. **Asks where it will run** — Chat or Claude Code/Cowork. This matters: in Chat, Claude reviews its own text (useful, but self-grading). In Code, it can actually run the thing, read the error, and fix it. Real verification.
2. **Proposes the success criteria** — it doesn't ask you to invent them. It reads your goal and suggests 3 to 5 concrete, checkable criteria, then asks you to confirm or correct.
3. **Generates a paste-block** — a portable, copyable instruction set containing the goal, the criteria, the work-check-fix cycle, a hard iteration cap, and a stop-and-report rule.

## What makes the generated loops actually work

Most "self-improving" prompts are theater — the model declares victory against criteria it never really checked. This skill's output is built to prevent that:

- **Checkable criteria only.** "It sounds professional" is rejected. "No section exceeds 400 words" is accepted.
- **Anti-theater clause.** The loop forbids claiming a criterion passed without stating the specific evidence.
- **Hard iteration cap.** Default 3 passes. No infinite spinning.
- **Stop-and-report.** If the criteria can't be met, the loop stops and says why — instead of pretending.
- **Code loops must actually run things.** Reading your own code is not verification.

The skill will also tell you honestly when your task **doesn't need a loop** at all. Iteration on a simple question just costs more for the same answer.

Works in English and Spanish — it answers in whatever language you write in.

## How to install

1. Download `loop-prompt.skill` from this repository (or just `SKILL.md`).
2. In a Claude chat, attach the file — the file card will show a **Save skill** button.
3. Click it. The skill triggers automatically when you're setting up substantial iterative work.

## Example

> **You:** "I need to write an investor memo for my clinic — give me a loop prompt for it."
>
> **Claude:** proposes five checkable criteria (sourced figures, required sections, three concrete risks, word limits, no unsupported superlatives), confirms them with you, then hands you a copyable block with the full plan-work-check-fix cycle, a 3-pass cap, and an honest note that Chat self-review can catch gaps but cannot verify that a market figure is true.

## Companion skill

Pairs naturally with [Pre-Plan](https://github.com/luxortrading1-spec/Pre-Plan-Skill) — that one maps out the stages of a project; this one writes the working instructions for the stages that need real iteration.

## License

MIT — use it, modify it, share it.
