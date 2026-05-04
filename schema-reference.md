# Schema reference

`mk` root schema type: `TaskRoot`. Generate exact JSON Schema with:

```bash
mk schema
```

## Root fields

```yaml
tasks: {}
environment: {}
env_file: []
secrets_path: []
secrets:
  backend: built_in_pgp | gpg
  vault_location: .secrets/vault
  keys_location: .secrets/keys
  key_name: default
  gpg_key_id: ABCDEF0123456789
  secrets_path: []
use_npm: true | { package_manager: pnpm, work_dir: web }
use_cargo: true | { work_dir: . }
container_runtime: auto | docker | nerdctl | podman
include:
  - extra.tasks.yaml
  - name: more.tasks.yaml
    overwrite: true
extends: base.tasks.yaml
```

Field notes:

- `tasks`: map of task name -> task definition.
- `environment`: root env vars for all tasks.
- `env_file`: dotenv-style files loaded before task env files.
- `secrets_path`: secret paths loaded into env before task commands.
- `secrets`: canonical secret config block. Prefer this over legacy root secret fields.
- `vault_location`, `keys_location`, `key_name`, `gpg_key_id`: legacy root secret fields. Still supported. `secrets` cleaner.
- `use_npm`: expose `package.json` scripts as tasks.
- `use_cargo`: expose common Cargo commands as tasks.
- `container_runtime`: default runtime for container commands.
- `include`: merge extra task files.
- `extends`: inherit from another root task file.

## Task definition forms

Shorthand:

```yaml
tasks:
  fmt: cargo fmt
```

Full object:

```yaml
tasks:
  test:
    description: Run test suite
    depends_on:
      - fmt
    preconditions:
      - command: test -f Cargo.toml
    labels:
      area: ci
      kind: test
    environment:
      RUST_BACKTRACE: "1"
    env_file:
      - .env.test
    shell: bash
    execution:
      mode: sequential
      max_parallel: 4
      fail_fast: true
    cache:
      enabled: true
    inputs:
      - src/**/*.rs
      - Cargo.lock
    outputs:
      - target/debug/my-bin
    matrix:
      os:
        - linux
        - macos
      arch:
        - x86_64
        - aarch64
    ignore_errors: false
    verbose: true
    commands:
      - command: cargo test
```

## Task object fields

Required:

- `commands`: array of command entries.

Optional:

- `preconditions`: array of precondition objects.
- `depends_on`: array of task names or `{ name: task }`.
- `labels`: metadata map for `mk list/run/plan --label`.
- `description`: free text shown in listings.
- `environment`: task-local env vars.
- `env_file`: task-local env files.
- `secrets_path`: secret paths to load as env vars.
- `secrets`: task-local secret settings override.
- `vault_location`, `keys_location`, `key_name`, `gpg_key_id`: legacy task-local secret fields.
- `shell`: string shell or object form.
- `parallel`: legacy bool shortcut for `execution.mode`.
- `execution`: `{ mode, max_parallel, fail_fast }`.
- `cache`: `{ enabled }`.
- `inputs`: files/globs affecting cache fingerprint.
- `outputs`: produced files used by cache validation.
- `matrix`: task variants to execute (e.g. `{ os: [linux, macos] }`).
- `ignore_errors`: task-level default.
- `verbose`: task-level default.

## Command entry variants

### 1. Shell string shorthand

```yaml
commands:
  - cargo test
```

Uses task shell. No per-command flags.

### 2. `local_run`

Detected by `command:` object form:

```yaml
commands:
  - command: cargo test -- --nocapture
    shell: bash
    test: test -f Cargo.toml
    work_dir: .
    interactive: false
    retrigger: false
    ignore_errors: false
    save_output_as: test_output
    verbose: true
```

Field notes:

- `command`: actual shell command string.
- `shell`: override shell for this command.
- `test`: command gate. If test fails, command skipped.
- `work_dir`: run relative to config file base dir.
- `interactive`: attach terminal directly.
- `retrigger`: non-interactive only. Lets terminal user restart command manually with `R`.
- `save_output_as`: capture stdout for `${{ outputs.NAME }}` templates.
- `ignore_errors`, `verbose`: command-local override.

### 3. `task_run`

```yaml
commands:
  - task: build
    ignore_errors: false
    verbose: true
```

Runs another task inline as command step.

### 4. `container_run`

```yaml
commands:
  - image: ghcr.io/example/app:latest
    container_command: ["cargo", "test"]
    mounted_paths:
      - .:/workspace:z
      - ./target:/cache
    runtime: podman
    ignore_errors: false
    verbose: true
```

Field notes:

- `image`: container image name.
- `container_command`: argv array run inside container.
- `mounted_paths`: bind mounts. Relative host paths resolve from config dir when mount looks like filesystem path.
- `runtime`: `auto`, `docker`, `nerdctl`, or `podman`.

### 5. `container_build`

```yaml
commands:
  - container_build:
      image_name: example/app
      context: .
      containerfile: Containerfile
      tags: ["latest", "${{ outputs.version }}"]
      build_args: ["RUST_VERSION=1.90"]
      labels:
        - org.opencontainers.image.created=MK_NOW
        - org.opencontainers.image.revision=MK_GIT_REVISION
      sbom: true
      no_cache: false
      force_rm: true
      runtime: docker
    verbose: true
```

Field notes:

- `tags` default to `["latest"]`.
- `labels` support raw text, shell expressions, templates, and built-ins `MK_NOW`, `MK_GIT_REVISION`, `MK_GIT_REMOTE_ORIGIN`.
- Container build failures are fatal even if task `ignore_errors` is true.

## Dependency and include forms

Dependencies:

```yaml
depends_on:
  - build
  - name: test
```

Includes:

```yaml
include:
  - ci.tasks.yaml
  - name: local.tasks.yaml
    overwrite: true
```

Hints:

- `overwrite: true` lets included task replace existing task name.
- `extends` better for base-root inheritance. `include` better for additive merge.

## Shell forms

String:

```yaml
shell: bash
```

Object:

```yaml
shell:
  command: bash
  args: ["-lc"]
```

## Secret settings block

Use same shape at root or task level:

```yaml
secrets:
  backend: built_in_pgp
  vault_location: .secrets/vault
  keys_location: .secrets/keys
  key_name: default
  secrets_path:
    - app/prod
```

GPG-backed vault:

```yaml
secrets:
  backend: gpg
  vault_location: .secrets/vault
  gpg_key_id: ABCDEF0123456789
```

## Template expressions

Supported inside task env values and local commands:

- `${{ env.NAME }}`
- `${{ secrets.path/to/secret }}`
- `${{ outputs.saved_name }}`

Example:

```yaml
tasks:
  version:
    commands:
      - command: git describe --tags --always
        save_output_as: version

  image:
    depends_on:
      - version
    environment:
      IMAGE_TAG: ${{ outputs.version }}
    commands:
      - command: echo "tag=$IMAGE_TAG"
```

## Cache semantics

Enable cache:

```yaml
cache:
  enabled: true
inputs:
  - src/**/*.rs
  - Cargo.lock
outputs:
  - target/release/app
```

Rules:

- Cache hit skips task commands only.
- Dependencies still run first.
- Preconditions still run first.
- No `outputs` means no cache hit possible.
- Task with `depends_on` should declare dependency-produced files in `inputs` if they affect output.

## Validation rules worth knowing

- Task must have at least one command.
- Dependency name cannot be empty, self-reference, or missing.
- Parallel mode only supports non-interactive `local_run` commands without `retrigger: true`.
- Parallel mode cannot use saved outputs.
- `execution.max_parallel` must be `> 0`.
- Empty label keys/values warn.
- `mk.` label prefix warns as reserved.
- Mixed legacy secret fields and `secrets` block may warn.

## Full example

```yaml
environment:
  CARGO_TERM_COLOR: always

secrets:
  vault_location: .secrets/vault
  keys_location: .secrets/keys
  key_name: default
  secrets_path:
    - app/dev

use_cargo: true
container_runtime: auto

tasks:
  version:
    commands:
      - command: git describe --tags --always
        save_output_as: version

  lint:
    labels:
      area: ci
      kind: lint
    commands:
      - command: cargo clippy -- -D warnings

  test:
    labels:
      area: ci
      kind: test
    depends_on:
      - version
    environment:
      APP_VERSION: ${{ outputs.version }}
    cache:
      enabled: true
    inputs:
      - src/**/*.rs
      - Cargo.lock
    outputs:
      - target/debug/app
    commands:
      - command: cargo test
```
