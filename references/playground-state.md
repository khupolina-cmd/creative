# Playground State

The playground needs a state model, not just step instructions.

## Minimal State

```yaml
session_id: session_01
branch_id: branch_A
active_chain_id: chain_01
active_step_id: step_03
step_revision: 2
replay_from_step: step_03
comparison_target: branch_base
state_note: >
  The user changed step 3 and is replaying the tail of the chain.
```

## Why It Exists

Without state model, branch / replay / compare are UX promises but not real runtime semantics.
