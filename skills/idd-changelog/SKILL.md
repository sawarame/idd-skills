---
name: idd-changelog
description: Generates or incrementally updates `CHANGELOG.md` from GitHub Issues, Pull Requests, Git tags, and GitHub Releases in Keep a Changelog format with clickable Issue/PR links, release version tags, and explicit release status indicators, serving as both a human-readable changelog and a structured historical reference for AI agents.
---

# Issue-Driven Changelog Skill (`idd-changelog`)

This skill creates or incrementally updates `CHANGELOG.md` from the repository's **GitHub Pull Requests, Issues, Git tags, and GitHub Releases**.

The generated `CHANGELOG.md` adheres to the **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)** standard while adding:
- Clickable links to corresponding **GitHub Pull Requests and Issues** on every entry.
- Version headings tied to **release tags** along with clear **release status indicators** (e.g., `Released`, `Pre-release`, `Tagged only — not yet released`, or `Unreleased`).
- Concise, scope-labeled summaries that serve both human readers and **AI agents** (such as `idd-issue`, `idd-clarify`, and `idd-implement`) looking up past modifications and which Issues/PRs to inspect for design context.

---

## Core Design & Operational Rules

1. **Read-Only GitHub Inspection via Local `gh` CLI (Never as Bot)**:
   - Always inspect GitHub Pull Requests, Issues, Releases, and repository metadata by invoking the local **`gh` CLI** directly (e.g., `gh auth status`, `gh repo view`, `gh pr list`, `gh issue list`, `gh release list`).
   - **Never** use `gh-as-bot.mjs`, `git-as-bot.mjs`, or GitHub App Bot credentials in this skill.
   - **Never** modify Issues, PRs, Releases, or tags on GitHub during `idd-changelog`.
2. **Incremental Delta Update by Default**:
   - When `CHANGELOG.md` already exists, **do not rewrite or discard historical sections or manual edits**.
   - Detect the latest recorded date (and latest recorded version tag / already-listed PR and Issue numbers) in the existing `CHANGELOG.md`, then fetch and append only the changes **on or after that latest date** (promoting `[Unreleased]` items into newly created release tags when applicable, and strictly deduplicating by PR/Issue number).
   - Perform a full rebuild only when `CHANGELOG.md` does not exist yet or when the user explicitly requests a full regeneration.
3. **Issue & PR-Driven Content with Clickable Links**:
   - Build entries primarily from merged Pull Requests and completed closed Issues rather than raw low-level commit dumps.
   - Link every entry directly to its GitHub PR and/or closed Issue using full Markdown links (e.g., `[PR #45](https://github.com/owner/repo/pull/45)`, `[Issue #12](https://github.com/owner/repo/issues/12)`) so both humans and AI agents can immediately tell whether to inspect a PR or an Issue.
4. **Release Tag Mapping & Explicit Release Status**:
   - Group entries under `[Unreleased]` and release version tag headings (`## [vX.Y.Z] - YYYY-MM-DD`, matching the repository's tag prefix convention).
   - Clearly indicate whether each version is **Released** (published GitHub Release), **Pre-release**, **Tagged only (not yet published as a GitHub Release / Draft release)**, or **Unreleased**.
5. **AI Agent Historical Reference Quality**:
   - Write every entry with a clear topic/scope prefix and concise description of *what* changed and *which feature/area* was affected so AI agents reading `CHANGELOG.md` during future `idd-issue`, `idd-clarify`, or `idd-implement` sessions can quickly locate relevant past Issues and PRs.
6. **Local Workspace Boundaries**:
   - Only create or update `CHANGELOG.md` (or a user-specified changelog path).
   - Do **not** run `git commit`, `git push`, `git tag`, or switch branches unless explicitly requested by the user.
   - If `CHANGELOG.md` already has uncommitted local edits before running, check `git diff CHANGELOG.md` and preserve them carefully (or confirm with the user before overwriting).

---

## Execution Steps

### 1. Verify Environment & Inspect Existing `CHANGELOG.md`
1. Verify local GitHub CLI authentication and target repository metadata (read-only):
   ```bash
   gh auth status
   gh repo view --json nameWithOwner,url,defaultBranchRef
   ```
   *(If `gh` is not authenticated yet, inform the user to run `gh auth login` before proceeding.)*
2. Check repository conventions (such as `CONTRIBUTING.md`, `AGENTS.md`, `README.md`, `README.ja.md`) for any existing changelog language or formatting rules.
3. Check whether `CHANGELOG.md` already exists at the repository root (or the path specified by the user):
   - **If `CHANGELOG.md` exists (Incremental Update Mode)**:
     - Read the file completely and extract:
       1. **Latest recorded date (`<latest-date>`)**: The most recent `YYYY-MM-DD` date found in version headings (e.g., `## [v1.2.0] - 2026-11-20` → `2026-11-20`), or—if only `## [Unreleased]` exists—the date of the most recent recorded PR/Issue or last commit touching `CHANGELOG.md` (`git log -n 1 --format=%cs -- CHANGELOG.md`).
       2. **Latest recorded version tag** and tag naming style (`v1.2.0` vs `1.2.0`).
       3. **All already-recorded PR and Issue numbers** across `[Unreleased]` and released sections (for strict deduplication).
       4. **Existing release statuses** (e.g., whether a tagged-only or pre-release section already exists and may now have been published as a GitHub Release).
       5. **Existing language and heading conventions** (match the existing file's prose language and heading style).
   - **If `CHANGELOG.md` does not exist (Initial Creation Mode)**:
     - Determine the preferred prose language from the user's request or repository documentation (defaulting to standard English Keep a Changelog category headings such as `Added`, `Changed`, `Fixed`, unless repository conventions specify localized headings).

### 2. Collect Tags, GitHub Releases, Merged PRs, and Closed Issues
1. Fetch Git tags sorted from newest to oldest:
   ```bash
   git tag --sort=-creatordate --format='%(refname:short)|%(creatordate:short)|%(objectname:short)'
   ```
   *(If remote tags may be newer than local tags, check with `git ls-remote --tags origin` or run `git fetch --tags --quiet` if appropriate.)*
2. Fetch GitHub Releases to determine release publication state (`Released`, `Pre-release`, `Draft`, or `Tagged only`):
   ```bash
   gh release list --limit 100 --json tagName,name,isDraft,isPrerelease,isLatest,publishedAt,createdAt
   ```
3. Fetch merged Pull Requests against the repository's default/release branch:
   - **In Incremental Update Mode**: Query with a 1-day overlap buffer before `<latest-date>` (to avoid UTC/local timezone boundary misses) and filter/deduplicate accurately in Step 3:
     ```bash
     gh pr list --state merged --base <default-branch> --search "merged:>=<cutoff-date>" --limit 200 --json number,title,url,mergedAt,mergeCommit,labels,closingIssuesReferences,body
     ```
   - **In Initial Creation / Full Rebuild Mode**: Fetch all merged PRs (increase `--limit` or paginate via `gh api --paginate` if the repository has more than 200 merged PRs).
4. Fetch closed Issues to capture standalone resolved Issues (closed directly via commits without a PR) and enrich linked Issue context:
   - **In Incremental Update Mode**:
     ```bash
     gh issue list --state closed --search "closed:>=<cutoff-date>" --limit 200 --json number,title,url,closedAt,stateReason,labels
     ```
   - **In Initial Creation / Full Rebuild Mode**: Fetch all closed Issues (paginating if needed).
   - Exclude Issues closed without implementation (`stateReason == "NOT_PLANNED"`, or labeled `duplicate`, `invalid`, `wontfix`).

### 3. Map Changes to Release Tags, Determine Release Status, and Deduplicate
1. **Determine the release status of every version tag**:
   - **Released**: A published GitHub Release exists for the tag (`isDraft: false`, `isPrerelease: false`). Use the release's `publishedAt` date (`YYYY-MM-DD`).
   - **Pre-release**: A published GitHub Release exists with `isPrerelease: true` (`isDraft: false`). Use `publishedAt` (`YYYY-MM-DD`).
   - **Draft release (not yet published)**: Only a draft GitHub Release (`isDraft: true`) exists for the tag. Use the tag date (`YYYY-MM-DD`) and clearly mark as unpublished/draft.
   - **Tagged only (not yet published as a GitHub Release)**: A Git tag exists, but no GitHub Release exists for it yet. Use the tag's creator date (`YYYY-MM-DD`) and clearly mark as tagged only / not yet released.
2. **Assign each merged PR and completed Issue to its target version section**:
   - For a merged PR with `mergeCommit.oid`, determine the earliest version tag whose ancestry contains that commit (e.g., `git tag --contains <merge-commit-sha> --sort=creatordate`).
   - If the commit is not yet contained in any version tag (or the repository has no tags yet), assign the PR to **`[Unreleased]`**.
   - If commit ancestry is unavailable (e.g., shallow clone or rewritten history), fall back to comparing `mergedAt` / `closedAt` timestamps against tag creation/release timestamps and note any uncertainty transparently.
3. **Merge linked PRs and Issues into single entries & prevent duplicates**:
   - Identify Issues linked to a PR via `closingIssuesReferences` and PR body keywords (`Closes #N`, `Fixes #N`, `Resolves #N`, etc.).
   - Combine the PR and its linked Issue(s) into a **single changelog bullet** with links to both (e.g., `([PR #45](https://github.com/owner/repo/pull/45), [Issue #12](https://github.com/owner/repo/issues/12))`), and do not emit a separate duplicate bullet for those linked Issues.
   - For completed closed Issues that have no corresponding merged PR, create an entry linked to the Issue (`([Issue #12](https://github.com/owner/repo/issues/12))`).
   - In **Incremental Update Mode**:
     - Skip any PR or Issue whose number is already recorded in a released section of `CHANGELOG.md`.
     - If an entry was previously listed under `## [Unreleased]` and is now included in a newly created release tag, **move (promote)** it from `## [Unreleased]` into the new version section instead of duplicating it.
     - Keep any remaining items under `## [Unreleased]` intact and append newly merged post-tag items.

### 4. Categorize & Write Entries for Humans and AI Agents
1. Group entries within each version section using standard **Keep a Changelog** headings (in this order, omitting any empty headings):
   - `### Added` — New features, skills, commands, APIs, or capabilities
   - `### Changed` — Changes or enhancements to existing functionality and documentation
   - `### Deprecated` — Features scheduled for future removal
   - `### Removed` — Removed features, options, or files
   - `### Fixed` — Bug fixes and regressions
   - `### Security` — Security fixes, credential/permission hardening, vulnerability patches
   *(Infer categories from PR/Issue labels, Conventional Commit titles such as `feat:` / `fix:` / `refactor:` / `docs:`, and the actual PR/Issue summary.)*
2. Format each bullet point cleanly for both human readability and AI agent lookup:
   - Start with a concise bold scope/topic label followed by a clear, concrete summary of what changed.
   - End with clickable GitHub PR and/or Issue links using explicit `PR #<n>` / `Issue #<m>` labels:
     - PR + Issue: `- **<Scope/Topic>**: <Concise description of change> ([PR #45](https://github.com/<owner>/<repo>/pull/45), [Issue #12](https://github.com/<owner>/<repo>/issues/12))`
     - PR only: `- **<Scope/Topic>**: <Concise description of change> ([PR #45](https://github.com/<owner>/<repo>/pull/45))`
     - Issue only: `- **<Scope/Topic>**: <Concise description of change> ([Issue #12](https://github.com/<owner>/<repo>/issues/12))`
   - Keep descriptions concrete enough that an AI agent scanning `CHANGELOG.md` can immediately tell which PR or Issue covers a feature, bug fix, or architectural decision.

### 5. Write or Incrementally Update `CHANGELOG.md`
1. **Initial Creation**: Create `CHANGELOG.md` using the **Default `CHANGELOG.md` Template** below.
2. **Incremental Update**:
   - Insert newly released version sections directly below `## [Unreleased]` in reverse chronological order (newest tag first).
   - Update `## [Unreleased]` with new unreleased entries (removing entries promoted to a new release section).
   - Update status lines on any previously tagged-only / draft / pre-release sections whose GitHub Release state has changed.
   - Preserve all older sections and manual notes untouched.
3. **Update Reference Links at the Bottom of `CHANGELOG.md`**:
   - Maintain Keep a Changelog comparison and release URLs:
     - When tags exist:
       - `[Unreleased]: https://github.com/<owner>/<repo>/compare/<latest-tag>...HEAD`
       - `[<latest-tag>]: https://github.com/<owner>/<repo>/compare/<previous-tag>...<latest-tag>`
       - `[<oldest-tag>]: https://github.com/<owner>/<repo>/releases/tag/<oldest-tag>`
     - When no tags exist yet:
       - `[Unreleased]: https://github.com/<owner>/<repo>/commits/<default-branch>`

### 6. Verify & Report Result
1. Verify the resulting `CHANGELOG.md`:
   - Valid Markdown formatting and balanced reference link definitions (`[Unreleased]`, `[<tag>]`).
   - No duplicate PR/Issue entries across sections.
   - Accurate PR/Issue URLs (`pull/<n>` vs `issues/<m>`), release tag names, dates, and release statuses.
   - Historical entries preserved when running in incremental update mode.
2. Report clearly to the user:
   - Action performed (`Created CHANGELOG.md` or `Incrementally updated CHANGELOG.md` with the detected cutoff date/tag).
   - Summary of added or updated sections, release statuses (`Released` / `Pre-release` / `Tagged only` / `Unreleased`), and count of linked PRs/Issues.
   - Any notable findings (e.g., no new changes since the latest entry, tags without published GitHub Releases, or skipped `not planned` Issues).

---

## Default `CHANGELOG.md` Template

Follow this Keep a Changelog v1.1.0 structure (localizing prose if appropriate for the repository, while keeping version headings, status lines, clickable links, and bottom reference links consistent):

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Each entry links to its corresponding GitHub Pull Request and/or Issue so both contributors and AI agents can trace past changes and design context.

## [Unreleased]
> **Status**: Unreleased (not yet tagged or published)

### Added
- **Changelog Skill**: Added `idd-changelog` skill to generate and incrementally update `CHANGELOG.md` from GitHub Issues and PRs ([PR #15](https://github.com/owner/repo/pull/15), [Issue #14](https://github.com/owner/repo/issues/14))

## [v1.2.0] - 2026-11-26
> **Status**: Released ([GitHub Release](https://github.com/owner/repo/releases/tag/v1.2.0) | Tag: `v1.2.0`)

### Added
- **Specification Clarification**: Added `idd-clarify` skill for interactive Issue gap analysis and specification comments ([PR #10](https://github.com/owner/repo/pull/10), [Issue #9](https://github.com/owner/repo/issues/9))

### Fixed
- **AI Post Attribution**: Improved comment language detection to ignore non-prose text inside fenced code blocks ([PR #8](https://github.com/owner/repo/pull/8))

## [v1.1.0-rc.1] - 2026-11-10
> **Status**: Pre-release ([GitHub Release](https://github.com/owner/repo/releases/tag/v1.1.0-rc.1) | Tag: `v1.1.0-rc.1`)

### Changed
- **Bot Fallback**: Added automatic localized AI post markers when falling back to the local `gh` user ([PR #6](https://github.com/owner/repo/pull/6), [Issue #5](https://github.com/owner/repo/issues/5))

## [v1.0.0] - 2026-10-15
> **Status**: Tagged only — not yet published as a GitHub Release (Tag: `v1.0.0`)

### Added
- **Initial Release**: Introduced `idd-issue` and `idd-implement` skills ([Issue #1](https://github.com/owner/repo/issues/1))

[Unreleased]: https://github.com/owner/repo/compare/v1.2.0...HEAD
[v1.2.0]: https://github.com/owner/repo/compare/v1.1.0-rc.1...v1.2.0
[v1.1.0-rc.1]: https://github.com/owner/repo/compare/v1.0.0...v1.1.0-rc.1
[v1.0.0]: https://github.com/owner/repo/releases/tag/v1.0.0
```

---

## Strict Rules

- **Local `gh` CLI Only (Read-Only on GitHub)**: Always inspect PRs, Issues, and Releases via local `gh` commands. Never call `gh-as-bot.mjs` or `git-as-bot.mjs`, and never create, edit, or delete GitHub Issues, PRs, Releases, or tags.
- **Preserve Existing History (Incremental Delta Updates)**: When `CHANGELOG.md` already exists, never overwrite or delete older sections or manual edits unless the user explicitly asks for a full regeneration. Only add/promote entries from the latest recorded date onward and avoid duplicating already-recorded PR/Issue numbers.
- **No Fabricated Links, Tags, or Dates**: Every PR number, Issue number, URL, tag name, release date, and release status must come directly from actual `gh` and `git` inspection results.
- **Clear Release Status & Clickable Links**: Every version section must clearly indicate its release tag and release state (`Released`, `Pre-release`, `Draft release`, `Tagged only`, or `Unreleased`), and every entry must include clickable links to its GitHub PR and/or Issue where applicable.
- **No Unrequested Git Mutations**: Do not commit, push, tag, or switch branches automatically; leave `CHANGELOG.md` ready in the working tree for the user to review and commit.
