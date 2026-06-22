---
name: self-checking-loop
description: Run any task as a self-checking iterative loop — define strict success criteria, then plan → do → verify → iterate until the work clears the bar or hits a hard attempt cap. Use whenever the user wants Claude to "iterate until it's good", "loop on this", "keep refining until", "don't stop until it meets the bar", "self-check and improve", "be your own harshest critic", or asks for repeated self-critique and revision on a draft, piece of writing, design, plan, copy, or any output where quality should be pushed up before it's returned. Trigger even if the user never says the word "loop" but clearly wants Claude to keep improving something to a standard rather than handing back a first attempt.
---

# Self-Checking Loop

A way to work toward a goal instead of producing a single attempt. The default behavior of answering once and stopping is fine for most things, but some work benefits from being pushed: a draft that should be tight, a plan that shouldn't have holes, copy that has to land. This skill makes that push explicit and repeatable — you draft, grade your own work against criteria you committed to up front, fix the weakest part, and repeat until it actually clears the bar.

The whole reason this works is the gap between "looks done" and "is done." A first pass almost always *looks* fine. Forcing an honest scoring step against fixed criteria surfaces the difference, and acting on the weakest score each pass is what turns repetition into real improvement instead of busywork.

## When this applies

Use it when the user wants quality pushed up before returning: "iterate until this is strong," "keep refining," "don't hand it back until it's good," or any open-ended-quality task (drafts, plans, copy, code, designs). It also applies when *you* judge that a first attempt won't clear the obvious bar and the user would rather wait for a good answer than get a quick weak one.

Don't force it onto simple, one-shot requests where a single good answer is plainly enough — looping there just burns time and tokens for no gain.

## Step 0 — Set the criteria before you start

The loop is only as good as the bar you set, so commit to it first. Establish 2–5 success criteria that are as concrete and checkable as the task allows.

- If the user gave criteria, use them. If not, infer a sensible set from the task and **state them explicitly** so the user can see and correct the bar you're working to.
- Make each criterion something you could actually fail yourself on — "every claim is supported by a cited source" beats "well-researched"; "reads in under 90 seconds, no sentence over 25 words" beats "concise."
- Prefer a real external gate when one exists. If the task can be checked by something other than your own opinion — code that runs, a test that passes, a fact that can be verified, a word count, a schema it must match — make that the criterion. Self-judgment is the weakest form of verification (you are a generous grader of your own work), so lean on objective checks wherever the task offers them.

## The loop protocol

Repeat this cycle each pass:

1. **PLAN** — state the single next step. One thing, the highest-impact one. Not a list.
2. **DO** — produce or improve the work.
3. **VERIFY** — score the current work 1–10 on each criterion. Be genuinely critical: name exactly what is weak and *why*, not just the number. If an external check exists (run the code, recount the words, re-check the fact), run it rather than estimating. This step is the heart of the loop — a soft, flattering verify makes the whole thing pointless.
4. **DECIDE** — if every criterion is at the target (8+ by default, or whatever bar was set) **and** any external checks pass, you're done: return the final work. Otherwise, go again and fix the lowest-scoring criterion first.

## Keep state across passes

Carry a short running memory between passes: what you've already tried, what failed, what's still weak. Without it you'll oscillate — fixing criterion A in a way that breaks criterion B, then swinging back next pass. A couple of lines is enough ("pass 2: tightened intro, score 9; ending still flat at 6 — fix next"). The point is that each pass should *resume* from the last, not restart from scratch.

## Stop condition

Every loop needs two exits, or it can run away:

- **Success** — all criteria meet the bar and external checks pass.
- **A hard cap** — a maximum number of passes (default 6). If you hit the cap without clearing the bar, **stop anyway** and report honestly: what's still short, the best version you have, and what you'd try next. Do not keep spinning, and do not quietly lower the bar to declare victory.

A subtle failure mode to avoid: deciding you're "done" early to escape the loop. If a criterion genuinely can't be met, say so — that's useful information, not a failure to hide.

## What to return

While iterating, it's fine to keep the per-pass scoring visible so the user can follow the reasoning. But the final message should lead with the finished work, followed by a brief note: which criteria were met, anything that fell short of the bar and why, and how many passes it took. Don't bury the deliverable under the process.

If the user said "just give me the result," skip the running commentary and show only the final work plus the short criteria summary.

## Don't loop when it won't pay off

Quietly sanity-check that looping is worth it. It pays off when the task has open-ended quality to push *and* there's some way to tell better from worse. It doesn't when "done" is pure taste with no articulable criteria, or when the task is so simple that one pass is obviously complete. In those cases, do it once, well, and say why you didn't loop. Honesty about when the loop adds nothing is part of using it well.

## Example

**User:** "Write the opening paragraph for my landing page. Loop on it until it's sharp."

**Step 0 — criteria (stated to user):**
1. Leads with the user's problem, not the product — first sentence names a real pain.
2. Names one concrete benefit, no vague adjectives ("powerful," "seamless").
3. Reads in one breath — no sentence over 20 words, whole thing under 60.
4. Ends on a reason to keep reading.

**Pass 1 — DO:** [draft]. **VERIFY:** problem-first 6 (opens with the product), concrete benefit 7, rhythm 8, hook 5. Weakest: opens with the product. **DECIDE:** iterate, fix the opening.

**Pass 2 — DO:** [rewrite opening around the pain]. **VERIFY:** problem-first 9, benefit 7, rhythm 8, hook 6. Weakest: hook. **DECIDE:** iterate, sharpen the last line.

**Pass 3 — DO:** [rework ending]. **VERIFY:** 9 / 8 / 9 / 8 — all at bar. **DECIDE:** done. Return the paragraph + one line on what changed.
