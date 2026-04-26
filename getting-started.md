# Getting started

## Install

From Cargo:

```bash
cargo install --locked mk
```

From release binary: download release from GitHub, then place `mk` on `PATH`.

## Create first config

```bash
mk init
```

`mk init` writes sample configs for `.yaml`, `.yml`, `.toml`, `.json`, and `.lua`.

## First file

```yaml
tasks:
  hello:
    description: Print greeting
    commands:
      - command: echo "hello from mk"

  ci:
    depends_on:
      - hello
    commands:
      - command: cargo test
```

Shortest form also valid:

```yaml
tasks:
  hello: echo "hello from mk"
```

## First commands

```bash
mk list
mk validate
mk plan ci
mk run ci
```

## How task execution works

- `depends_on` run first.
- `preconditions` run before commands.
- Root `environment` + `env_file` load before task env.
- Task `environment` + `env_file` overlay root values.
- Task runs sequential by default.
- Cache skip only happens when `cache.enabled: true` and declared `outputs` still match fingerprint.

## Config discovery

If `-c/--config` missing, `mk` looks for:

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

## First useful patterns

Environment:

```yaml
environment:
  RUST_LOG: info

tasks:
  test:
    env_file:
      - .env.test
    environment:
      PROFILE: test
    commands:
      - command: cargo test
```

Labels:

```yaml
tasks:
  lint:
    labels:
      area: ci
      kind: lint
    commands:
      - command: cargo clippy -- -D warnings
```

```bash
mk list --label area=ci
mk run --label area=ci --label kind=lint
```

## Hints

- Use `mk validate` before `mk run`.
- Use `mk plan --json` when building editor or CI tooling.
- Use `mk run --dry-run` for resolved execution order.
- Use full task object when you need deps, env, cache, secrets, labels, or non-local runners.
