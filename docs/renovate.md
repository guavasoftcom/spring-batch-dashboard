# Dependency updates with Renovate

[Renovate](https://docs.renovatebot.com) keeps this repo's dependencies current. It runs
self-hosted from GitHub Actions and opens grouped PRs that go through the normal
[PR Checks](../.github/workflows/pull-request.yml) workflow before anyone merges them.

| File | Purpose |
|---|---|
| [`renovate.json`](../renovate.json) | What Renovate updates, how PRs are grouped, when they open |
| [`.github/workflows/renovate.yml`](../.github/workflows/renovate.yml) | When Renovate runs and with which credentials; validates config changes on PRs |

## What gets updated

| Dependency | Where | Renovate manager |
|---|---|---|
| Spring Boot parent, springdoc, MapStruct, JaCoCo, Checkstyle, other Maven deps and plugins | `backend/pom.xml` | `maven` |
| Maven wrapper and Maven distribution | `backend/.mvn/wrapper/maven-wrapper.properties` | `maven-wrapper` |
| npm dependencies, Yarn (`packageManager`), `engines.node`, `resolutions` | `frontend/package.json`, `frontend/yarn.lock` | `npm` |
| Node version | `frontend/.nvmrc` | `nvm` |
| Node / JDK version used in CI | `.github/actions/setup-node/action.yml`, `.github/actions/setup-java/action.yml` | `github-actions` (reads `node-version` / `java-version`) |
| Runtime base image, Dockerfile syntax | `Dockerfile` | `dockerfile` |
| Local database images | `backend/compose.yaml` | `docker-compose` |
| Testcontainers database images | `backend/src/test/java/**/*.java` (`DockerImageName.parse("…")`) | custom regex |
| GitHub Actions (workflows and composite actions) | `.github/workflows/*.yml`, `.github/actions/*/action.yml` | `github-actions` |
| gitleaks pre-commit hook | `.pre-commit-config.yaml` | `pre-commit` |

Tracked only for digest pinning, not version bumps: `jwgmeligmeyling/checkstyle-github-action`
and `PavanMudigonda/jacoco-reporter`. Their tags have two parts (`v1.2`, `v5.1`), which
Renovate's action versioning can't compare, so bump them by hand (`jacoco-reporter` has
`v5.2.1`).

Not tracked: `<java.version>` in `backend/pom.xml`. Renovate's JDK lookup would rewrite
`25` to a full build string such as `25.0.5+…`, so when a JDK major bump is approved, update
`pom.xml` by hand together with the Dockerfile and `setup-java` PR. Also not tracked:
`deploy/aks/deployment.yaml`, which points at this project's own image by
`:latest`. Images tagged `latest` can't be updated either; pin a version tag if you want Renovate to
manage one. Postgres is pinned to 18 in both `compose.yaml` and the Testcontainers config.

## When PRs open

- **Version updates** open **Monday before 06:00 UTC**, and only for releases at least
  **3 days old**, which gives time for broken or malicious releases to be pulled.
- **Security fixes** (from the repo's GitHub Dependabot alerts) open **at any time**, skip the
  3-day wait, and carry the `security` label.
- **`yarn.lock` maintenance** runs on the **1st of each month** to refresh indirect
  dependencies that `package.json` doesn't pin.
- At most **10** Renovate PRs are open at once.

The workflow runs every 6 hours. Runs between Mondays don't open new version PRs; they
rebase open ones, act on Dependency Dashboard checkboxes, and raise security PRs.

## How PRs are grouped

| Group | Contents |
|---|---|
| `spring-boot` | `org.springframework.boot:*` and `org.springdoc:*` (they must move together) |
| `maven minor/patch` | Other Maven minor and patch bumps |
| `maven wrapper` | Wrapper and Maven distribution |
| `mui` | `@mui/*`, `@emotion/*` |
| `lint` | ESLint, `@eslint/*`, `eslint-*`, `typescript-eslint` |
| `testing` | Vitest, `@vitest/*`, jsdom, `@testing-library/*` |
| `npm minor/patch` | Other npm minor and patch bumps |
| `github-actions` | All action updates |

A dependency goes into the first group it matches. Major bumps that match no group get a PR
of their own so breaking changes can be reviewed one at a time. When the same image is used
in more than one file (for example `mysql:8` in both `compose.yaml` and the Testcontainers
config), every file is updated in the same PR.

GitHub Actions are pinned to a commit hash with the version tag kept in a comment
(`uses: actions/checkout@<sha> # v4.2.2`). Renovate updates both.

## Updates that need approval

These never open a PR on their own. They appear on the **Dependency Dashboard** issue, and
ticking the box next to one opens its PR on the next run.

- **JDK major** versions (`Dockerfile`, setup-java; update `pom.xml` by hand)
- **Database engine major** versions (Postgres, MySQL, Oracle Free, SQL Server)

**Node** is held on 24.x (`.nvmrc`, `engines.node` and setup-node all say 24), so Renovate
only proposes 24.x releases. To move to a newer major, change the "Stay on Node 24.x" rule's
`allowedVersions` in `renovate.json` and bump those three places together.

JDK proposals are limited to LTS releases (21, 25, 29, 33). Renovate still reads the
Dockerfile's `eclipse-temurin` tag, so non-LTS images such as `26-jre` are ignored.

**TypeScript 7** is turned off completely until `typescript-eslint`, Vite and Vitest support
it. Remove that rule from `renovate.json` when they do.

## Dependency Dashboard

Renovate keeps one GitHub issue called **Dependency Dashboard** up to date. It lists:

- updates waiting for approval
- updates waiting for their schedule or the 3-day age limit
- open and recently closed Renovate PRs
- every dependency Renovate found, grouped by manager

Tick a checkbox there to force a PR, retry a closed one, or rebase an open one.

## One-time setup

Renovate uses a GitHub App token, not `GITHUB_TOKEN`. PRs opened with `GITHUB_TOKEN` don't
trigger other workflows, so PR Checks would never run on them, and `GITHUB_TOKEN` can't edit
files under `.github/workflows/`.

1. Create a GitHub App (Settings → Developer settings → GitHub Apps) with these
   **repository permissions**:
   - Contents, Pull requests, Issues, Workflows, Checks, Commit statuses: **Read and write**
   - Dependabot alerts, Metadata: **Read-only**
2. Install the App on this repo.
3. Add these repo secrets (Settings → Secrets and variables → Actions):
   - `RENOVATE_APP_ID`: the App ID
   - `RENOVATE_APP_PRIVATE_KEY`: a private key generated for the App
4. Leave **Dependabot alerts** on (Settings → Code security). Renovate reads them to
   raise security PRs, and the `/resolve-dependabot-vulnerabilities` skills use them too.
   **Dependabot security updates** and **version updates** can stay off; Renovate does
   both jobs.

## Running Renovate by hand

Actions → **Renovate** → **Run workflow**. Two inputs:

- **Dry run**: Renovate finds dependencies and looks up versions but creates no branches,
  PRs or issues. Use it after changing `renovate.json`.
- **Log level**: `debug` prints every dependency each manager found, with the update it
  would make. This is the quickest way to see why something is or isn't being updated.

## Changing the config

Edit [`renovate.json`](../renovate.json). The
[configuration options reference](https://docs.renovatebot.com/configuration-options/)
documents every option.

Check the file locally before pushing (Node 24, run from the repo root):

```bash
npx --yes --package renovate@latest -- renovate-config-validator --strict
```

Don't pass `renovate.json` as an argument: with a file argument the validator checks it as
a *global* config, which accepts different options. The same check runs in CI on any PR
that touches `renovate.json` or the Renovate workflow.

Config choices that came from testing against this repo (`renovate --platform=local
--dry-run=lookup`):

- `config:recommended` ignores every `**/test/**` path, which hides
  `backend/src/test/java/…/TestcontainersConfiguration.java`. `renovate.json` drops the
  `:ignoreModulesAndTests` preset (`ignorePresets`) so those image tags are scanned.
- The built-in `github-actions` manager already tracks `node-version` and `java-version`
  in the composite actions; don't add custom regexes for those files, or they're counted twice.

After merging a config change, do a dry run with `debug` logging to confirm Renovate reads
it the way you intended.

## Troubleshooting

- **A dependency is missing from the Dependency Dashboard.** Run with `debug` logging and
  search the log for the file. If no manager picks it up, add a custom regex manager in
  `customManagers` (see the Testcontainers one for an example).
- **Expected a PR but none opened.** Check the dashboard. It's probably waiting for its
  schedule, the 3-day age limit, approval, or a free slot under the 10-PR limit.
- **A PR's checks never started.** The PR was probably opened with `GITHUB_TOKEN` rather
  than the App token. Check that the App secrets are set and the App is installed.
- **Merge conflict or stale PR.** Tick its rebase box on the dashboard, or delete the
  branch; Renovate recreates it on the next run.
