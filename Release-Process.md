This page covers how a change on `main` becomes a tagged release and a published Docker image. The process is the same as qbt-rules', with two fixes to its changelog step.

### Versioning Scheme

The version lives in exactly two places, and they must always agree: `src/trackie/__version__.py` and `pyproject.toml`. CI's version check fails if they don't. Versions follow semantic versioning (`X.Y.Z`); release tags follow PEP 440 (`vX.Y.Z`, with optional `aN`/`bN`/`rcN` suffixes for pre-releases).

### Branches

- Feature work goes on `dev/<name>` branches. Each push runs CI and publishes `ghcr.io/andronics/trackie:dev-<name>` and `dev-<name>-<sha>`, so a change can be tried before it's merged. These images are deleted after 7 days.
- `main` only receives merges. Each push to `main` publishes `edge`.

### Bumping the Version

Use the script rather than editing files by hand:

```bash
./scripts/bump-version.sh patch   # X.Y.Z -> X.Y.(Z+1)
./scripts/bump-version.sh minor   # X.Y.Z -> X.(Y+1).0
./scripts/bump-version.sh major   # X.Y.Z -> (X+1).0.0
```

It updates both version files, commits (`chore: Bump version to X.Y.Z`) and creates an annotated tag `vX.Y.Z`, but pushes nothing. Review, then push:

```bash
git log -1
git tag -n vX.Y.Z
git push && git push --tags
```

### What Happens on Tag Push

1. **`release.yml`** checks that both version files match the tag (so a hand-made tag without a bump fails here), smoke-tests the imports, groups the commits since the previous tag by Conventional Commit prefix (`feat`/`fix`/`refactor`/`chore`) into release notes, adds them to `CHANGELOG.md` on `main`, and publishes a GitHub Release. Tags containing `a`, `b` or `rc` are marked as pre-releases.
2. **`docker-build.yml`** builds the image, starts it and checks that `/health` and `/snapshot` answer, then pushes it with the tags below.

**`CHANGELOG.md` is written by CI.** Never add a version entry by hand. The release step skips a version that already has an entry (rather than duplicating it, as qbt-rules once did) and handles the very first release, when the file has no entries yet.

### Docker Tag Reference

| Tag | Meaning | Stability |
|-----|---------|-----------|
| `1.2.3` | Exact version | Immutable: pin long-running deployments to this |
| `1.2` | Latest patch within this minor version | Moves on every `1.2.x` release |
| `1` | Latest within this major version | Moves on every `1.x.x` release |
| `latest` | Most recent tagged release | Moves on every release |
| `edge` | Most recent build of `main` | Moves on every merge; may be ahead of any release |
| `dev-<branch>` | Most recent build of a `dev/<branch>` branch | For testing only; deleted after 7 days |

Images are built for `linux/amd64` only.

### Other Workflows

| Workflow | Runs | Does |
|----------|------|------|
| `ci.yml` | Pushes to `main` and `dev/**`, PRs, manually | Personal-data check, then ruff, black, mypy and pytest on 3.11-3.13, and version consistency |
| `docker-cleanup.yml` | Daily | Deletes `dev-*` image tags older than 7 days |
| Dependabot | Weekly | Updates for GitHub Actions, pip packages and the base image (patch versions only for Python, so the image stays within the CI test matrix) |
