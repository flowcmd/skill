# flowcmd skills

Agent skills that teach any AI coding agent (Claude Code, Cursor, Codex, Windsurf, Copilot, Cline, …) how to author valid [flowcmd](https://github.com/flowcmd/cli) workflows and wire in any LLM backend.

Distributed through the open [skills.sh](https://skills.sh) ecosystem.

## Install

```bash
# All three skills, to every agent installed on your machine
npx skills add flowcmd/flowcmd

# Just the authoring skill, globally, for Claude Code
npx skills add flowcmd/flowcmd --skill flowcmd-author -a claude-code -g

# List what's inside before installing
npx skills add flowcmd/flowcmd --list
```

Replace `flowcmd/flowcmd` with the actual `<owner>/<repo>` once this directory is pushed as its own GitHub repo (or keep it as a subpath of the parent monorepo and pass the full URL).

## What's inside

| Skill | Purpose |
|---|---|
| **flowcmd-author** | Write and fix flowcmd YAML workflows. Covers the full schema, template syntax, validation rules, parallel groups, retry/when semantics, and anti-patterns agents commonly hallucinate. |
| **flowcmd-install** | Install the `flowcmd` binary on the user's machine (curl \| sh or PowerShell). |
| **flowcmd-llm-recipes** | Backend-specific snippets for calling Ollama, Claude CLI, llama.cpp, Hugging Face inference, Unsloth-served endpoints, OpenAI, and custom HTTP APIs from a flowcmd step. |

## How it stays honest

Every YAML file under `skills/flowcmd-author/examples/` is validated against the real `flowcmd` binary in CI (`.github/workflows/lint.yml`). If a flowcmd schema change breaks an example, the build fails — the skill gets updated before it can drift.

## License

MIT — see [LICENSE](./LICENSE).
