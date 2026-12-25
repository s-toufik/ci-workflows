# ci-workflows

The GitHub Actions workflows every homelab repository calls, and their shared Renovate preset. A repository keeps a short `ci.yml` that calls them at `@v1`, so a change to how projects are checked, released or deployed is made once, here.

- [Using ci-workflows](#using-ci-workflows): the workflows, how a repository calls them, what a tag publishes.
- [Working on ci-workflows](#working-on-ci-workflows): layout, change a workflow, release it.

## Using ci-workflows

### What a tag does

```text
 push or pull request ──► python.yml / node.yml ──► format, lint, import contracts, types, tests; build the image
                                                    (nothing is published)

 tag vX.Y.Z-snapshot.N on develop ─┐
 tag vX.Y.Z on main ───────────────┴─► version.yml: channel, version ──► release.yml
                                                                         │
                     image ghcr.io/<owner>/<repo>:<version> ◄── build, Trivy scan, SBOM, provenance, cosign
                     chart oci://ghcr.io/<owner>/charts/<repo>:<version> ◄── kube-charts' app chart + devops/helm/values.yml
                                                                         │
                     release only ──► gh workflow run promote.yml in homelab-infra (app, version) ──► Argo CD deploys it

 a Python library: version.yml ──► python-library.yml: uv build (X.Y.Z.devN for a snapshot) ──► the caller publishes
```

| Tag | On | Channel | Publishes | Deploys |
|---|---|---|---|---|
| `vX.Y.Z` | a commit of `main` | `release` | image and chart `X.Y.Z` | yes, through homelab-infra's promote workflow |
| `vX.Y.Z-snapshot.N` | a commit of `develop` | `snapshot` | image and chart `X.Y.Z-snapshot.N` | no; `make deploy` in homelab-infra can |
| anything else, or on the other branch | | | nothing: the version job fails | |

### The workflows

| Workflow | Called by | Does | Inputs |
|---|---|---|---|
| `python.yml` | Python apps and libraries, on every push and pull request | `uv sync --frozen --all-extras`, `ruff format --check`, `ruff check`, `lint-imports .importlinter` when the file exists, `ty check`, `pytest`; builds the image without pushing it | `dockerfile` (default `devops/docker/Dockerfile`; empty for a library) |
| `node.yml` | TypeScript apps | `npm ci`, `format:check`, `lint`, `typecheck`, `test:ci` (Node from `.nvmrc`); builds the image | `dockerfile` |
| `version.yml` | `release.yml`, `python-library.yml` | reads the tag, checks it is on its branch, gives `channel`, `version`, `base` and `snapshot` | none |
| `release.yml` | apps, on a tag | the image (built, scanned for fixable high and critical vulnerabilities, published with SBOM and provenance, signed), the chart built on the app chart (linted, rendered, published, signed), and for a release the deployment request | `app-chart-version` (required), `chart`, `values-file` (default `devops/helm/values.yml`), `dockerfile`, `deploy-repository` (default `homelab-infra`); secrets `RELEASE_APP_CLIENT_ID`, `RELEASE_APP_PRIVATE_KEY` |
| `python-library.yml` | Python libraries, on a tag | builds the package (a snapshot as `X.Y.Z.devN`) and uploads it as the `dist` artifact; gives `channel` | none |
| `check.yml` | this repository | `actionlint` on every workflow; on a `vX.Y.Z` tag of `main`, moves the major tag `vX` to it | |

### Call them from a repository

An app:

```yaml
name: CI

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop, main]
    tags: ["v*"]

permissions:
  contents: read

jobs:
  check:
    uses: s-toufik/ci-workflows/.github/workflows/python.yml@v1

  release:
    needs: check
    if: github.ref_type == 'tag'
    uses: s-toufik/ci-workflows/.github/workflows/release.yml@v1
    permissions:
      contents: read
      packages: write
      id-token: write
    with:
      app-chart-version: 1.0.1
    secrets:
      RELEASE_APP_CLIENT_ID: ${{ secrets.RELEASE_APP_CLIENT_ID }}
      RELEASE_APP_PRIVATE_KEY: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
```

- A TypeScript app calls `node.yml` instead of `python.yml`.
- A library calls `python.yml` with `dockerfile: ""`, then `python-library.yml` on a tag, and publishes the `dist` artifact itself with PyPI trusted publishing (the `pypi` and `testpypi` environments), as pycraftcore does.
- `RELEASE_APP_CLIENT_ID` and `RELEASE_APP_PRIVATE_KEY` are a GitHub App's, allowed to run workflows in `deploy-repository`. The App's token lives only for the job.
- The chart is named after the repository unless `chart` says otherwise; homelab-infra's apps registry must use the same name.

### Renovate

A repository's `renovate.json` extends the preset:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>s-toufik/ci-workflows//renovate/default"]
}
```

The preset opens pull requests on `develop` before 6 am on Mondays, waits 3 days after a release (vulnerability fixes at once), pins actions to digests, merges minor and patch updates of actions and dev dependencies by itself, and also follows `app-chart-version` and the `TRIVY`, `HELM`, `KUBECONFORM` and `ACTIONLINT` versions in workflows.

## Working on ci-workflows

### Layout

```text
.github/workflows/   the shared workflows, and check.yml for this repository
renovate/default.json  the Renovate preset
renovate.json          this repository's own Renovate settings
```

### Change a workflow

1. Change it on a branch from `develop`. Pin every action to a full commit digest with its version as a trailing tag comment, and give every job the least `permissions` it needs.
2. Pass untrusted values (inputs, refs, names) through `env:` and quote them in `run:`, never inline `${{ }}` in a script.
3. Merge to `develop`, then to `main`: `check.yml` runs `actionlint` on both.
4. A change that breaks callers is a new major tag (`v2`), and callers move to it one by one.

### Release

Tag `main`; `check.yml` moves `v1` to the new release, so every caller gets it at its next run:

```bash
git fetch origin && git tag v1.0.4 origin/main && git push origin v1.0.4
```
