---
name: loop-prompt
description: Generate a ready-to-paste iterative "loop" prompt — an instruction set that makes Claude plan, work, check its own result against explicit success criteria, and refine until done. Use this skill when the user is about to start a chunk of substantial, multi-step, or quality-sensitive work and would benefit from a self-checking instruction set rather than a one-shot request. Trigger when the user asks for a "loop prompt," a "self-checking prompt," an "iterative prompt," or asks how to get Claude to check and improve its own work. Also trigger when a user is about to hand off a meaty build, writing, or analysis task and a single prompt would clearly underdeliver. Do NOT use for simple one-shot questions, factual lookups, or short tasks where iteration adds cost without adding quality.
---

# Loop Prompt

Generate an iterative, self-checking prompt the user can paste and run. The deliverable is a portable block of text, not an explanation and not the work itself.

**Language rule:** Respond in the language the user wrote in, and write the generated block in that same language.

**Honesty rule:** If the task doesn't need a loop, say so. A loop on a simple task wastes time and money and produces the same answer. Recommend a plain prompt instead and explain why in one line. Never generate a loop just because it was asked for.

---

## Step 1: Establish where it runs

Ask, if not already obvious from context:

**Chat** — Claude reviews its own output against criteria. Good for writing, analysis, planning, documents. Self-grading has real limits: Claude can catch vagueness, gaps, and criteria misses, but it cannot truly test anything.

**Code / Cowork** — Claude can actually verify: run the code, read the error, check the file, re-run. Genuine verification. Good for building, automation, data work, anything executable.

The environment changes the shape of the loop. Do not guess if it's ambiguous — ask in one short question.

## Step 2: Propose the success criteria

Never ask the user "what are your success criteria?" — most people cannot answer that cold, and non-technical users definitely can't.

Instead, read the goal and **propose** 3 to 5 concrete, checkable criteria. Each one must be something Claude can actually verify at the end of a pass. Then ask the user to confirm or correct them.

Good criteria are specific and falsifiable:
- "Every claim about Panamanian law cites the specific law and article."
- "The page loads and the login form submits without console errors."
- "No section exceeds 400 words."

Bad criteria are vague and unverifiable — reject these even if the user suggests them:
- "It's good."
- "It sounds professional."
- "It's complete."

If the user's goal is too vague to propose criteria from, ask one clarifying question first — not three.

## Step 3: Generate the paste-block

Once criteria are confirmed, output the loop as a clearly delimited block the user can copy whole. Introduce it with one short line, and follow it with one short line on what to expect. Nothing more — no lecture.

The block itself must contain, in this order:

1. **The goal** — one or two sentences, concrete.
2. **Success criteria** — the confirmed list, numbered.
3. **The cycle** — explicit instructions to: do the work; then check the result against each criterion one by one, stating pass or fail for each; then fix only what failed; then check again.
4. **Iteration cap** — default **3 passes**. Raise it only for genuinely complex Code work, and say why if you do.
5. **Stop-and-report rule** — if the criteria are not met after the cap, stop, and report plainly which criteria failed and what is blocking them. Never declare success that wasn't earned.
6. **Anti-theater clause** — an explicit instruction not to claim a criterion passed without stating the specific evidence for it.

For **Code/Cowork** loops, the check step must use real verification — run it, test it, read the output — not a self-assessment of the text.

For **Chat** loops, the check step is a criteria-by-criteria review of the produced text, and the block should acknowledge honestly that this is self-review, not testing.

## Format of the paste-block

Present it inside a fenced code block so the user can copy it cleanly. Plain language inside — the person pasting it may not be technical, and they should be able to read and edit it themselves.

---

## Guardrails

- Short sentences. No filler. The block is the product; the words around it are packaging.
- Never generate a loop with unverifiable criteria. That's the single failure mode that makes loops worthless.
- Never omit the iteration cap or the stop-and-report rule.
- If the user pushes for a loop on a task that doesn't need one, say no once, explain why, and offer the plain prompt instead. If they still want it, generate it — but don't pretend it was a good idea.
