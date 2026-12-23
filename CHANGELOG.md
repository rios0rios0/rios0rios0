# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is not edited by hand. Every change writes its own fragment under
`.changes/unreleased/` with [chlog](https://github.com/luizjhonata/chlog), and a release compiles
the pending fragments into a version section here — so two branches each adding an entry no
longer touch the same lines, and a rebase that used to conflict on this file now conflicts on
nothing.

When a new release is proposed:

1. Create a new branch `bump/x.x.x` (this isn't a long-lived branch!!!);
2. The fragments pending under `.changes/unreleased/` are compiled into a version section by `chlog batch auto && chlog merge` (AutoBump does this for you — it reads the fragments directly);
3. Open a Pull Request with the bump version changes targeting the `main` branch;
4. When the Pull Request is merged, a new git tag must be created using [GitHub environment](https://github.com/rios0rios0/rios0rios0/tags).

Releases to productive environments should run from a tagged version.
Exceptions are acceptable depending on the circumstances (critical bug fixes that can be cherry-picked, etc.).

## [Unreleased]

## [0.5.0] - 2026-12-23

### Added

- added `.github/CODEOWNERS` naming `@rios0rios0` the code owner of every path, so the code-owner review the default branch requires needs the owner's approval

## [0.4.10] - 2026-12-16

### Changed

- changed the Go module `golang.org/x/sys` from `v0.50.0` to `v0.51.0`
- changed the Go version from `1.27.4` to `1.27.5`

## [0.4.9] - 2026-12-09

### Changed

- updated the shared ignore rules of `rios0rios0/pipelines` in `.gitignore`

### Removed

- removed the renderer color and card-chrome constants from `AGENTS.md`, since `main.go` already defines them

## [0.4.8] - 2026-12-02

### Removed

- removed the prohibited `unit` build tag from the 3 test files and from `make test`, so a plain `go test ./...`, IDE runs and linters now see all 39 tests (183 with subtests), which an untagged run used to skip

## [0.4.7] - 2026-11-16

### Changed

- changed the Go module `golang.org/x/sys` from `v0.49.0` to `v0.50.0`
- changed the Go version from `1.27.3` to `1.27.4`

## [0.4.6] - 2026-11-04

### Changed

- changed the Go module `go.yaml.in/yaml/v3` from `v3.0.5` to `v3.0.6`
- moved the agent instructions from `CLAUDE.md` to `AGENTS.md`, keeping a `CLAUDE.md` that imports it, and refreshed `AGENTS.md`, `.github/copilot-instructions.md`, the code-review skill and `CONTRIBUTING.md` to point at `AGENTS.md`, list the current SVG outputs and note that README year sections reach `main` only through the recalculate workflow's pull request

## [0.4.5] - 2026-10-21

### Changed

- changed the Go version from `1.27.2` to `1.27.3`

## [0.4.4] - 2026-10-14

### Changed

- changed the Go module `golang.org/x/sys` from `v0.48.0` to `v0.49.0`
- changed the Go version from `1.27.1` to `1.27.2`

## [0.4.3] - 2026-09-09

### Changed

- changed the Go module dependencies to their latest versions

## [0.4.2] - 2026-09-08

### Changed

- changed both `chlog new` examples in the AI-assistant instruction block of `CLAUDE.md` and `.github/copilot-instructions.md` to `--body '<past-tense description>'`: changelog bodies here are written in simple past tense, and the body is single-quoted because it carries backticks that a double-quoted shell argument would command-substitute, and added the line telling the reader to write an apostrophe inside the single-quoted body as `'\''`, since bodies here carry possessives, and switched the 2 other hand-written `chlog new` examples in `CONTRIBUTING.md` and `.github/skills/code-review/SKILL.md` to the same single-quoted body argument
- re-wrapped the secret-hygiene bullet of the `code-review` skill to the fleet-standard five-line form the weekly refresh prescribes, without changing a word of it
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to document the new `checks.yaml` pull-request quality-gate workflow, and reworded the secret-hygiene bullet in the `code-review` skill to name the vendor behind each credential prefix and to drop the hyphen from the Slack example, the one shape the shared Gitleaks history scan matches on its own

## [0.4.1] - 2026-09-07

### Changed

- changed the Go version to `1.27.1` and updated all module dependencies

### Fixed

- declared `**/*_test.go` and `**/test/**` as test sources in `.sonarcloud.properties`, so duplicated setup in test code is no longer indexed as production code and no longer fails the duplication quality gate under SonarCloud Automatic Analysis
- extracted the calendar grid, labels, cells and card chrome shared by the tokens and contributions heatmaps into a `heatmapGrid` helper, removing the 86 duplicated lines SonarCloud flagged in `main.go`
- moved the Sunday rewind into `newHeatmapGrid` so the tokens heatmap no longer skips it for a Jan 1 start; in any year that does not begin on a Sunday the tokens card drew every day up to four rows away from the Mon/Wed/Fri label describing it, while the contributions card built from the same helper was correct

### Security

- pinned `actions/checkout` (v7.0.1) and `actions/setup-go` (v7.0.0) to full commit SHAs in the bootstrap, recalculate and update stats workflows, so the SonarCloud `githubactions:S7637` rule no longer reports mutable third-party tags

## [0.4.0] - 2026-09-02

### Added

- added the `checks` workflow, so pull requests here run the shared `code-check > quality:basic-checks` gate (rebase status and the changelog rule) that every repository with a language pipeline already gets as that pipeline's first job. This repository has no build to attach it to, so it had no changelog enforcement at all — which is how the weekly configuration and documentation refresh hand-edited a generated `CHANGELOG.md` across the fleet before anything objected

## [0.3.2] - 2026-09-01

### Changed

- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to document the renamed Claude CI workflows (`claude-review.yaml`, `claude-mention.yaml`) that now delegate to reusable workflows in `rios0rios0/pipelines` instead of `rios0rios0/.github`

## [0.3.1] - 2026-08-28

### Changed

- changed the Claude workflows to call the reusable workflows in `rios0rios0/pipelines` instead of `rios0rios0/.github`, renamed them to `claude-review.yaml` and `claude-mention.yaml`, matching the `reusable-claude-review.yaml` / `reusable-claude-mention.yaml` definitions they call, and changed them to pass `CLAUDE_CODE_OAUTH_TOKEN` explicitly rather than with `secrets: inherit`, which fails Semgrep's `yaml.github-actions.security.secrets-inherit` rule

### Fixed

- restored the `.changes/unreleased/` directory with a `.gitkeep`, so the release tooling keeps recognising this project as [chlog](https://github.com/luizjhonata/chlog)-based after a release consumes the last fragment. Git tracks files rather than directories, so the bump commit that removed the final fragment removed the directory too, and the next run read the empty `[Unreleased]` section as "nothing to release"
- restored the `id-token: write` permission on both Claude workflow callers. Without it the caller grants less than the reusable workflow declares, which GitHub rejects before the job starts -- runs ended in `startup_failure`. The action needs the scope because `setupGitHubToken()` exchanges a GitHub OIDC token for the GitHub App token it posts with, unless a `github_token` is passed explicitly.

### Removed

- removed the unused `id-token: write` permission from the Claude workflow callers, and changed `claude-review.yaml`'s display name to `Claude Review` so it matches its file name and its `Claude Mention` sibling. `anthropics/claude-code-action` needs `id-token: write` only for workload identity federation or the Bedrock / Vertex / Foundry OIDC paths; these authenticate with `claude_code_oauth_token`, so the scope allowed minting OIDC tokens for any audience without ever being used.

## [0.3.0] - 2026-08-26

### Added

- added a tailored `code-review` skill under `.github/skills/` so GitHub Copilot reviews changes against the [rios0rios0/guide](https://github.com/rios0rios0/guide/wiki) standards and this repository's own load-bearing invariants

### Changed

- changed the changelog to [chlog](https://github.com/luizjhonata/chlog) fragments: a change now writes its own YAML file under `.changes/unreleased/` through `chlog new --kind <Kind> --body "..."`, and `CHANGELOG.md` is GENERATED from them at release time by `chlog batch auto && chlog merge`. That is the one thing a single shared file cannot do — two branches each adding an entry no longer touch the same lines, so a rebase that used to conflict on `CHANGELOG.md` now conflicts on nothing. The `[Unreleased]` section was empty, so nothing had to be carried across. AutoBump already reads the fragments directly, so the release flow is unchanged.

### Fixed

- fixed `CONTRIBUTING.md` and the default pull request template, which told contributors to run bare `go test`. Every test file in this repository carries the `unit` build tag, so bare `go test` silently runs nothing; both now point at `make test`, which passes `-tags=unit`.
- fixed the Go prerequisite in `CONTRIBUTING.md`, which still asked for 1.26.0+ while `go.mod` has required `go 1.27.0` — a contributor following the file installed a toolchain too old to build the module.

## [0.2.12] - 2026-08-24

### Changed

- changed the Go module dependencies to their latest versions
- changed the Go version to `1.27.0` and updated all module dependencies
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to require Go 1.27+

## [0.2.11] - 2026-08-17

### Changed

- changed the Go module dependencies to their latest versions

## [0.2.10] - 2026-08-15

### Changed

- changed the Go version to `1.26.6` and updated all module dependencies

## [0.2.9] - 2026-07-10

### Changed

- changed the Go module dependencies to their latest versions
- changed the Go version to `1.26.5` and updated all module dependencies

## [0.2.8] - 2026-06-09

### Changed

- changed the Go module dependencies to their latest versions

## [0.2.7] - 2026-06-03

### Changed

- changed the Go version to `1.26.4` and updated all module dependencies
- refreshed `CLAUDE.md` to correct the `svg_generators_test.go` description, which referenced a non-existent "year tabs" test instead of its combo color scale coverage

## [0.2.6] - 2026-05-22

### Changed

- changed the Go module dependencies to their latest versions

## [0.2.5] - 2026-05-19

### Changed

- changed the Go module dependencies to their latest versions
- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to document the `release.yaml` workflow, correct the workflow count, and add the missing `LOG_LEVEL` env var to copilot instructions

## [0.2.4] - 2026-05-08

### Changed

- changed the Go version to `1.26.3` and updated all module dependencies

## [0.2.3] - 2026-04-28

### Changed

- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to correct dependency listing (`sirupsen/logrus` replaced `golang.org/x/text`), document `fetchers_test.go`, and add the README updater to the architecture section
- refreshed `CLAUDE.md` to add `LOG_LEVEL` env var, document the two Claude CI workflows, and fix stale documentation section; updated `.github/copilot-instructions.md` to fix repository structure tree

## [0.2.2] - 2026-04-19

### Fixed

- fixed `recalculate` workflow inserting a duplicate collapsed `<details>` block for the current year in `README.md`, which opened an unwanted PR when `TARGET_YEAR` matched the current year

## [0.2.1] - 2026-04-15

### Changed

- changed the Go version to `1.26.2` and updated all module dependencies

## [0.2.0] - 2026-03-30

### Added

- added `Makefile` with `test` and `generate` targets
- added `recalculate` workflow mode with `workflow_dispatch` to re-fetch and replace stats for a specific year
- added Azure DevOps language detection via file extension analysis from repo trees
- added parallel platform fetching using goroutines for faster execution
- added unit tests for helper functions (`formatNumber`, `mergeContributions`, `mergeLanguages`)
- added unit tests for SVG generators with XML validation (22 test cases)

### Changed

- changed `accumulateByYear` to merge languages across all snapshots (max bytes per language) instead of only keeping the latest snapshot
- changed language fetching to only include repos with activity in the last year (GitHub: `pushed_at`, GitLab: `last_activity_at`)
- changed the Go module dependencies to their latest versions
- refactored SVG generators to separate rendering logic from file I/O for testability

### Fixed

- fixed Azure DevOps connection data API version to use `7.0-preview`
- fixed contribution and token heatmaps to always render full-year width for consistent sizing

### Removed

- removed "Contributed to (last year)" metric from the stats card

## [0.1.0] - 2026-03-12

### Added

- added the boilerplate missing files to the project
- created Azure DevOps Stats workflow to generate the SVG picture
- created GitLab Stats workflow to generate the SVG picture

### Changed

- changed the Go version to `1.26.0` and updated all module dependencies
- changed the Go version to `1.26.1` and updated all module dependencies
- corrected the `README.md` to point to the new created stats card
- corrected the workflow indentation to generate the SVG picture
- updated GoLang version to 1.23.4 and all dependencies to the latest version

