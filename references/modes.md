# Modes

Modes control search radius only.

Modes do not:

- choose the operation
- choose output structure
- add hidden roles, buckets, or axes
- justify rewriting a reductive or analytic step as a generative one

## Rule

Apply a mode only when the step does not reduce the number of units.

If a step clusters, prioritizes, filters, reduces, checks applicability, or checks environment fit, use `none`.

## Canonical Mode IDs

Use 4 canonical modes.

| id | aliases | use when |
|---|---|---|
| `mode_1` | `1`, `narrow_beam` | almost-synonymous micro-variation |
| `mode_2` | `2`, `base_beam` | neutral baseline run |
| `mode_3` | `3`, `wide_beam` | wide but still controlled exploration |
| `mode_4` | `4`, `extreme_beam` | deliberately far-from-average exploration |

## Quick Heuristic

- If the result should stay almost synonymous, use `mode_1`.
- If you need a baseline, use `mode_2`.
- If you need real variety without full breakage, use `mode_3`.
- If you need a deliberate break from safe thinking, use `mode_4`.

## Supported Notation

Users may specify modes in any of these forms:

1. Separate mode list

```text
Modes:
2. 2
3. 4
```

2. Inline per step

```text
2. decompose(2)
3. expand(4)
```

3. Alternation

```text
Alternation: 2-4
```

When alternation is used, apply it only to mode-eligible steps. Skip reductive or analytic steps and continue the alternation on the next eligible step.

## Early Rejection Rule

Do not reject a variant only because it is strange or intense.

First check:

1. Is it still connected to the task?
2. Does it create a new angle, conflict, metaphor, or principle?
3. Is it a hard contradiction or just unusual?

Delete only empty noise.

## Sampling Parameters

When the runtime supports it, modes should also adjust LLM sampling parameters:

| mode | temperature | top_p |
|---|---|---|
| `mode_1` | 0.3 | 0.85 |
| `mode_2` | 0.7 | 0.9 |
| `mode_3` | 1.0 | 0.95 |
| `mode_4` | 1.3 | 1.0 |

This makes the difference between modes physical, not just semantic. A narrow beam generates more predictable tokens; an extreme beam generates genuinely unexpected ones.
