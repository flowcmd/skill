# Validation rules reference

Every check performed by `flowcmd/cli/internal/parser/parser.go` before execution.

## Workflow-level

| Check | Error message |
|---|---|
| `name` non-empty | `workflow: 'name' is required` |
| `steps` non-empty | `workflow: at least one step is required` |

## Step-level (first pass)

For each step, in file order:

| Check | Error message |
|---|---|
| `name` non-empty | `step N: 'name' is required` |
| `len(name) <= 64` | `step "X": name exceeds 64 characters` |
| `name` matches `^[a-z][a-z0-9_-]*$` | `step "X": name must match ^[a-z][a-z0-9_-]*$` |
| `name` unique | `step "X": duplicate name` |
| `run` non-empty | `step "X": 'run' is required` |
| `retry.attempts >= 1` (if retry present) | `step "X": retry.attempts must be >= 1` |

## Step-level (second pass: templates)

For each step, both `run` and `when` strings are scanned for `{{ … }}` expressions:

| Check | Error message |
|---|---|
| Every `{{ }}` block contains at least one `steps.*` reference | `step "X": invalid template reference: {{ … }}` |
| Named reference targets an existing step | `step "X": template references unknown step "Y"` |
| Named reference targets an **earlier** step | `step "X": template references step "Y" which does not precede this step` |
| Indexed reference targets a step with index < current | `step "X": template references steps[N] which does not precede this step` |
| Reference is syntactically valid | `invalid template reference: "…"` |

## What the engine checks at runtime (not parse time)

- Referenced step has actually executed (was not skipped by `when`) → otherwise the step fails with `template: step "…" has not executed`.
- Indexed reference is within bounds of the step list at render time.

## What flowcmd does NOT validate

- Whether the `run:` command actually exists on PATH (you'll see the shell's `command not found` at runtime).
- Whether a referenced env var is set.
- Whether the JSON inside a `run:` block is well-formed.
- Step ordering beyond the template-reference-must-precede rule — you are free to put non-`parallel` steps after a parallel group without adding any dependency.
