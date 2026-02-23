# SAFE GitHub Action

Encrypt and decrypt files in GitHub Actions with [SAFE](https://thesafe.dev) — modern file encryption with post-quantum support.

## Usage

### Encrypt secrets in CI

```yaml
- uses: grittygrease/safe-action@v1
  with:
    command: encrypt
    input: .env.production
    output: .env.production.safe
    password: ${{ secrets.SAFE_PASSWORD }}
```

### Decrypt secrets during deployment

```yaml
- uses: grittygrease/safe-action@v1
  with:
    command: decrypt
    input: .env.production.safe
    output: .env.production
    password: ${{ secrets.SAFE_PASSWORD }}
```

### Encrypt for team members (GitHub usernames)

```yaml
- uses: grittygrease/safe-action@v1
  with:
    command: encrypt
    input: credentials.json
    output: credentials.safe
    recipients: 'github:alice github:bob'
```

### Inspect encrypted file

```yaml
- uses: grittygrease/safe-action@v1
  id: info
  with:
    command: info
    input: secrets.safe

- run: echo "${{ steps.info.outputs.stdout }}"
```

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `command` | yes | `encrypt`, `decrypt`, or `info` |
| `input` | no | Input file path |
| `output` | no | Output file path |
| `password` | no | Encryption/decryption password |
| `recipients` | no | Space-separated recipients (key paths, `github:username`) |
| `key` | no | Private key file for decryption |
| `version` | no | SAFE CLI version (default: `latest`) |

## Complete Example: Encrypted Config in Git

Store encrypted configuration in your repository:

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Decrypt production config
        uses: grittygrease/safe-action@v1
        with:
          command: decrypt
          input: config/production.safe
          output: config/production.env
          password: ${{ secrets.CONFIG_PASSWORD }}

      - name: Deploy
        run: ./deploy.sh
        env:
          CONFIG_FILE: config/production.env

      - name: Cleanup
        if: always()
        run: rm -f config/production.env
```

## Setup

To publish this action to `grittygrease/safe-action`:

1. Create a new repo `grittygrease/safe-action`
2. Copy `action.yml` and this README to the repo root
3. Tag `v1`: `git tag v1 && git push --tags`
4. Users reference with `uses: grittygrease/safe-action@v1`
