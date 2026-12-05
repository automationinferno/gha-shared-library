# GHA Shared Library — agent instructions

Shared GitHub Actions building blocks for the `automationinferno` org: reusable workflows (`.github/workflows/reusable-*.yml`) plus two composite actions (`actions/`). The `README.md` architecture doc is the canonical explanation (Jenkins `vars/` mapping, caller permissions, SHA/versioning rules); this file is the working checklist.

## Core rules

- Work on a branch off `main`; never commit directly to `main`.
- This repo is a published library: consumer repos pin it (`@v1` moving tag or a full SHA). A breaking change to a reusable workflow or action input/output is a major-version event — do not rename inputs or drop outputs for a minor change.
- Keep root `permissions: {}` and give each reusable workflow's job only the permissions it needs. Callers must re-grant permissions on the calling job; a caller with `permissions: {}` and no job-level grant fails at `startup_failure` — document any new permission requirement in the README in the same PR.
- Pin third-party actions to SHAs where the repo already does (`actions/setup-node-env` pins `actions/setup-node` to a SHA with a `# vX.Y.Z` comment). Keep `action.yml` inputs/outputs described; they are the consumer contract.
- Keep this repo public. Private/internal shared workflows need PATs or a GitHub App for consumers; the org pattern assumes public visibility on Free/Team.
- Do not add consumer-specific logic (app names, paths, registry URLs) to shared workflows. Parameterize via inputs; see `reusable-helm-gitops-bump` (`yq` key path, `GITOPS_TOKEN`) and `reusable-docker-build-push` (`REGISTRY_USERNAME`/`REGISTRY_PASSWORD` when pushing) for the pattern.
- Do not commit secrets. Secrets are referenced (`GITOPS_TOKEN`, `REGISTRY_USERNAME`, `REGISTRY_PASSWORD`), never stored.
- Keep durable project guidance in this `AGENTS.md`; do not add project-level custom agent definitions.

## Layout

- `.github/workflows/reusable-node-ci.yml`: Node CI (lint → test → build), `timeout-minutes: 15`.
- `.github/workflows/reusable-docker-build-push.yml`: Buildx build/push, QEMU optional, GHA cache, digest output.
- `.github/workflows/reusable-helm-gitops-bump.yml`: updates a validated dotted Helm `values.yaml` key (default `.image.tag`) via `yq` and pushes if changed.
- `.github/workflows/reusable-release-drafter.yml`: drafts release notes using the org default config in `automationinferno/.github`.
- `.github/workflows/reusable-release-publish.yml`: release-publication hooks on published releases.
- `actions/setup-node-env/action.yml`: composite action standardizing Node setup (version/file, npm cache, `npm ci` with `npm install` fallback).
- `actions/build-summary/action.yml`: composite action writing summary tables to `$GITHUB_STEP_SUMMARY`.
- `.github/dependabot.yml`, `.github/release-drafter.yml`: Dependabot and release-drafter config for this repo.
- `README.md`: architecture doc and consumer example (`automationinferno/poc-node-app` `.github/workflows/ci.yml` is the real caller to copy for new consumers).

## Validating a change

There is no local test command. Validate by:

1. Reading the full reusable workflow/action end-to-end (permissions, timeouts, inputs/outputs, SHAs).
2. Checking every input/output named in the README example still exists.
3. Running the workflow on a consumer repo (for example `poc-node-app`) or via `workflow_dispatch` where available, rather than assuming YAML validity.

## Pull requests

- Branch from `main`, push the branch, then open a PR against `main`.
- Title the PR as the eventual squash commit: Conventional Commits, imperative, ≤72 chars, for example `docs: add AGENTS.md for gha-shared-library`.
- Body: `## Summary` (1–2 sentences) + `## Changes` (concrete bullets).
- Never merge without an explicit merge instruction naming the PR. Opening the PR is the end state.
