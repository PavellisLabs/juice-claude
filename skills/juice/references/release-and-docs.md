# Versions, changelogs, branches, PRs and docs

## The rules (from the core repo's CLAUDE.md, apply to every Juice repo)

- **Test on alphas.** Every push to a `release/*` branch publishes alpha packages; validate a change on those. A stable
  release is not a testing step.
- **Release stable versions in batches** when a set of work is finished. Don't propose a release or a bump after each
  fix. The exception is a security or data-loss bug: say so, and it can ship alone.
- **Hold dependent releases** (services, Audit, Observability) until they can move to the framework version they need,
  so each releases once rather than twice.
- **Never touch a published version.** NuGet can't delete, and unlisting hides versions people depend on. A mistake
  in a released version is fixed by the next version.
- **Commit and push only when asked;** `release/10` and similar branches are protected (changes normally go through a
  PR; the owner can bypass). Don't force-push shared branches — leave that to the user.

## Core framework (`Juice/`)

- Version: `<VersionPrefix>` in `Directory.Build.props` (all packages share it). Local builds add a
  `local.<date>` suffix; CI alphas come from `alpha.yml` on push to `release/*`; stable goes to nuget.org when a
  GitHub release is published (`nuget-release.yml`).
- The bump is its own commit, `bump version X.Y.Z`, made when the user decides a batch is ready — often after the
  feature PR is merged. Feature commits use conventional style scoped by area: `feat(messaging): …`,
  `fix(eventbus): …`, `docs: …`.
- `CHANGELOG.md`, newest first. A new version gets a new top section; **never add entries under a version that is
  already released** — check the tags / nuget before writing. Shape:

  ```markdown
  # v10.14.0 - <one line saying what this release is about>

  ## Features

  ### `Juice.Messaging`
  - **<What changed, as a reader would notice it>.** Why it matters, what's new to call, what stays the same for
    existing users.

  ## Fixes
  ```

  Write for consumers: what they can now do or no longer hit, the API to use, and compatibility, not the diff.

## Services and Audit

Each repo has its own `<VersionPrefix>` and pins the framework with `<JuiceVersion>…$(JuiceRefSuffix)</JuiceVersion>`.
When a service needs a new framework feature, raise the pin to the version that has it and note the requirement in its
CHANGELOG; release the service after that framework version is stable (hold rule above).

## Juice.Observability

- Backend `<VersionPrefix>` in `Directory.Build.props` → tag `api-<v>`; console library version in
  `console/projects/juice-js/observability/package.json` → tag `console-<v>`. Released independently; tags have no `v`.
- The next version is the one to release: raise it after a release so alphas sort above it. Bump the console only
  when its library changed.
- PRs target `release/1.0` (`main` is behind). Keep one PR per feature set when the user asks; close superseded ones.

## npm packages (`juice-layout`, `juice-tenants`, `@juice-js/*`)

Work lands on `alpha` first (prerelease publish), is checked in a consumer, then `alpha` is merged into `master` to
release. Never push feature commits straight to `master`, even when asked to "publish". When `alpha` has no unreleased
commits its run fails at the localize step (E403, version exists) — that is expected, not a bug to fix.

## juice-docs

- Content is Hugo Markdown in `content/` (relearn theme). **`public/` is committed and deployed as-is** by Firebase on
  push to `master` (PRs get a preview channel). So every content change must also rebuild `public/` in the same commit, or
  the live site won't change.
- Build with **Hugo extended 0.144.0**, the version the site is built with. `tools/hugo.exe` (0.125.5) fails with the
  relearn theme — download 0.144.0 extended, verify its checksum, and run `hugo` from the `juice-docs` folder. Expect
  most of `public/` to change only by cache-busting timestamps; check the page you edited actually contains the change.
- If a build fails midway, revert partial output (e.g. search index files) before retrying.
- Mark version-specific features inline with the version that introduced them, e.g. `(10.14.0)`, matching the
  CHANGELOG.
- Docs PRs go to `master`. A branch whose commits were squash-merged has different hashes than `master`; put new
  commits on a fresh branch from `master` (cherry-pick) instead of reusing it.

## Pull requests

Before opening one: confirm the base branch for that repo (table above), that the branch isn't already merged (`gh pr
list --head <branch> --state all`), and summarize what changed for a reader, including tests you couldn't run and why
(e.g. needs SQL Server / the local stack). After merge, offer to delete the branch rather than doing it unasked.
