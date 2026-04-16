# Diagnostics

Use diagnostics when the user says a chain failed, a step was weak, a mode did nothing, or the result collapsed.

## Primary Failure Types

### `cosmetic_rephrase`

The step restated the material attractively but did not transform it.

### `premature_convergence`

The chain collapsed too early into a guessed final answer.

### `mode_collapse`

Changing the mode did not meaningfully change the result on a mode-eligible step.

### `constraint_violation`

The step broke an explicit limit from the user or chain definition.

### `context_bleed`

The step used extra context or prior reasoning that should not have been allowed.

### `operation_mismatch`

The named operation and the actual behavior do not match.

### `bad_instruction`

The operation may be valid, but the step instruction is too vague, too loaded, or internally contradictory.

## Diagnosis Order

1. Identify the failing step.
2. Check operation match.
3. Check whether the mode was allowed and meaningful.
4. Check whether the output type matches the intended result.
5. Check constraints.
6. Check for hidden convergence or context bleed.

## Fix Pattern

Return:

- the primary failure
- why it happened
- one local fix
- one chain-level fix if needed
