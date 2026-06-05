# DRWN Validate Action

Reusable GitHub Action for validating Darwinian Harness cards and catalogs with the `drwn` CLI.

## Catalog Validation

```yaml
name: Validate Catalog

on:
  pull_request:
    paths:
      - catalog.json
  push:
    branches: [main]
    paths:
      - catalog.json

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: curation-labs/drwn-validate-action@v1
        with:
          mode: catalog
          path: catalog.json
          drwn-version: <published-darwinian-harness-version>
```

Use deep validation only for scheduled checks or other jobs where network fan-out to card repos is acceptable:

```yaml
- uses: curation-labs/drwn-validate-action@v1
  with:
    mode: catalog
    path: catalog.json
    drwn-version: <published-darwinian-harness-version>
    deep: "true"
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Card Validation

```yaml
name: Validate Card

on:
  pull_request:
    paths:
      - card.json
      - skills/**
  push:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: curation-labs/drwn-validate-action@v1
        with:
          mode: card
          path: .
          drwn-version: <published-darwinian-harness-version>
```

## Inputs

| Input | Required | Default | Description |
|---|---:|---|---|
| `mode` | yes | | `card` or `catalog`. |
| `path` | no | `.` | Card directory or `catalog.json` path. |
| `drwn-version` | yes | | Exact `darwinian-harness` package version to install. |
| `package-name` | no | `darwinian-harness` | Package that provides the `drwn` executable. |
| `deep` | no | `false` | Catalog mode only; set to `true` to resolve each card repo. |
| `github-token` | no | | Optional token for deep validation. |

## Release Process

Do not tag `v1` until all of these are true:

1. A `darwinian-harness` package version containing `drwn catalog validate` has been published.
2. `.github/workflows/test-self.yml` passes against that exact package version.
3. The catalog repo workflow has been tested against a deliberately valid and invalid `catalog.json`.

After that, tag the validated commit:

```bash
git tag v1
git push origin v1
```
