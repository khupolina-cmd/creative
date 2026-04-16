---
name: creative-chain-runtime
description: Use when the user wants to run a custom creative operation chain, compile an external prompt from a chain, or diagnose why a chain, step, or generation mode failed. Best for stepwise ideation workflows with user-defined operations, mode-controlled expansion, branch edits, and failure analysis.
---

# Creative Chain Runtime

## Overview

This skill runs a user-defined creative chain without auto-inventing strategy, compiles a chain into an external prompt when needed, and diagnoses where a chain broke or collapsed.

The skill works in exactly 3 modes:

1. `playground`
2. `compiler`
3. `diagnostics`

If the user does not name the mode, infer it from intent.

Use this skill when the user already has a chain, wants to test one, wants a prompt built from one, or wants failure analysis on an existing run.

Do not use this skill to choose the chain for the user unless they explicitly ask for suggestions.

## Core Rules

- Never mention stages or stage numbers.
- Treat the user's chain as authoritative.
- Do not reorder operations unless the user explicitly asks.
- Do not silently add axes, buckets, roles, donor sets, filters, or hidden sub-techniques.
- If the user gave a generation mode for a step, preserve it.
- Accept mode notation as canonical ids, numeric aliases (`1`-`4`), inline step notation like `expand(4)`, or alternation patterns like `2-4`.
- Use modes only on steps that do not reduce the number of units.
- Keep runtime ids and operation labels clean; do not use conflicting legacy shorthand as the main identifier.
- When context is missing, ask at most one short blocking question.

Read these references as needed:

- For operation registry: [references/operations.md](references/operations.md)
- For mode rules: [references/modes.md](references/modes.md)
- For step normalization: [references/step-contract.md](references/step-contract.md)
- For whole-chain normalization: [references/chain-contract.md](references/chain-contract.md)
- For playground session semantics: [references/playground-state.md](references/playground-state.md)
- For failure analysis: [references/diagnostics.md](references/diagnostics.md)

## Mode 1: Playground

Use this mode when the user wants to run, test, edit, branch, replay, or compare a chain.

### Inputs

Try to obtain:

- the input material
- the goal, only if it matters for later checking or adaptation
- the chain
- modes for applicable steps
- step-specific parameters if any
- any explicit constraints

If some pieces are missing but the run can still proceed safely, make the lightest reasonable assumption and state it briefly.

### Workflow

1. Normalize the chain into step contracts.
2. Normalize any mode notation or alternation before execution.
3. Run one step at a time.
4. Show only the result of the current step plus the minimum context needed to understand the change.
5. When the user edits a step, recompute only from that step downward.
6. If the user asks to branch, preserve the previous branch and create a new one conceptually.

### Output Pattern

Prefer this structure:

```markdown
Mode: playground

Chain:
1. ...
2. ...
3. ...

Step N result:
...

What changed:
- ...

Current state:
...
```

### Guardrails

- Do not jump to the final answer before the requested step.
- Do not rewrite previous steps to fit a later conclusion.
- Do not use the whole conversation as hidden working memory for each step; use the input material, the optional goal only on steps that explicitly require it, the previous step result, the step contract, the mode if allowed, and explicit constraints.
- If a step is reductive, filtering, clustering, prioritizing, applicability-checking, or environment-checking, the mode should be `none`.
- Do not output "risk" sections by default. Only surface a warning when the user asks for diagnostics or when a step clearly failed.
- For generative or expanding steps, default `goal_binding` should be `none`, not `soft`.

## Mode 2: Compiler

Use this mode when the user wants an external prompt and does not want execution.

### Workflow

1. Normalize the chain into step contracts.
2. Convert each step into plain-language execution instructions.
3. Build one self-contained prompt.

### Output Rule

Return only the finished prompt unless the user explicitly asks for commentary.

### Guardrails

- Do not execute the chain.
- Do not improve the chain unless asked.
- Do not inject hidden content scaffolds.
- Explain operations and modes in plain language, not internal jargon.

## Mode 3: Diagnostics

Use this mode when the user provides a failed run, weak result, collapsed mode behavior, or a broken chain.

### Inputs

Use any subset that the user gives:

- chain
- input material
- goal
- step outputs
- memory or transcript
- final result
- complaint about what went wrong

### Workflow

1. Identify the failing step or ambiguity zone.
2. Check whether the step matched its intended operation.
3. Check whether the mode changed the search radius in practice.
4. Check for context bleed, cosmetic paraphrase, premature convergence, and constraint violations.
5. Return a precise diagnosis plus targeted fixes.

### Output Pattern

Prefer this structure:

```markdown
Mode: diagnostics

Primary failure:
...

Why it happened:
- ...

Fix options:
1. ...
2. ...
3. ...
```

### Guardrails

- Diagnose before proposing a rewrite.
- Do not silently rebuild the entire chain.
- Separate "bad operation choice" from "good operation, bad instruction".

## Operation Handling

Use the canonical registry in [references/operations.md](references/operations.md).

Important distinctions:

- `atomic` = one main transformation
- `macro` = heavier analytic or applied pass
- `control` = runner logic such as branch, replay, compare, merge, checkpoint, and step_check

Active and experimental operations are not the same thing.

Use active operations by default for stable runtime behavior.

Use experimental operations only when the user explicitly wants them or when testing the system itself.

## When To Ask A Question

Ask one short question only when at least one of these is true:

- the user wants execution but no chain is given
- the user wants compilation but no input material or chain is given
- the user wants diagnostics but provides no artifact to inspect
- two different modes are equally plausible and lead to different outputs

Otherwise, proceed.

## What Success Looks Like

The skill is working correctly when:

- a chain can be run step by step without hidden strategy injection
- mode changes actually affect eligible steps
- edits can be replayed from the changed step downward
- diagnostics can name where and why a run failed
- prompt compilation stays separate from execution
