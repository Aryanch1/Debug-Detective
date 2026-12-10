---
name: Debug Detective
description: A structured debugging workflow that takes an error message, stack trace, or failing behaviour and works step by step to a root cause and a verified fix. Use when code fails and the cause is not obvious.
author: Aryanmouli Cherupalli
---

# Debug Detective

Author: Aryanmouli Cherupalli

Debugging fails when people change five things at once. This skill slows the work down in the right way: reproduce first, read the error literally, form one hypothesis at a time, and test the smallest change that proves or disproves it. The output is a root cause you can explain, not a fix you hope holds.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/debug-detective`
- `/debug-detective` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Debug this error"
- "Why is my code crashing"
- "Help me find this bug"
- "My app fails when I do this"
- "Read this stack trace"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /debug-detective"
- "What does /debug-detective do?"
- "Explain the Debug Detective skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The error or failing behaviour (required): exact error text, stack trace, or a precise description of what happens.
2. The code or setup involved (required): the relevant function, config, or versions.
3. What changed recently (optional but valuable): deploys, dependency updates, new data.

## The debugging order

- **Reproduce:** find the smallest input or steps that fail every time. A bug you cannot reproduce is a bug you cannot verify as fixed.

- **Read literally:** the first line names the error type, the stack trace names the last own code frame before library frames, that frame is the first suspect.

- **Bisect:** comment out, roll back, or halve the input until the failure appears and disappears with one piece.

- **Hypothesise once:** write one cause in one sentence, predict what a test will show, then run that test.

- **Fix the cause, not the symptom:** no broad try/catch, no retry loops, and no version downgrades without evidence they address the cause.

## Workflow

Follow these steps in order.

1. Restate the failure in one sentence and confirm the exact error text.
2. Give reproduction steps, or the questions needed to get them.
3. Identify the first suspect frame or component and say why.
4. List hypotheses in order, each with the test that would prove or disprove it.
5. Recommend the smallest next test to run now.
6. Once a cause is confirmed, give the fix and a verification step that reruns the original failure.

## Output format

Produce the output in exactly this structure:

```
DEBUG REPORT
Failure: [one sentence]
Exact error: [quoted error text or 'not supplied']

REPRODUCE
- [steps, or what is still needed]

FIRST SUSPECT
- [frame/component] — [why]

HYPOTHESES IN ORDER
1. [cause] — Test: [test] — Expect if true: [result]
2. [cause] — Test: [test] — Expect if true: [result]

NEXT TEST TO RUN NOW: [smallest test]
FIX (only when a cause is confirmed): [fix, or 'not yet confirmed']
VERIFY: [rerun that proves the fix]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
