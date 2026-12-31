# renovate-config

Shared Renovate presets for Enormora repositories.

## Usage

Use the base preset and one automerge preset.

Merge queue repositories:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>enormora/renovate-config#2.0.0",
    "github>enormora/renovate-config:github-merge-queue#2.0.0"
  ]
}
```

Repositories without a merge queue:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>enormora/renovate-config#2.0.0",
    "github>enormora/renovate-config:renovate-automerge#2.0.0"
  ]
}
```

Node.js 22 support:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>enormora/renovate-config#2.0.0",
    "github>enormora/renovate-config:renovate-automerge#2.0.0",
    "github>enormora/renovate-config:node22#2.0.0"
  ]
}
```

Local project settings stay local:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>enormora/renovate-config#2.0.0",
    "github>enormora/renovate-config:github-merge-queue#2.0.0"
  ],
  "ignorePaths": [
    "**/node_modules/**",
    "**/integration-tests/**"
  ]
}
```

Pinned preset versions use Git tags. Renovate updates pinned preset versions when a newer tag exists.

Do not use commit SHAs here. Renovate can resolve them as Git refs, but it updates preset pins through the Git tags datasource.

This repository also has its own `renovate.json`. The self extends use `local>` and stay unpinned. `renovate-config.managerFilePatterns` makes Renovate scan these preset files. That lets Renovate update tool constraints such as `constraints.npm` in preset files, plus GitHub Action digests in workflows.

Dependency updates target the latest release instead of opening separate PRs for intermediate minor versions. Package groups combine major and non-major updates. The three-day release age still applies.

Lock file maintenance keeps the three-day release age setting but disables its `renovate/stability-days` status check. Renovate cannot determine a release timestamp for the maintenance operation; Renovate passes the age cutoff to npm during lock file generation.

`npmInstallTwice` runs every npm lock file update twice. Renovate removes packages that pin the old version of an updated dependency from the lock file, and a single `npm install` can restore them without their nested dependencies. `npm ci` then fails.

## Presets

- `default.json`: base policy, labels, commit message prefix, release age, PR automerge, lock file maintenance, npm lock file repair, GitHub Action digest pinning, package grouping.
- `github-merge-queue.json`: GitHub performs automerges through its merge queue. Renovate rebases only when conflicted.
- `renovate-automerge.json`: Renovate performs automerges during its own runs.
- `node22.json`: pins the npm tool constraint below npm 11 for Node.js 22 projects.
