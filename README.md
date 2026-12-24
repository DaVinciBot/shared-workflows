# Shared Workflows

Reusable GitHub Actions workflows for the DaVinciBot SvelteKit applications.

## Workflows

Application repositories should call reusable workflows by release tag:

```yaml
jobs:
  ci:
    uses: DaVinciBot/shared-workflows/.github/workflows/ci.yml@v8.0.0
```

Every job runs on a GitHub-hosted `ubuntu-latest` runner. Every action is pinned on a full commit SHA, with the tag as a
trailing comment (`uses: actions/checkout@<sha> # v7.0.1`); Dependabot (`github-actions`) bumps both. The tools run
through `docker run` (hadolint, dive, dockle, checkov) stay pinned on an image tag given by an input.

Available workflows:

- `.github/workflows/ci.yml`: shared quality gates, in **one job**: a single checkout and `pnpm install` (store cached
  by `setup-node`), then the commands one after the other. By default `pnpm check`, `pnpm lint`, `pnpm test:unit` and
  `pnpm build`. Every command runs even if an earlier one fails, each in its own collapsible log section, with one line
  per command (result and duration) in the job summary; the job fails if any command failed. Inputs: `pnpm_version`,
  `node_version_file`, `working_directory` (directory the commands run in — dependencies are still installed from the
  repo root so pnpm workspaces link correctly), `commands` (JSON array of `{name, command}` to run only the scripts a
  package defines; overrides the default gates), `install_filter` (a pnpm filter, `...` appended, so a monorepo leg
  installs one package and its workspace dependencies instead of the whole workspace). The `working_directory`/`commands`
  inputs let a monorepo call the workflow once per package (see [DaVinciBot/packages](https://github.com/DaVinciBot/packages)).
- `.github/workflows/container.yml`: build and publish application containers. Nothing is published before the gates
  pass: `hadolint` runs on the Dockerfile, the image is then built with `load` (never `push`) and inspected locally by
  `dive --ci`, `dockle` and Trivy — same path on a pull request and on a branch. Only then, and only when `push` is
  true, a second build publishes to GHCR: every layer is served from the cache of the audited build, so the published
  image is the one that was inspected, and it carries the provenance and SBOM attestations the local build cannot
  export. BuildKit layers live in the GitHub cache (`type=gha`, `mode=max`, one scope per repository shared by every
  branch): the audited build reads and writes it, the publish build reads it. Tags: exactly `sha-<long commit>` and
  `<branch>` per published commit. Inputs:
  - `push`; `ref` and `branch`, to build the commit a `workflow_run` points at (see
    [Publish only when the CI passed](#publish-and-deploy-only-when-the-ci-passed)) — `ref` must be a full SHA, and the
    job refuses to run on `workflow_run` without it rather than tag the default branch's commit;
  - `ignore_paths` (newline-separated globs, default `**/*.md`, `docs/**`, `.github/ISSUE_TEMPLATE/**`, `LICENSE`): on
    a pull request or a branch push that only touches those files, the job still runs and reports success — a required
    check never stays pending — but the build, scans and publication are skipped (`dorny/paths-filter`, git diff
    against the pull request base or `github.event.before`). Empty disables the filter. It is not applied with `ref`:
    a `workflow_run` does not carry the range of the original push, so the image is always built — the CI's own
    `paths-ignore` already keeps a doc-only push from triggering it. The `built` output tells whether the image was
    built;
  - each tool pinned and pointed at its config: `hadolint_version`/`hadolint_config`, `dive_version`/`dive_config`,
    `dockle_version`/`dockle_exit_level`, `trivy_severity`.
- `.github/workflows/deploy.yml`: ask the Watchtower HTTP API of the target host to pull the image tagged for an
  environment (`prod` → `main`, otherwise the environment name, or an explicit `image_tag` such as `sha-<commit>` for a
  rollback), then poll `health_url` until it answers 200.
- `.github/workflows/e2e.yml`: run Playwright end-to-end tests. Browsers are installed with `--with-deps` (the VM is
  thrown away after the job). Inputs: `pnpm_version`, `node_version_file`, `e2e_command`, and `env`: `KEY=value` lines
  exported before the install, the build and the tests. Give it dummy values for every variable the app reads through
  `$env/static/*` or `$env/dynamic/*` and its env validation, otherwise the preview server dies with `MissingEnvError`.
  Never put a secret there: the values are written in the caller's workflow file. Tests that need a real Supabase
  (sign-in, reads and writes) cannot pass against these values: skip them from the caller, for instance by tagging them
  `@supabase` and passing `e2e_command: pnpm test:e2e --grep-invert @supabase`.
- `.github/workflows/security-scan.yml`: run security scans — dependency review (pull requests only), Trivy on the
  filesystem, and `checkov` on the Dockerfile and the workflows. The two Trivy passes of a job share one database,
  cached by the action in the GitHub cache; the gate pass skips the update. Inputs: `fs_gate_severity`,
  `dependency_review_severity`, `checkov_version`, `checkov_config`.
- `.github/workflows/publish-npm.yml`: publish an npm package to GitHub Packages (npm.pkg.github.com). Idempotent, and
  cheaply so: the version in `package_dir/package.json` is checked against the registry right after the checkout, before
  pnpm is even installed, so a push that publishes nothing costs a checkout and one `npm view` instead of a full install
  and build. A `npm view` failure that is not a 404 fails the job rather than being read as "not published yet". Inputs:
  `package_dir`, `build_command` (empty also means no install: `pnpm publish` resolves the `workspace:` protocol from
  the workspace manifests, not from `node_modules`), `install_filter`, `pnpm_version`, `node_version_file`. No npm
  provenance: attestation is npmjs-only.
- `.github/workflows/release-changesets.yml`: open and keep up to date the "Version Packages" PR from the pending
  changesets. It does not publish anything — merging that PR is what triggers `publish-npm.yml` in the calling
  repository. The install skips lifecycle scripts — bumping versions and changelogs needs none. Inputs: `pnpm_version`,
  `node_version_file`, `version_script`, `pr_title`, `commit_message`. The caller must grant `contents: write` and
  `pull-requests: write`, since a reusable workflow can only narrow the caller's token.

Each application repository carries the container tooling configs at its root. They are read from the checkout, so a
repository tunes its own thresholds without touching this repository:

| File             | Tool     | Holds                                                  |
|------------------|----------|--------------------------------------------------------|
| `.hadolint.yaml` | hadolint | failure threshold, ignored rules, trusted registries   |
| `.dive-ci`       | dive     | efficiency, wasted bytes and wasted-percent thresholds |
| `.dockleignore`  | dockle   | waived CIS checkpoints                                 |
| `.checkov.yaml`  | checkov  | frameworks, skipped paths, waived checks               |

## Caller templates

### Publish and deploy only when the CI passed

`Container` is not triggered by the push itself but by the end of the `CI` workflow (`workflow_run`), and only builds,
publishes and deploys when that run succeeded. A red CI therefore never ships an image. Pull requests still build and
scan the image without publishing it, whatever the CI says.

```yaml
name: Container

on:
  pull_request:
    branches: [dev, staging, main]
  workflow_run:
    workflows: [CI]          # the `name:` of the CI workflow, exactly
    types: [completed]
    branches: [dev, staging, main]

concurrency:
  group: ${{ github.workflow }}-${{ github.event.workflow_run.head_branch || github.ref }}
  cancel-in-progress: true

permissions:
  contents: read
  packages: write
  id-token: write

jobs:
  build-and-publish:
    name: Build and Publish
    # On workflow_run: only a successful CI run of a push (never a pull request run,
    # whose code may come from a fork).
    if: >-
      github.event_name == 'pull_request' ||
      (github.event.workflow_run.conclusion == 'success' && github.event.workflow_run.event == 'push')
    uses: DaVinciBot/shared-workflows/.github/workflows/container.yml@v8.0.0
    with:
      push: ${{ github.event_name == 'workflow_run' }}
      ref: ${{ github.event.workflow_run.head_sha }}
      branch: ${{ github.event.workflow_run.head_branch }}
    secrets: inherit

  deploy-dev:
    name: Deploy Dev
    if: github.event_name == 'workflow_run' && github.event.workflow_run.head_branch == 'dev'
    needs: build-and-publish
    uses: DaVinciBot/shared-workflows/.github/workflows/deploy.yml@v8.0.0
    with:
      environment: dev
      health_url: https://<app>.dev.davincibot.fr/health
    secrets: inherit
```

Things to know about `workflow_run`:

- GitHub only fires it from the copy of the workflow on the **default branch**, and runs that copy: a change to
  `Container` takes effect once merged into the default branch.
- The run happens in the context of the default branch (`github.sha`, `github.ref`). That is why the commit and the
  branch are passed explicitly through `ref` and `branch`; the tags stay `sha-<commit of the CI run>` and `<branch of
  the CI run>`. It also means the BuildKit cache it writes belongs to the default branch, which every branch and pull
  request can read.
- A push skipped by the CI's `paths-ignore` runs no CI, hence no `Container`: no image is rebuilt for it.
- The manual `Deploy` workflow (`workflow_dispatch`, staging and prod, optional `image_tag` for a rollback) is unchanged.

### Security scan

Run it where it brings something: on pull requests (dependency review), on `main`, and weekly for new CVEs.

```yaml
on:
  pull_request:
    branches: [dev, staging, main]
  push:
    branches: [main]
  schedule:
    - cron: '20 4 * * 1'
  workflow_dispatch:
```

### E2E

```yaml
jobs:
  e2e:
    uses: DaVinciBot/shared-workflows/.github/workflows/e2e.yml@v8.0.0
    secrets: inherit
    with:
      env: |
        PUBLIC_SUPABASE_URL=https://example.supabase.co
        PUBLIC_SUPABASE_ANON_KEY=dummy
```

## Migrating from v7

v8.0.0 runs every job on GitHub-hosted runners, with GitHub's caches, and changes some inputs. In each caller:

1. Bump every `DaVinciBot/shared-workflows/...@v7.x.y` to `@v8.0.0`.
2. Remove the inputs that no longer exist — a caller still passing one fails at startup:
   `runner` (every workflow), `pnpm_store_dir` (`ci`, `e2e`, `publish-npm`, `release-changesets`), `buildx_cache_dir`
   and `trivy_cache_dir` (`container`), `trivy_cache_dir` (`security-scan`), `playwright_install_deps` (`e2e`, the
   system libraries are now always installed).
3. Point any `runs-on` that still targets the former organisation runner at `ubuntu-latest`, and drop its label from
   `.github/actionlint.yaml` (delete the file if that was all it held).
4. `ci.yml` now runs one job named `Quality gates` instead of one job per gate (`Typecheck`, `Lint`, `Unit Tests`,
   `Build`): update the required status checks of the branch rules accordingly.
5. Switch `Container` (and its `deploy-dev` job) to the [`workflow_run` template](#publish-and-deploy-only-when-the-ci-passed),
   and drop its `push: tags` trigger: a tag push only re-tagged the `sha-<commit>` image already built from the branch.
6. Set the security scan triggers to the [recommended ones](#security-scan).
7. Pass dummy values to `e2e.yml` through `env`, and skip the tests that need a real Supabase.
8. `container.yml` no longer asks for `security-events: write` (it never uploaded SARIF); the caller may drop it.

## Required setup

- Allow application repositories to use reusable workflows from `DaVinciBot/shared-workflows`.
- Create and maintain version tags such as `v8.0.0` after changes are reviewed.
- Grant GitHub Actions `packages: write` for workflows that publish to GHCR.
- Grant GitHub Actions `id-token: write` for workflows that create keyless Cosign signatures.
- Configure deployment environments `dev`, `staging`, and `prod` in application repositories, with a required reviewer
  on `prod`.
- Configure the secrets `WATCHTOWER_URL` and `WATCHTOWER_TOKEN` read by `deploy.yml` (per repository or per
  environment, depending on the host that runs the environment).
- Configure the organization secret `PACKAGES_READ_TOKEN` (PAT with `read:packages` from a bot account): used by
  `ci.yml`/`e2e.yml` installs and mounted as a Docker build secret by `container.yml` so builds can install the private
  `@davincibot/*` packages from GitHub Packages. `container.yml` treats it as required.
- The GitHub cache is limited to 10 GB per repository; the BuildKit cache (`mode=max`) is the biggest user. GitHub
  evicts the least recently used entries past that limit.

## Packages

The shared npm packages live in [DaVinciBot/packages](https://github.com/DaVinciBot/packages):
`@davincibot/config`, `@davincibot/lib` and `@davincibot/components`, published to GitHub Packages (private) via
`publish-npm.yml`. `@davincibot/database-types` is published the same way
from [DaVinciBot/Supabased](https://github.com/DaVinciBot/Supabased).

The first-generation packages (`@davincibot/eslint-config`,
`@davincibot/prettier-config`, `@davincibot/tsconfig`, on public npmjs) are frozen and deprecated in favour of
`@davincibot/config` v2+.
