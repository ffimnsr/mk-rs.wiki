# Secrets and vault

`mk` supports two secret backends:

- `built_in_pgp`: mk-managed key files.
- `gpg`: system `gpg` binary. Good for YubiKey and passphrase-protected keys.

Prefer canonical config block:

```yaml
secrets:
  backend: built_in_pgp
  vault_location: .secrets/vault
  keys_location: .secrets/keys
  key_name: default
  secrets_path:
    - app/dev
```

GPG variant:

```yaml
secrets:
  backend: gpg
  vault_location: .secrets/vault
  gpg_key_id: ABCDEF0123456789
```

## Resolution order

Secrets config resolves by source priority:

1. CLI flags
2. Task `secrets` block / legacy task fields
3. Root `secrets` block / legacy root fields
4. Vault metadata file
5. Defaults

Check effective result:

```bash
mk secrets doctor
```

## Vault init

Built-in PGP vault:

```bash
mk secrets key generate-key --name default
mk secrets vault init-vault \
  --vault-location .secrets/vault \
  --key-name default \
  --write-config
```

GPG-backed vault:

```bash
mk secrets vault init-vault \
  --vault-location .secrets/vault \
  --gpg-key-id ABCDEF0123456789 \
  --write-config
```

What init does:

- creates vault dir if missing
- writes `.vault-meta.toml`
- optionally writes root `secrets:` block into active YAML config

Limit: `--write-config` supports YAML config only.

## Key subcommands

### `mk secrets key generate-key`

Create mk-managed private key.

```bash
mk secrets key generate-key --name default
mk secrets key generate-key --location .secrets/keys --name ci --force
```

### `mk secrets key list-keys`

List built-in PGP key files.

```bash
mk secrets key list-keys
```

### `mk secrets key purge-key`

Delete key file.

```bash
mk secrets key purge-key --name ci
```

### `mk secrets key export-key`

Write armored private key to file.

```bash
mk secrets key export-key --name default --output backup.key
```

### `mk secrets key import-key`

Register local GPG key reference and export public key metadata.

```bash
mk secrets key import-key --gpg ABCDEF0123456789 --name yubikey
```

Notes:

- Command verifies key exists in local GPG keyring.
- Writes `<name>.gpg` metadata file.
- Exports public key to `<name>.pub`.

## Vault subcommands

### `mk secrets vault list-secrets`

List secret paths. Optional prefix filter.

```bash
mk secrets vault list-secrets
mk secrets vault list-secrets app
mk secrets vault list-secrets --plain
```

### `mk secrets vault store-secret`

Store or overwrite one secret.

```bash
mk secrets vault store-secret app/token supersecret
printf '%s' "$TOKEN" | mk secrets vault store-secret app/token
mk secrets vault store-secret app/token supersecret --force
```

Notes:

- If `[VALUE]` missing, command reads stdin.
- Built-in PGP backend requires key file in `keys_location`.
- GPG backend requires resolved `gpg_key_id`.

### `mk secrets vault show-secret`

Read one secret.

```bash
mk secrets vault show-secret app/token
mk secrets vault show-secret app/token --plain
```

### `mk secrets vault export-secret`

Write secret to file or stdout.

```bash
mk secrets vault export-secret app/token --output token.txt
mk secrets vault export-secret app/token
```

### `mk secrets vault purge-secret`

Delete secret dir. Destructive. Requires explicit confirmation.

```bash
mk secrets vault purge-secret app/token --yes
```

## Top-level secret subcommands

Top-level aliases wrap common vault/key actions:

```bash
mk secrets list-keys
mk secrets init-vault
mk secrets export-secret app/token
mk secrets doctor
```

Useful when you want short path without entering `key` or `vault`.

## Using secrets in tasks

### Load secret env files

`secrets_path` loads vault entries as dotenv-style env vars:

```yaml
secrets:
  vault_location: .secrets/vault
  keys_location: .secrets/keys
  key_name: default

tasks:
  deploy:
    secrets_path:
      - prod/app
    commands:
      - command: ./deploy.sh
```

### Inline template lookup

```yaml
tasks:
  show-token:
    commands:
      - command: echo "${{ secrets.prod/api_token }}"
```

### Task-level override

```yaml
tasks:
  prod-deploy:
    secrets:
      backend: gpg
      vault_location: .secrets/prod
      gpg_key_id: ABCDEF0123456789
    commands:
      - command: ./deploy-prod.sh
```

## Hints

- Run `mk secrets doctor` first when decryption path confusing.
- Prefer `secrets:` block over legacy `vault_location` / `keys_location` fields.
- Use GPG backend for hardware keys.
- Keep `secrets_path` for dotenv bundles. Use `${{ secrets.* }}` for single values.
- `mk validate` can warn about mixed legacy and canonical secret settings.
