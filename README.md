# Subtle Group shared workflows and community files

This repository provides default community files and reusable GitHub Actions workflows for the Subtle-Group organization.

## Adopt shared Node CI

Create `.github/workflows/shared-ci.yml` in the adopting repository:

```yaml
on: [pull_request, workflow_dispatch]
jobs:
  ci:
    uses: Subtle-Group/.github/.github/workflows/reusable-node-ci.yml@main
    with: { node-version: '22', working-directory: '.' }
```

The workflow installs dependencies with `npm ci` and the npm cache, then runs the `lint`, `typecheck`, `test`, and `build` scripts that exist in `package.json`. Set any of `lint`, `typecheck`, `test`, or `build` to `false` to skip that step. A lockfile is required by default; for a repository without one, set `require-lockfile: false`. A nested `working-directory` without its own lockfile only uses the root `package-lock.json` when it is a root npm workspace.

## Adopt shared security checks

```yaml
on: [pull_request, workflow_dispatch]
jobs:
  security:
    uses: Subtle-Group/.github/.github/workflows/reusable-security-check.yml@main
    with: { fail-on-findings: true }
```

This checks tracked files for environment files, credential files, and common secret patterns without printing matched values. It also runs `npm audit` for npm lockfiles and `pip-audit` for Python requirements files. Requirements are never installed or built: exact pins are audited as written, ranges and unpinned names are resolved to the newest matching release from PyPI metadata, local paths are skipped with a warning, and direct URL/VCS requirements are reported as audit errors. Set `fail-on-findings: false` to report warnings while adopting the check. It complements GitHub secret scanning and CodeQL.

Both workflows use read-only repository permissions and do not deploy anything. Callers that define their own permissions should grant `contents: read`.

## Pull request checklist

The default checklist is [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md). Organization repositories inherit it from this repository's default branch unless they define their own pull request template. Repository-specific templates remain unchanged.

## Deployment

These workflows verify changes only. Add preview or production deployment jobs separately, using GitHub Environments and the repository's existing approval rules.

