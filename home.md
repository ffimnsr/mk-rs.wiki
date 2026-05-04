# mk wiki

`mk` task runner docs. This wiki now split by job:

- [Getting Started](getting-started)
- [Schema Reference](schema-reference)
- [Examples and Patterns](examples-and-patterns)
- [CLI Reference](cli-reference)
- [Secrets and Vault](secrets-and-vault)

## Start here

1. Create config.
2. Validate config.
3. Inspect plan.
4. Run task.

```bash
mk init
mk validate
mk list
mk plan build
mk run build
```

Default config lookup order:

1. `tasks.yaml`
2. `tasks.yml`
3. `.mk/tasks.yaml`
4. `.mk/tasks.yml`
5. `mk.toml`
6. `tasks.toml`
7. `tasks.json`
8. `tasks.lua`
9. `.mk/tasks.toml`
10. `.mk/tasks.json`
11. `.mk/tasks.lua`

## Big features

- Task shorthand or full object schema.
- Local commands, nested tasks, container run, container build.
- Dependencies, preconditions, labels, and matrix variants.
- Plan output, validation, JSON events.
- Incremental cache with `inputs` and `outputs`.
- File watching and automatic re-runs with `mk watch`.
- System diagnostics with `mk doctor`.
- Secret vault with built-in PGP or system `gpg`.
- Generated tasks from `package.json` and Cargo command set.

## Quick example

```yaml
tasks:
  build:
    description: Build project
    commands:
      - command: cargo build

  test:
    depends_on:
      - build
    commands:
      - command: cargo test
```

Hints:

- Run `mk schema` for machine-readable JSON Schema.
- Run `mk validate --json` for editor/tool integration.
- Use `mk plan <task>` before first run on complex graphs.
