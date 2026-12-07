# Vaultic GitHub Actions

Composite GitHub Actions for [Vaultic](https://vaultic.dev). They sign in to Vaultic with the
job's GitHub OIDC token (workload identity): no Vaultic token is stored in the repository.

Pin them by commit SHA:

```yaml
- uses: vaultic-dev/actions/github-app-token@<commit sha> # v1.0.0
```

| Action | What it does |
|---|---|
| `github-app-token` | Reads a GitHub App's client ID and private key from Vaultic and returns an installation token limited to the repositories given, plus the App bot's git name and email |

## github-app-token

A workflow that pushes to another repository, for example a GitOps repository, with a
short-lived token of a GitHub App whose credentials live in Vaultic:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # GitHub OIDC token for Vaultic
    steps:
      - id: bot
        uses: vaultic-dev/actions/github-app-token@<commit sha> # v1.0.0
        with:
          provider: acme-github
          workspace: acme
          project: release-bot
          repositories: gitops

      - run: gh pr list --repo acme/gitops
        env:
          GH_TOKEN: ${{ steps.bot.outputs.token }}
```

| Input | Default | |
|---|---|---|
| `provider` | | workload-identity provider slug |
| `workspace`, `project` | | where the App's credentials are stored |
| `environment` | `main` | |
| `client-id-key`, `private-key-key` | `GH_APP_CLIENT_ID`, `GH_APP_PRIVATE_KEY` | secret names |
| `owner` | the calling repository's owner | owner of `repositories` |
| `repositories` | | repositories the token may use, names without owner |
| `cli-version` | `0.1.12` | `@vaultic-dev/cli` version |

| Output | |
|---|---|
| `token` | installation token, expires after an hour |
| `name`, `email` | git author name and email of the App's bot user |

The private key is masked in the job log.

### One-time setup

1. **GitHub App** installed on the repositories the token is for, with the permissions the job
   needs. Its client ID and private key go in Vaultic as `GH_APP_CLIENT_ID` and
   `GH_APP_PRIVATE_KEY` (workspace `acme`, project `release-bot`, environment `main` in the
   example).
2. **Vaultic**: a GitHub Actions workload-identity provider (`acme-github`, audience `vaultic`)
   with a read trust rule for the calling repository, for example `repository == acme/shop` and
   `ref == refs/heads/main`.

## License

[MIT](LICENSE)
