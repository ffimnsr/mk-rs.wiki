# Examples and patterns

## Minimal task file

```yaml
tasks:
  hello: echo hello
```

## CI labels

```yaml
tasks:
  fmt:
    labels:
      area: ci
      kind: lint
    commands:
      - command: cargo fmt -- --check

  clippy:
    labels:
      area: ci
      kind: lint
    commands:
      - command: cargo clippy -- -D warnings

  test:
    labels:
      area: ci
      kind: test
    commands:
      - command: cargo test
```

```bash
mk list --label area=ci
mk run --label area=ci --label kind=lint
```

Hint: multiple `--label` filters combine with AND.

## Shared env + task env

```yaml
environment:
  RUST_LOG: info

tasks:
  serve:
    environment:
      PORT: "3000"
    env_file:
      - .env.local
    commands:
      - command: cargo run
```

## Saved outputs between tasks

```yaml
tasks:
  version:
    commands:
      - command: git rev-parse --short HEAD
        save_output_as: git_sha

  docker-tag:
    depends_on:
      - version
    environment:
      IMAGE_TAG: ${{ outputs.git_sha }}
    commands:
      - command: echo "$IMAGE_TAG"
```

Hints:

- Producer task must run before consumer.
- Parallel task mode cannot use saved outputs.

## Parallel local commands

```yaml
tasks:
  checks:
    execution:
      mode: parallel
      max_parallel: 2
      fail_fast: true
    commands:
      - command: cargo fmt -- --check
      - command: cargo clippy -- -D warnings
      - command: cargo test
```

Rules:

- Only non-interactive `local_run` commands allowed.
- No `retrigger: true`.
- No `${{ outputs.* }}` flow.

## Cache-aware build

```yaml
tasks:
  build:
    cache:
      enabled: true
    inputs:
      - Cargo.toml
      - Cargo.lock
      - src/**/*.rs
    outputs:
      - target/release/mk
    commands:
      - command: cargo build --release
```

Hints:

- `outputs` required for cache hit.
- If dependencies produce files, add those files to `inputs`.

## Container run

```yaml
tasks:
  test-in-container:
    commands:
      - image: rust:1.90
        container_command: ["cargo", "test"]
        mounted_paths:
          - .:/work/src:z
        runtime: auto
```

## Container build with dynamic labels

```yaml
tasks:
  image:
    commands:
      - command: git describe --tags --always
        save_output_as: version
      - container_build:
          image_name: ghcr.io/example/app
          context: .
          tags:
            - latest
            - ${{ outputs.version }}
          labels:
            - org.opencontainers.image.created=MK_NOW
            - org.opencontainers.image.revision=MK_GIT_REVISION
        verbose: true
```

## Generated npm and cargo tasks

```yaml
use_npm:
  package_manager: pnpm
  work_dir: web

use_cargo: true

tasks:
  all:
    commands:
      - task: build
      - task: test
```

Hints:

- `use_npm: true` reads `package.json` in config base dir.
- `use_cargo: true` adds commands like `build`, `test`, `clippy`, `fmt`.
- Generated task names can collide with manual names. Plan naming early.

## Extends

Base file:

```yaml
environment:
  RUST_LOG: info
```

Child file:

```yaml
extends: base.tasks.yaml
```

Pattern:

- Use `extends` for one parent config.
- Loading a config that declares `include` fails fast (deprecated and unsupported).

## Matrix task variants

```yaml
tasks:
  build:
    matrix:
      os:
        - linux
        - macos
      arch:
        - x86_64
        - aarch64
    environment:
      TARGET_OS: ${{ matrix.os }}
      TARGET_ARCH: ${{ matrix.arch }}
    commands:
      - command: echo "Building for $TARGET_OS ($TARGET_ARCH)"
```

```bash
mk run build --set os=linux --set arch=x86_64
mk plan build --set os=macos
```

Hints:

- Use `--set KEY=VALUE` to filter matrix runs. Repeatable; all must match.
- Matrix values are available in templates as `${{ matrix.KEY }}`.

## Secrets in env

```yaml
secrets:
  vault_location: .secrets/vault
  keys_location: .secrets/keys
  key_name: default

tasks:
  deploy:
    secrets_path:
      - prod/app
    environment:
      API_TOKEN: ${{ secrets.prod/api_token }}
    commands:
      - command: ./deploy.sh
```

Hint: `secrets_path` loads dotenv-style entries from vault path. `${{ secrets.* }}` pulls one secret value directly.
