# CLI reference

## Top-level commands

```text
init
run
list
completion
validate
plan
secrets
update
clean-cache
schema
doctor
watch
```

## `mk init`

Create sample config. Format follows output extension.

```bash
mk init
mk init .mk/tasks.yaml
mk init --force
```

## `mk list`

List tasks.

```bash
mk list
mk list --plain
mk list --json
mk list --label area=ci
mk list --label area=ci --label kind=test
```

Notes:

- `--plain` removes table headers.
- `--json` good for tooling.
- `--no-color` disables colored output.
- `--label` accepts `KEY` or `KEY=VALUE`.

## `mk run`

Run one named task or all tasks matching labels.

```bash
mk run build
mk run --dry-run build
mk run --force build
mk run --json-events build
mk run --label area=ci
mk run --fzf
mk run --set os=linux --set arch=x86_64
```

Notes:

- `--dry-run` prints resolved plan only.
- `--force` bypasses task cache.
- `--json-events` emits newline-delimited execution events.
- `--fzf` chooses task name with `fzf` or `sk` before execution.
- `--fzf` is task selection only; it is separate from command `interactive: true`.
- `--set` filters matrix task variants by `KEY=VALUE`. Repeatable; all must match.
- Label-selected tasks run in deterministic sorted order.

## `mk plan`

Show resolved execution plan.

```bash
mk plan build
mk plan build --json
mk plan --label area=ci
mk plan --set os=linux
```

Use when debugging deps, command shape, container runtime choice, work dirs, or matrix variants.

## `mk validate`

Validate config without running tasks.

```bash
mk validate
mk validate --json
```

Use before CI adoption. Validation catches graph, parallel, label, matrix, and secret-setting problems.

## `mk schema`

Print JSON Schema for config file format.

```bash
mk schema > schema.json
```

Useful for editors, CI checks, code generation.

## `mk completion`

Generate shell completions.

```bash
mk completion bash
mk completion zsh
mk completion fish
mk completion powershell
mk completion elvish
```

Task-name completion dynamic for Bash, Zsh, Fish.

## `mk update`

Check for newer `mk` release.

```bash
mk update
```

## `mk clean-cache`

Remove task cache metadata.

```bash
mk clean-cache
```

Use when cache state suspect or after output layout change.

## `mk doctor`

Diagnose mk setup and configuration.

```bash
mk doctor
```

Useful for checking environment, runtimes, and secret vaults configuration.

## `mk watch`

Watch files and re-run a task on changes.

```bash
mk watch build
mk watch build -- --some-flag
mk watch --label area=ci
mk watch build --path src/ --path Cargo.toml --debounce 500ms --clear
```

Notes:

- `--path` overrides watched paths (repeatable; defaults to task inputs when absent).
- `--debounce` sets duration for filesystem event coalescing (e.g. 500ms, 1s, 2.5s).
- `--clear` clears terminal before each rerun (default: append output).

## `mk secrets`

Secret management root command. Full flow in [Secrets and Vault](secrets-and-vault).

### Vault commands

```bash
mk secrets vault init-vault
mk secrets vault store-secret app/token
mk secrets vault list-secrets
mk secrets vault show-secret app/token
mk secrets vault purge-secret app/token
mk secrets vault export-secret app/token
```

### Key commands

```bash
mk secrets key generate-key
mk secrets key list-keys
mk secrets key purge-key <key_name>
mk secrets key export-key <key_name>
mk secrets key import-key
```

### Other secret commands

```bash
mk secrets doctor
```

## Config selection

Global flag:

```bash
mk -c tasks.prod.yaml run deploy
```

Environment variable:

```bash
MK_CONFIG=tasks.prod.yaml mk run deploy
```

## Hints

- `mk plan` safer than guessing merged config behavior.
- `mk validate --json` easiest format for automation.
- Use `mk run --json-events` for streaming UI or CI annotations.
- `mk` also accepts bare task name: `mk build`.
