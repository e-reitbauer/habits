---
name: escalate
description: >
  Use when the same fix or check has failed twice, when a required step was skipped or the user had to ask for it
  again, when a task is a batch of independent items, or when the user asks about loops, graphs, workflows or
  multi-agent setups. Picks the lightest way to run the work that fits, and suggests moving up or back down a tier.
  Not for ordinary tasks that are going fine.
---

# Escalating how work runs

Start every task at tier 1. Move up because of a symptom you can point to, never because the task sounds big. Tiers can be skipped: go straight to the one that fixes the symptom.

| Tier | Move here when | How |
|---|---|---|
| 1. Single pass | default | do the work, verify once |
| 2. Loop | a command can decide "done", and the first try failed | fix, check, repeat, with a cap; `/loop` only for waiting on something external |
| 3. Enforced step | a required step was skipped, or the user corrected the same omission twice | a hook, a CI check or a script, so it no longer depends on memory |
| 4. Graph | the work splits into independent pieces, or the result needs a reviewer that didn't write it | a few subagents, or a workflow when the order and handoffs must be fixed |

## Before moving up

- Name the symptom and what the next tier changes about it. If you can't, stay.
- An unclear goal, a missing check or a wrong assumption is not fixed by more attempts or more agents. Fix that first; use the `research` skill if the approach itself is in doubt.
- If the session is forgetting things, run the `context` skill instead.

## Tier 2: loops

- Write down the check, the cap (3 attempts unless the user says otherwise) and what stays off limits before the first round.
- Each round changes something because of what the last failure showed. The same failure twice in a row means stop and rethink the cause, not try again.
- Never get to green by weakening the check: no deleted tests, loosened assertions or skipped steps.
- At the cap, stop and report what was tried, what failed and what you now suspect.

## Tier 3: enforced steps

- Use the smallest thing that enforces it: an existing CI job or project script before a new hook.
- Keep it for yes-or-no rules. Judgment calls stay in a skill or CLAUDE.md.

## Tier 4: graphs

- Draw it in a few lines first: the steps, what passes between them, where it stops, where the user approves.
- Code decides what code can decide (routing, caps, tests); agents get only the steps that need judgment.
- Use the fewest agents that work, and don't let two edit the same files at once.
- Try one item end to end before the whole batch.
- For a Claude Code workflow, load `workflow-authoring` before writing the script.

## Asking

- Tier 2 within the current task needs no permission; say in one line that you're looping, and the cap.
- Tier 3 changes the user's setup: ask first.
- Tier 4 costs usage: always ask first, with the number of agents, the rough number of rounds and the cheaper alternative. A yes covers that run, not later ones.
- Suggest a move once per task, in one line. If the user declines, drop it.
- When nobody can answer (headless runs, scheduled tasks), stay at tier 1 or 2 and note the suggestion in the result.

## Moving back down

Go down a tier when the higher one stops earning its cost: reviewers find nothing, agents wait on each other, the loop passes first time, or coordinating takes longer than the work. Say so, and suggest removing hooks or workflows that no longer catch anything.
