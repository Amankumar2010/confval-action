# confval-action

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A reusable GitHub Action that runs [**confval**](https://github.com/Amankumar2010/confval)
to validate YAML / JSON configuration files against custom Go rules — so bad
config fails CI instead of reaching production.

## Quick start

The recommended pattern: define your rules in a small Go file in your repo and
point the action at it.

```yaml
# .github/workflows/validate-config.yml
name: Validate config

on:
  pull_request:
    paths: ['config/**']
  push:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Amankumar2010/confval-action@v1
        with:
          files: 'config/*.yaml'
          validator: ./cmd/validate-config
```

Your `cmd/validate-config/main.go` defines the rules — see the
[confval README](https://github.com/Amankumar2010/confval#using-it-in-cicd)
for a 15-line template.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `files` | yes | — | Space-separated config files/globs to validate. |
| `validator` | no | _(empty)_ | Path to a Go package in your repo that defines your rules. When set, it's run as the validator. |
| `version` | no | `v0.1.0` | confval CLI version used when `validator` is omitted. Pin a tag for reproducibility. |
| `go-version` | no | `1.24` | Go toolchain to install. |

## Exit behavior

Mirrors the confval CLI: `0` all files valid, `1` one or more invalid (job
fails), `2` usage/load error.

Pair the job with a **branch protection rule** requiring it to pass before
merging into `main`, and bad config physically can't reach production.

## Using the bundled CLI (no custom rules)

If your configs happen to match confval's default `service.*` schema, you can
skip the `validator` input:

```yaml
- uses: Amankumar2010/confval-action@v1
  with:
    files: 'config/*.yaml'
```

Most projects will want their own rules — see the
[library docs](https://pkg.go.dev/github.com/Amankumar2010/confval) for the
full rule set.

## Versioning

- `@v1` — major-version tag, tracks the latest `v1.x.y` (recommended).
- `@v1.0.0` — pinned to an exact release.

## License

[MIT](LICENSE)
