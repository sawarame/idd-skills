# idd-changelog

[English](./README.md) | [日本語](./README.ja.md)

A skill ([`SKILL.md`](./SKILL.md)) that generates or incrementally updates `CHANGELOG.md` from your repository's **GitHub Pull Requests, Issues, Git tags, and GitHub Releases**—following the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format with clickable Issue/PR links, release version tags, and clear release status indicators.

The resulting `CHANGELOG.md` also serves as a **historical reference index for AI agents** (including `idd-issue`, `idd-clarify`, and `idd-implement`) so they can quickly discover past modifications and locate the exact Issues or PRs to inspect.

---

## Usage & Prompt Examples

Invoke this skill in your AI coding agent using `/idd-changelog` or by referring to `idd-changelog` in natural language.

### 1. Create or Incrementally Update `CHANGELOG.md`

```text
/idd-changelog
```

```text
Use idd-changelog to create or update CHANGELOG.md from recent GitHub PRs, Issues, and release tags.
```

*(If `CHANGELOG.md` already exists, the skill automatically detects the latest recorded date/tag and appends or promotes only the delta since then while preserving past history.)*

### 2. Update `CHANGELOG.md` in Japanese (or Match Repository Language)

```text
/idd-changelog Update CHANGELOG.md in Japanese with links to all merged PRs and closed Issues since the last entry.
```

### 3. Rebuild `CHANGELOG.md` from Scratch

```text
/idd-changelog Regenerate the entire CHANGELOG.md from all release tags, merged PRs, and closed Issues.
```

### 4. Prepare Release Notes Before Tagging or Publishing a Release

```text
/idd-changelog Organize all merged PRs and closed Issues under Unreleased and check whether existing tags have published GitHub Releases.
```

---

## Workflow Overview

1. **Environment & Existing `CHANGELOG.md` Inspection**: Checks `gh auth status` and repository metadata (`gh repo view`), and—when `CHANGELOG.md` already exists—extracts the latest recorded date, latest version tag, existing `[Unreleased]` items, and already-listed PR/Issue numbers.
2. **GitHub & Git Data Collection**: Fetches Git tags (`git tag`), GitHub Releases (`gh release list`), merged Pull Requests (`gh pr list --state merged`), and completed closed Issues (`gh issue list --state closed`)—scoped to the delta since the latest recorded date when updating incrementally.
3. **Version Mapping, Release Status & Deduplication**: Maps each PR/Issue to its containing release tag (or `[Unreleased]`), classifies each tag's release state (`Released`, `Pre-release`, `Draft release`, or `Tagged only`), merges linked PRs and Issues into a single bullet, and skips already-recorded entries (promoting `[Unreleased]` entries into newly created tags).
4. **Keep a Changelog Formatting with AI-Friendly Summaries**: Categorizes changes (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`), writes clear scope-labeled summaries, attaches clickable `[PR #N](...)` and `[Issue #M](...)` links, and updates comparison/release reference links at the bottom of the file.
5. **Write & Verify**: Writes or incrementally updates `CHANGELOG.md` without altering past sections or running unrequested `git commit` / `git push` / `git tag` commands, then reports a concise summary.

---

## Key Notes & Prerequisites

- **Prerequisites**:
  - **GitHub CLI (`gh`)** authenticated via `gh auth login`
  - **Git** inside a local repository linked to a GitHub remote
- **Read-Only on GitHub (Local `gh` Only)**: Never uses `gh-as-bot.mjs` or a GitHub App Bot, and never modifies Issues, PRs, Releases, or tags on GitHub.
- **Incremental Updates Preserve History**: Existing past sections and manual edits in `CHANGELOG.md` are preserved; only the delta since the latest recorded date is appended or promoted (unless full regeneration is explicitly requested).
- **Clear Release Status**: Distinguishes `Released` (published GitHub Release), `Pre-release`, `Draft release`, `Tagged only — not yet published as a GitHub Release`, and `Unreleased`.
- **AI Agent Reference Integration**: `idd-issue`, `idd-clarify`, and `idd-implement` check `CHANGELOG.md` when present to understand past changes and follow linked Issues/PRs for historical design context.
- **No Unrequested Git Mutations**: Only edits `CHANGELOG.md`; leaves committing, tagging, and pushing to you.

---

## Setup & Full Plugin Documentation

For installation instructions (`Antigravity` global plugin or `git subtree` per-repository setup) and details on pairing `idd-changelog` with `idd-issue`, `idd-clarify`, and `idd-implement`, see the main repository documentation:

- [Main README (English)](https://github.com/sawarame/idd-skills/blob/main/README.md)
- [Skill Specification (`SKILL.md`)](./SKILL.md)
