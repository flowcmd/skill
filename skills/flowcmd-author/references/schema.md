# flowcmd schema reference

Exact Go struct definitions, copied from `flowcmd/cli/internal/types/types.go`.

## Workflow

```go
type Workflow struct {
    Name        string `yaml:"name"`
    Description string `yaml:"description,omitempty"`
    Steps       []Step `yaml:"steps"`
}
```

| Field | YAML key | Required | Notes |
|---|---|---|---|
| `Name` | `name` | yes | Free-form string. No regex constraints on the workflow name itself. |
| `Description` | `description` | no | Human-readable blurb. |
| `Steps` | `steps` | yes | Must contain at least one entry. |

## Step

```go
type Step struct {
    Name        string `yaml:"name"`
    Description string `yaml:"description,omitempty"`
    Run         string `yaml:"run"`
    When        string `yaml:"when,omitempty"`
    Parallel    bool   `yaml:"parallel,omitempty"`
    Retry       *Retry `yaml:"retry,omitempty"`
}
```

| Field | YAML key | Required | Notes |
|---|---|---|---|
| `Name` | `name` | yes | Regex `^[a-z][a-z0-9_-]*$`, ≤ 64 chars, unique within the workflow. |
| `Description` | `description` | no | |
| `Run` | `run` | yes | Executed via `/bin/sh -c`. Supports `{{ }}` interpolation. |
| `When` | `when` | no | Rendered to a string; falsy values (`""`, `"false"`, `"0"`) skip the step. |
| `Parallel` | `parallel` | no | Adjacent `parallel: true` steps form one concurrent group. |
| `Retry` | `retry` | no | See below. |

## Retry

```go
type Retry struct {
    Attempts int           `yaml:"attempts"`
    Delay    time.Duration `yaml:"delay"`
}
```

| Field | YAML key | Required (if `retry` block present) | Notes |
|---|---|---|---|
| `Attempts` | `attempts` | yes | Integer ≥ 1. Total attempts, not additional retries. |
| `Delay` | `delay` | yes | Go duration string: `500ms`, `5s`, `1m30s`, `2h`, … |

## StepResult (read-only, produced by the engine)

```go
type StepResult struct {
    Name     string
    State    StepState   // pending | running | completed | failed | skipped
    Output   string      // captured stdout
    Error    string      // captured stderr
    ExitCode int
    Started  time.Time
    Finished time.Time
    Attempts int
}
```

Templates read `Output`, `Error`, `ExitCode` as `output`, `error`, `exitcode`. Other fields are not exposed to templates.

## Not in the schema

If you see any of these keys in a draft, remove them — they are not parsed and their presence typically means the author confused flowcmd with GitHub Actions, Docker Compose, or a CI YAML:

`env` · `working_dir` · `cwd` · `shell` · `cmd` · `timeout` · `outputs` · `continue_on_error` · `needs` · `depends_on` · `uses` · `on` · `vars` · `inputs` · `matrix` · `image` · `services` · `jobs` · `stages`
