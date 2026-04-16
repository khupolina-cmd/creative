# Chain Contract

Step contract describes one step.

Chain contract describes the whole chain as one action.

## Required Fields

```yaml
chain_id: chain_01
input_material: >
  Title and short product description.
goal: null
active_steps:
  - step_01
  - step_02
  - step_03
final_output_type: list_of_units
stop_condition:
  type: explicit_last_step
success_checks:
  - steps produce genuinely different transformations
  - modes affect search width in practice
transition_policy:
  generation_until_step: step_03
  evaluation_from_step: null
branch_policy:
  branching_allowed: true
  compare_allowed: true
  merge_allowed: true
```

## Why It Exists

Without chain contract, the runtime knows what a step is, but it does not know:

- when the chain is done
- what counts as success
- where generation should stop
- where evaluation should begin
