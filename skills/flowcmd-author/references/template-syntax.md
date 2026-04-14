# Template syntax reference

Verbatim from `flowcmd/cli/internal/template/template.go`.

## Grammar

```
template    := '{{' WS? expr WS? '}}'
expr        := ref | ref op literal
ref         := 'steps.' NAME '.' prop
             | 'steps[' INDEX ']' '.' prop
prop        := 'output' | 'error' | 'exitcode'
op          := '==' | '!='
literal     := any token, optionally wrapped in "…" or '…' (quotes are stripped)
NAME        := matches [a-z][a-z0-9_-]*
INDEX       := non-negative integer (0-based)
```

## Regex (engine source)

```
^steps(?:\.([a-z][a-z0-9_-]*)|\[(\d+)\])\.(output|error|exitcode)$
```

## Evaluation rules

1. Each `{{ … }}` block is evaluated independently. No multi-expression composition.
2. A bare reference renders to the property's string value (stdout/stderr are `strings.TrimSpace`'d; exit code is formatted as a decimal integer).
3. A three-token comparison (`<ref> == <literal>` or `<ref> != <literal>`) renders to the literal string `"true"` or `"false"`.
4. Referenced steps must have already executed. A reference to a step that was skipped or hasn't run yields an error.
5. Literals in comparisons are compared as strings — there is no numeric comparison. `{{ steps.x.exitcode == '0' }}` works; `{{ steps.x.exitcode == 0 }}` also works because quotes are stripped from the literal token, but be explicit and quote.

## `when` truthiness

```go
func EvalBool(rendered string) bool {
    s := strings.TrimSpace(rendered)
    if s == "" || s == "false" || s == "0" {
        return false
    }
    return true
}
```

| Rendered value | Boolean |
|---|---|
| `""` (empty) | false |
| `"false"` | false |
| `"0"` | false |
| anything else | true |

## Things the template engine does NOT have

- No filters (`| upper`, `| trim`, `| json`)
- No function calls (`len(x)`, `default(x, 'y')`)
- No arithmetic (`+`, `-`, `*`)
- No boolean composition (`&&`, `||`, `not`)
- No environment variable access (`env.FOO`)
- No workflow-level variables (no `vars:`, `inputs:`)
- No indirection / variable references (cannot store a ref in a variable)

If you need any of those, do it inside the shell script in `run:`.
