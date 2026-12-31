---
name: pr
description: |
  Use this skill when the user wants to open a pull request, saying "open a PR",
  "create a PR", "make a pull request", "submit a PR", "push up a PR", "push pr"
  or similar. Gathers branch context, drafts a concise PR title and description,
  then creates the PR via gh CLI.
version: 1.0.0
---

# PR Skill

Open a pull request with a well-formed title and description — derived from the branch's commits, with a human-readable summary and a hidden agent-context section for deep implementation detail.

## Overview

This skill handles the full PR creation workflow:
1. Gather branch context (commits, diff, existing PR)
2. Derive a title from the top commit, adjusting if there's topic drift across commits
3. Draft a description in the standard format
4. Push the branch if needed, then create the PR

## When to Use This Skill

Use this skill when:
- User says "open a PR", "create a PR", "make a pull request", "submit a PR", "push pr"
- User says "push up a PR", "open a pull request", "send a PR"
- User says "PR this", "ship a PR", "put up a PR"
- User wants the current branch submitted for review

## PR Body Format

Every PR body produced by this skill MUST follow this exact structure — no deviations:

```
<1-2 sentence summary describing what this PR does and why. Plain prose, no headers, no bullets.>

- <Bullet 1: concise, high-level description of one aspect of the change>
- <Bullet 2>
- <Bullet 3>
- <Optional Bullet 4>

<details>
<summary>Focus Areas</summary>

<Always present — tells the reviewer where to actually look, even when the answer is "nothing complicated." Lead with any changed dependency manifest/lock files, in bold, if present. Then any failing --delta-* check from `smell pr`, in bold. Then orient the reviewer to the diff itself, in one of three modes depending on what `smell pr` shows (see Step 1.6/1.7): hotspot mode (real complexity deltas — bullets naming specific functions, each a GitHub permalink, with before/after numbers), new-file mode (the diff is new files with nothing to diff against — one line per file naming what it's for plus a permalink to its "meat" function), or low-complexity mode (modified files, nothing above noise — say so explicitly, then still permalink the 1-2 functions most central to the change).>

</details>

<details>
<summary>Agent Context</summary>

<Full context an agent would need to review or continue this work. Include: relevant file paths, affected components, key decisions made, related issues/PRs, architectural constraints, edge cases handled, and any "why not X" rationale. Be thorough — this section is for machines, not humans.>

</details>
```

**Rules for each section:**

- **Summary**: 1-2 sentences max. State what changed and why it matters. No jargon, no bullets. A non-technical reviewer should understand the intent at a glance.
- **Bullets**: 3-4 items. High-level *what* — not *how*. One complete thought per bullet. Avoid "we", "I", or action verbs like "I added"; keep them declarative ("New retry logic for flaky network calls").
- **Focus Areas** (inside `<details>`): Always included — never omit this section. Generated from dependency-file detection (see Step 1.5) and `smell pr` (see Step 1.6). Lead with dependency file changes, then any failing `--delta-*` check. Past that, pick whichever of the three modes in Step 1.6 fits what `smell` actually showed (hotspot / new-file / low-complexity) and write that mode's content — the section's job is to orient a reviewer to where to look, and "this is a small, low-risk diff" is itself useful orientation, not a reason to say nothing.
- **Agent Context** (inside `<details>`): Dense and specific. Include file paths, function names, key decisions, related issues by number, constraints, known limitations, and any alternatives considered. This section is intentionally collapsed for human readers; write it for an AI agent or senior engineer doing deep review.

## Workflow Steps

### Stacked base branch

When the branch is stacked on another feature branch and that base is supplied (by the user or a calling skill), use it in place of `main`/`master` everywhere below: the commit log, diff, changed-file list, `smell` range and title derivation. Create the PR with `gh pr create --base <branch>`. This keeps lower layers' changes out of this PR.

### Step 1: Gather Branch Context

Run these commands from the user's current working directory:

```bash
# Identify base branch and list commits on this branch
git remote get-url origin 2>/dev/null || echo "(no remote)"
git rev-parse --abbrev-ref HEAD
git log --oneline $(git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null)..HEAD 2>/dev/null || git log --oneline -10

# Full diff for understanding the changes
git diff $(git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null)..HEAD 2>/dev/null || git diff HEAD~1..HEAD

# Names of changed files (used in Step 1.5 to detect dependency file changes)
git diff --name-only $(git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null)..HEAD 2>/dev/null || git diff --name-only HEAD~1..HEAD

# Check if a PR already exists for this branch
gh pr view --json number,title,body,url 2>/dev/null || echo "(no existing PR)"

# Check for project docs
ls CLAUDE.md README.md 2>/dev/null
```

Read `CLAUDE.md` and/or `README.md` if they exist — these provide architectural context for the Agent Context section.

Determine the base branch: prefer `main`, fall back to `master`, then whatever the default is reported by `gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'`.

### Step 1.5: Detect Dependency File Changes

Check the changed-file list from Step 1 against known dependency manifest/lock files:

```
Cargo.toml, Cargo.lock                              (Rust)
package.json, package-lock.json, yarn.lock, pnpm-lock.yaml   (JS/TS)
go.mod, go.sum                                      (Go)
requirements.txt, Pipfile, Pipfile.lock, poetry.lock, pyproject.toml  (Python)
Gemfile, Gemfile.lock                               (Ruby)
pom.xml, build.gradle, build.gradle.kts             (Java/Kotlin)
composer.json, composer.lock                        (PHP)
mix.exs, mix.lock                                   (Elixir)
```

Match by filename regardless of directory depth (e.g. `crates/foo/Cargo.toml` counts). If any matched, note the matched paths for the Focus Areas section (Step 4) — dependency bumps change behavior in ways a diff alone doesn't surface, so they're always worth flagging even when `smell` has nothing to say.

### Step 1.6: Generate Focus Areas with `smell`

If the `smell` CLI is installed, run it scoped to the files the branch actually touched — **not** the whole repo (passing `.` reports every file `smell` can see, burying the diff's own functions under pages of "N unchanged function(s) omitted" for files that never changed):

```bash
BASE=$(git merge-base HEAD <base-branch> 2>/dev/null)
HEAD_SHA=$(git rev-parse HEAD)
CHANGED=$(git diff --name-only "${BASE}..${HEAD_SHA}")
smell pr "${BASE}..${HEAD_SHA}" $CHANGED 2>/dev/null
```

Prefer the `pr` subcommand over `diff` here even though both commits are already known — `smell info diff-pr` explains that `pr` ties the report to an actual review target, which is what a reviewer-facing section needs. `smell info checks` covers the `--delta-*` flags if a swing check is also wanted; none are required by default.

Before composing the Focus Areas section (Step 4), read `smell info review` and `smell info diff-pr` for how to read the table, then classify the output into exactly one of three modes:

- **Hotspot mode** — one or more functions show a real complexity delta (an `unchanged`/`modified` row with before and after both present and the swing above noise), or a newly-`added` function's complexity is itself high. This is the common case `smell info review` already covers: lead with any failing `--delta-*` check in bold, then bullets for the largest deltas and newly-added complex functions, each naming the function explicitly (e.g. "added complexity to `process()`, 8 to 19"). Skip removed functions and small deltas. Never paste the raw table.
- **New-file mode** — the changed files are new (every row is `added`, no `before` value anywhere, because there's nothing to diff against) and nothing in the hotspot sense applies. Don't try to force a complexity narrative onto brand-new code; instead read each new file and write one line per file: what it's for, and a pointer to its "meat" — the function doing the real work, not a test helper or a trivial constructor. Prefer the file's own public entry point(s) (the `pub fn`/`pub struct` a caller would actually reach for) over picking whichever function happens to have the highest complexity number, though that's often the same thing.
- **Low-complexity mode** — files were modified (not just added), and nothing clears the hotspot bar. Say that plainly (e.g. "Low-complexity change — nothing structurally complex here") rather than implying there's nothing to look at, then still name the 1-2 functions most central to the change (the ones carrying the actual new logic, not incidental reformatting) with a permalink each, so the reviewer has a concrete starting point.

A single PR can mix new and modified files — apply new-file mode to the new ones and low-complexity/hotspot mode to the modified ones in the same section rather than forcing one mode for the whole diff.

If `smell` is not installed or the command errors, fall back to doing this by hand from the diff and file list alone: still pick new-file or low-complexity framing based on `git diff --name-only` + `git diff --stat`, and still name the central function(s) by reading the diff — the absence of `smell` removes the complexity *numbers*, not the obligation to orient the reviewer.

### Step 1.7: Link Named Functions to Their Code

Whether a function was named because `smell` flagged it (hotspot mode) or because it was chosen by hand as a file's "meat" or most-central logic (new-file/low-complexity mode), turn its name into a clickable GitHub permalink before writing the Focus Areas bullet — `smell` doesn't track line numbers, so this step is always manual:

1. Get `owner/repo` by parsing it out of the `git remote get-url origin` result from Step 1.
2. Get the commit SHA the PR will point at: `git rev-parse HEAD` (this is the SHA that will exist on the remote once Step 5 pushes).
3. For each named function in a file, find its declaration line in the **new** revision: `git grep -n -w '<function_name>' HEAD -- <path>` and take the first match's line number. (For a method, narrow the search by also grepping the enclosing type name if the function name alone matches multiple lines.)
4. Build the permalink: `https://github.com/<owner>/<repo>/blob/<sha>/<path>#L<line>`
5. Use it as the link target for the function name in the Focus Areas bullet, e.g. `added complexity to [process()](https://github.com/acme/widgets/blob/a1b2c3d/src/pipeline.rs#L42), 8 to 19` instead of a bare backtick mention.

If a line can't be confidently located (ambiguous match, generated file, etc.), fall back to naming the function in backticks without a link rather than guessing — do not link to the wrong line.

### Step 2: Check for an Existing PR

If `gh pr view` succeeds (exit code 0), a PR already exists. In that case:
- Tell the user a PR is already open (show number and URL)
- Ask if they want to **update** the existing PR description instead of creating a new one
- If yes, follow the same draft → confirm → update flow using `gh pr edit`
- If no, stop

### Step 3: Derive the Title

**Single commit on branch:**
Use the first (and only) commit subject verbatim as the title — preserve any issue or ticket reference (e.g., `Fixes #42`, `#42`, `[PROJ-123]`).

**Multiple commits on branch:**
- Use the **first** (oldest) commit subject as the title — this is the commit that established the purpose of the branch and typically contains the issue or ticket reference
- Preserve the commit message as-is, including any issue/ticket prefix
- Read all commit subjects and the full diff to check for topic drift
- If later commits have significantly broadened the scope, append a brief qualifier to the first commit title rather than replacing it

**Title rules:**
- Preserve the first commit message verbatim when possible
- Keep issue/ticket references (e.g., `Fixes #42`, `#42`, `[PROJ-123]`) — they link the PR to the issue
- Under 72 characters; trim only if needed, keeping the issue reference intact
- Specific enough to be meaningful in a changelog

### Step 4: Draft the Description

Write a complete draft using the PR body format above.

**Summary paragraph guidance:**
- Describe what the PR does and the motivation, not the implementation steps
- If the first commit message or branch name contains an issue number, reference it naturally ("Closes #42") in the summary — the issue reference in the PR title (from the first commit) already links the PR to the issue

**Bullets guidance:**
- Derive from the diff and commit list
- Each bullet maps to a distinct logical change, not a file or commit
- Aim for 3 bullets; add a 4th only if there's a genuinely distinct fourth concern

**Focus Areas guidance:**
- Never omit this section, and never leave it as a bare empty `<details>` block — there is always at least a one-line orientation to give.
- If Step 1.5 matched any dependency manifest/lock files, lead with a bold bullet naming them, e.g. **Dependency files changed:** `Cargo.toml`, `Cargo.lock`
- Next, any failing `--delta-*` check, in bold, if one was configured and failed
- Then write according to whichever mode Step 1.6 landed on:
  - **Hotspot mode**: bullets for the largest complexity deltas and newly-added complex functions, formatted per `smell info review` — each function name linked to its GitHub permalink from Step 1.7, with before/after numbers explicit.
  - **New-file mode**: one line per new file — its purpose, then a permalink (from Step 1.7) to the function that's the "meat" of it. Skip files that are pure boilerplate (e.g. a bare `mod.rs`-equivalent that only re-exports) rather than padding the list.
  - **Low-complexity mode**: one explicit sentence that this is a low-complexity change, then permalinks (from Step 1.7) to the 1-2 functions most central to it.
- A diff with both new and modified files gets both new-file and low-complexity/hotspot bullets in the same section, not one mode forced over everything.

**Agent Context guidance:**
- Restate the goal from an engineering perspective
- List key files changed (use the diff to enumerate them)
- Name affected components, modules, or services
- Call out decisions made (e.g., "Chose X over Y because Z")
- Link related issues/PRs by number
- Note edge cases handled or explicitly deferred
- Mention any follow-up work that was intentionally left out of scope

### Step 5: Push and Create

**Ensure the branch is pushed:**
```bash
git push --set-upstream origin $(git rev-parse --abbrev-ref HEAD) 2>/dev/null || git push
```

**Create the PR:**
```bash
gh pr create \
  --title "<title>" \
  --body "<body>"
```

If a base branch other than `main`/`master` is needed, add `--base <branch>`.

**Updating an existing PR:**
```bash
gh pr edit <number> \
  --title "<title>" \
  --body "<body>"
```

Report the PR URL to the user when done.

---

## Error Handling

**Not a git repository:**
```
Current directory is not a git repository.
Please navigate to your project directory first.
```

**No commits ahead of base:**
```
No commits on this branch ahead of <base>. Nothing to PR.
```

**gh CLI not installed:**
```
The gh CLI is not installed. Install it from https://cli.github.com/ then run: gh auth login
```

**Not authenticated:**
```
Not authenticated with the gh CLI. Run: gh auth login
```

**`smell` not installed or errors:**
Not a blocker, and not a reason to skip Focus Areas — fall back to the by-hand orientation described at the end of Step 1.6 (new-file or low-complexity framing from the diff/file list alone, without complexity numbers). A dependency-file bullet from Step 1.5, if any, is unaffected and still included either way.

**No line match when linking a function (Step 1.7):**
Fall back to a bare `` `function()` `` mention with no link rather than guessing a line number.

**Push fails:**
Report the error output to the user. Common causes: no remote configured, authentication issues, or protected branch rules.

**PR create fails:**
Report the error output verbatim. Suggest the user run `gh auth status` and verify remote access.

---

## Example Usage

**Example 1: Single-commit feature branch**
```
User: "Open a PR"

Agent workflow:
1. git log main..HEAD → 1 commit: "Fixes #42 Add dark mode toggle"
2. git diff --name-only main..HEAD → src/theme/config.ts, src/components/Toggle.tsx, package.json, package-lock.json
3. Dependency check (Step 1.5) → package.json/package-lock.json changed
4. smell pr main..HEAD . → Toggle.tsx's render() complexity went 4 to 11
5. git grep -n -w render HEAD -- src/components/Toggle.tsx → line 42; sha = git rev-parse HEAD
6. gh pr view → no existing PR
7. Title: "Fixes #42 Add dark mode toggle" (first commit message preserved as-is)
8. Draft body:
   - Summary: "Adds a dark mode toggle to the settings panel. Users can now switch themes without reloading."
   - Bullets: theme config, Toggle component, persistence via localStorage
   - Focus Areas: "**Dependency files changed:** `package.json`, `package-lock.json`" then "added complexity to [render()](https://github.com/owner/repo/blob/a1b2c3d/src/components/Toggle.tsx#L42) in Toggle.tsx, 4 to 11"
   - Agent Context: file paths, theme system constraints, Closes #42
9. git push --set-upstream origin feature/42-dark-mode
10. gh pr create → https://github.com/owner/repo/pull/58
```

**Example 2: Multi-commit branch with drift**
```
User: "Create a PR"

Agent workflow:
1. git log main..HEAD (oldest → newest) →
   - "#12 Add retry logic to network client"   ← first commit
   - "#12 Fix test flakiness in NetworkClientTest"
   - "#12 Update changelog"
2. Use the first commit subject as title (preserving issue reference)
3. Title: "#12 Add retry logic to network client"
4. Draft body captures all three concerns in bullets
5. push + gh pr create
```

**Example 3: Existing PR found**
```
User: "Push up a PR"

Agent workflow:
1. gh pr view → PR #31 already exists: "Add dark mode"
2. Inform user: "PR #31 is already open (https://github.com/.../pull/31). Updating the description."
3. Draft new description from current diff
4. gh pr edit 31
```

**Example 4: New-file mode (nothing to diff against)**
```
User: "Open a PR"

Agent workflow:
1. git diff --name-only main..HEAD → src/cache/lru.rs (new), src/cache/mod.rs (new), src/cache.rs (modified, adds `pub mod cache;`)
2. smell pr main..HEAD src/cache/lru.rs src/cache/mod.rs src/cache.rs → every row in lru.rs/mod.rs is `added`, no `before` value anywhere — new-file mode for those two, low-complexity mode for cache.rs (one-line mod declaration)
3. git grep -n -w evict HEAD -- src/cache/lru.rs → line 58; permalink built from that + HEAD sha
4. Focus Areas:
   - "`src/cache/lru.rs` is the new LRU eviction policy — the real logic is in [evict()](https://github.com/owner/repo/blob/abc123/src/cache/lru.rs#L58)."
   - "`src/cache/mod.rs` just wires the new cache into the existing store trait — [CacheStore::get()](https://github.com/owner/repo/blob/abc123/src/cache/mod.rs#L12) is the one method worth a look."
   - "Low-complexity change to `src/cache.rs` — just the new `pub mod cache;` declaration."
```

**Example 5: Low-complexity mode (modified files, nothing above noise)**
```
User: "Create a PR"

Agent workflow:
1. git diff --name-only main..HEAD → src/auth/session.rs (modified)
2. smell pr main..HEAD src/auth/session.rs → one function's complexity moved 2 to 3 — below any delta worth a hotspot bullet
3. git grep -n -w refresh_token HEAD -- src/auth/session.rs → line 90
4. Focus Areas: "Low-complexity change — nothing structurally complex here. The one function touched is [refresh_token()](https://github.com/owner/repo/blob/def456/src/auth/session.rs#L90), which now also clears the old token before issuing a new one."
```
