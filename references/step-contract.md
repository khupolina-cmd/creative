# Step Contract

Every executed or compiled step should be normalized into this shape.

## Required Fields

```yaml
step_id: step_01
operation_id: reframe
instruction: >
  Re-enter the current material from a stronger angle without prematurely optimizing for the final answer.
params: {}
input_source: initial_input
mode: none
goal_binding: none
constraints:
  - do not add hidden content scaffolds
expected_output_type: single_direction
auto_check: false
show_after_step:
  - what changed
  - what stayed stable
failure_checks:
  - only cosmetic paraphrase happened
```

## Required Meanings

- `step_id`: unique position inside the chain
- `operation_id`: canonical operation id
- `instruction`: task-specific directive for this step
- `params`: explicit step parameters such as counts, shapes, fixed buckets, or selection rules
- `input_source`: `initial_input`, `previous_step`, or `selected_branch`
- `mode`: one canonical mode id or `none`
- numeric aliases such as `1`, `2`, `3`, `4` should be normalized before execution
- `goal_binding`: `none`, `soft`, or `strict`
- `constraints`: step-local limits
- `expected_output_type`: expected result shape
- `show_after_step`: what to display after execution
- `failure_checks`: what would count as a bad execution
- `auto_check`: if `true`, run a mini-diagnostic immediately after the step completes — check whether the transformation actually happened (not just cosmetic rephrasing), whether the output type matches expectations, and whether the mode actually affected the result on mode-eligible steps. If a problem is detected, surface a short warning before proceeding to the next step. Default is `false`.

Step contract should always be interpreted inside a chain contract, not as a floating standalone unit.

## Allowed Output Types

- `list_of_units`
- `grouped_units`
- `ranked_units`
- `single_direction`
- `single_concept`
- `criteria_set`
- `mapped_relations`
- `adapted_version`
- `implementation_outline`
- `diagnostic_report`

## Runner Rule

For execution, each step should use only:

- the input material
- the optional goal if the current step requires it
- the previous allowed result
- the current step contract
- the mode if allowed
- explicit constraints

Do not use hidden future-step intent.

## Parameter Rule

If the user specifies a numeric or structural parameter, keep it explicit in `params`.

Examples:

- `target_count: 25`
- `decomposition_shape: 10x3`
- `fixed_clusters: ["A", "B", "C"]`
- `extra_clusters: 7`

Do not silently replace these with model-chosen defaults.

## Goal Rule

Goal should not bind every step equally.

- Use `none` for generative and expanding steps.
- Use `strict` for checking, adaptation, and reality-facing steps.
- Use `none` when the operation should work only on the current material.

## Alternation Rule

If the user specifies alternation such as `2-4` or `1-3-1-3`, expand it across mode-eligible steps only.

Do not force alternation onto:

- `cluster`
- `prioritize`
- `reduce`
- `feasibility_check`
- `environment_check`
- `constraint_fit`
- other clearly analytic or reductive steps
