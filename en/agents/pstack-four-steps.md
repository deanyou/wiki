---
layout: default
title: pstack in Four Steps
parent: Agent Tooling
nav_order: 3
---

# pstack in Four Steps: Open Only the Step You Lack

> 中文版：[pstack 四步法：只开缺的那一步](../../agents/pstack-four-steps.md)

One rule: **first check that the agent understood what you want, then decide whether more steps are worth it**. Lacking direction, fix direction. Lacking words, add words. Only execution left, go straight to execution. Do not run the full chain for the sake of completeness — restating, adding terms, and rewriting to expert standard for a small fix is how tokens burn through.

Source: how Japanese engineer kaito (@cu30rry_) uses it, as summarized in Chinese posts. All four commands and their behavior were checked against the local fork (deanyou/pstack, 0.15.51).

## The four steps

| Step | Command | What it does | Output |
|---|---|---|---|
| 1. Fix direction | `/in-your-own-words` | The agent restates your intent, spec, and goal in its own words. Fix the direction first. A wrong restatement costs one message to correct; wrong code costs far more. | A restatement |
| 2. Add expert words | `/reframe` | It teaches you the words experts use: 8–12 terms, ranked by how much each changes what gets built, each with one plain sentence, a link to a real project, paper, or system, and what it lets you ask an agent for. Then it borrows words from neighboring fields that solved the same problem and rewrites your description. | A rewritten description |
| 3. Go deeper | `/sharpen` | It sharpens the prompt the way an expert works: what a top professional would do that you did not ask for, the rawest material they would start from, the methods and tools they would use, and what proves the result is right. Choices an experiment can settle get prototyped first. Deeper, not bigger. | A rewritten prompt |
| 4. Execute | `/poteto-mode` | Hand the polished prompt to it and let it do the work. | The result |

Mind the boundary of step 3: `/sharpen` only rewrites the prompt. **It does not run the task.** Execution is step 4.

`/reframe` is the step most worth knowing on its own. It arrived in 0.15.47, and it is the [vocabulary post](poteto-vocabulary.md) in working form: you can only ask for what you can imagine, and expert words are the vocabulary of imagination.

## Which steps to skip

| Situation | Open |
|---|---|
| A field you do not know, a technology choice, or a design brief for `/architect` | All four: 1 → 2 → 3 → 4 |
| Work you know well, or a medium task | Only step 1, `/in-your-own-words`, to fix direction |
| Context is already complete | Skip the talk. One line: `/poteto-mode do it` |

Before you start, ask one question: **this time, do I lack direction, words, or only execution?** Open only the step that fills the gap.

## Why you are in control

All four commands set `disable-model-invocation: true` in the fork. They load only on a slash command and never load on their own. So "open only the step you lack" is real: unless you name it, no step runs.

## Sources

- How kaito (@cu30rry_) uses it, as summarized in Chinese posts
- Skill sources: deanyou/pstack fork (0.15.51), `skills/in-your-own-words/SKILL.md`, `skills/reframe/SKILL.md`, `skills/sharpen/SKILL.md`, `skills/poteto-mode/SKILL.md`
- `/reframe` arrived in upstream 0.15.47 (2026-11-24); 0.15.48 added the disambiguation step of listing the two or three problems a vague description could mean before picking one
