# Shared Workflows

Shared GitHub Actions workflows for my repos.

The whole repo is versioned with simple ascending tags: `v1`, `v2`, `v3`, …

1. Changes go through a pull request to `main`.
2. When a merge changes anything in `.github/workflows/`, the **Release** workflow creates the next tag and a GitHub release with auto-generated notes. Merges that only change other files, like this README, don't create a version.
3. Tags never change once created, so a repo using `@v3` keeps getting exactly that version until it's updated.

To move a repo to a newer version, change `@vN` in its workflow. Dependabot can be used to open those pull requests for you. Put this in the other repo, at .github/dependabot.yml:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

Check the [releases](../../releases) for what changed between versions before updating.

### Contents

- [Docker Publish](#docker-publish)

## Docker Publish

Builds a Docker image and publishes it to GHCR as `ghcr.io/<owner>/<image>:latest`.
Optionally triggers a deploy through the receiver afterwards.

| Event | Builds | Publishes | Deploys |
|-------|--------|-----------|---------|
| Pull request to `main` | Yes | No | No |
| Push to `main` | Yes | Yes | If `deploy: true` |

### Usage

```yaml
name: Build and publish
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  image:
    uses: hannah-personal/shared-workflows/.github/workflows/docker-publish.yml@v1
    with:
      image: my-app
      deploy: true
    secrets:
      DEPLOY_URL: ${{ secrets.DEPLOY_URL }}
      DEPLOY_SECRET: ${{ secrets.DEPLOY_SECRET }}
```

For a build-only repo, leave out `deploy` and `secrets`.

### Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `image` | Yes | Image name, published as `ghcr.io/<owner>/<image>` (lowercased) |
| `deploy` | No | Call the receiver after publishing (default `false`) |

### Secrets

Only needed when `deploy: true`. Set them in the calling repo under
**Settings → Secrets and variables → Actions**.

| Secret | Description |
|--------|-------------|
| `DEPLOY_URL` | Receiver endpoint, e.g. `https://deploy.example.com/hook` |
| `DEPLOY_SECRET` | Shared secret, the same value as the receiver's `WEBHOOK_SECRET` |

### Notes

- The caller must grant `packages: write`. A shared workflow can't have more permissions than its caller gives it.
- The deploy request is signed with `DEPLOY_SECRET` and includes a timestamp. The receiver rejects bad signatures and anything older than 5 minutes.
- Branch rulesets show this check as `image / publish`.

## Development

`main` is protected, and version tags (`v*`) can't be changed or deleted. All changes go through a pull request.