# Execution model reference

Source: `flowcmd/cli/internal/engine/engine.go`.

## Shell

Every step runs as:

```go
exec.CommandContext(ctx, "sh", "-c", step.Run)
```

- The shell is POSIX `sh`, not bash. Avoid bashisms (`[[ ]]`, `<()`, arrays) unless the user's machine links `sh` → `bash`.
- Stdout and stderr are captured separately.
- Exit code is preserved; non-zero → failure.
- The step inherits the parent process's environment.
- The working directory is the process's CWD at the time `flowcmd run` was invoked.

## Grouping

Steps are grouped by a single pass that folds adjacent `parallel: true` entries:

```go
// pseudocode mirroring engine.go
for each step s in workflow.steps:
    if s.parallel:
        append s to current group
    else:
        flush current group (if any) as its own group
        append [s] as a group
flush any trailing group
```

Consequences:

- Three consecutive `parallel: true` steps = one group of three concurrent steps.
- A non-parallel step between two parallel runs splits them into separate groups.
- A lone `parallel: true` step (no parallel neighbours) still forms a group of one — harmless but pointless.

Groups are executed **sequentially**. The engine waits for every step in a group to finish before starting the next group.

## Parallel group lifecycle

```go
groupCtx, cancel := context.WithCancel(parentCtx)
defer cancel()

for each step in group:
    go func() {
        if err := runStep(groupCtx, step); err != nil {
            // record first error, then:
            cancel()   // signals the rest of the group to abort
        }
    }()
wait for all goroutines
return first error (if any)
```

- All steps in the group start roughly simultaneously.
- The first failing step triggers `cancel()` on the group's shared context. Remaining running steps in the group see the cancellation on their exec context and terminate.
- Only the first error is propagated; subsequent failures in the same group are suppressed.
- After any group fails, the workflow halts — later groups do not run.

## Retry loop

For a step with `retry: { attempts: N, delay: D }`:

```
for attempt := 1..N:
    run the step
    if success: break
    if attempt == N: fail
    sleep D  (interruptible by context cancellation)
```

- Exit code 0 on any attempt ⇒ step succeeds.
- Retry waits honour context cancellation (Ctrl-C, parallel-group cancel, parent timeout). A cancelled delay short-circuits the loop.
- `retry` and `parallel` can coexist — a parallel-group step that fails on its last attempt still triggers the group's cancel.

## `when` evaluation

For each step, before running (or retrying):

1. If `when` is empty, proceed.
2. Otherwise render `when` using completed step results and evaluate with `EvalBool` (see `template-syntax.md`).
3. Falsy ⇒ the step is marked `skipped` and its result is recorded with no output. Subsequent references to this step's output will render as the empty string, but the engine does not treat a reference-to-skipped-step as an error at template extraction time — it only fails if the referenced step has never been registered as a result at all.

`when` runs ONCE per step, before the retry loop. A skipped step does not retry.

## State machine

```
pending ──► running ──► completed   (exit 0)
                   ╰──► failed      (non-zero exit, exec error, or cancelled)
        ╰──► skipped                (when evaluated false)
```

`StepResult.Attempts` records how many times the step's shell command was invoked (relevant for retries).
