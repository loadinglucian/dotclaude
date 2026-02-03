---
description: Git workflow commands (commit, push, sync, ship)
allowed-tools: Bash(git:*), Bash(gh:*)
model: sonnet
---

# Git Workflow Automation

Handles branch management, commits, PRs, and repository sync with Conventional Commits format.

## Examples

### Example: Commit

**user:** "/git commit"

**assistant:** "I'll analyze your changes and group them into independent branches that can be reviewed separately. Let me propose the groupings for your confirmation."

### Example: Push

**user:** "/git push"

**assistant:** "I'll push the branch and create a PR on GitHub."

### Example: Sync

**user:** "/git sync"

**assistant:** "I'll rebase on upstream, update tracked branches, and delete stale branches."

### Example: Ship

**user:** "/git ship"

**assistant:** "I'll commit, push, create/merge PR, and sync—full end-to-end workflow."

## Dispatch

Parse `$ARGUMENTS` to determine which subcommand to run:

| Argument        | Action                       |
| --------------- | ---------------------------- |
| `commit`        | Jump to "Subcommand: commit" |
| `push`          | Jump to "Subcommand: push"   |
| `sync`          | Jump to "Subcommand: sync"   |
| `ship`          | Jump to "Subcommand: ship"   |
| (empty/unknown) | Output usage help below      |

```
Usage: /git <subcommand>

Subcommands:
  commit  Group changes into independent branches for isolated review
  push    Push branch and open PR on GitHub
  sync    Rebase sync with remote, update branches, delete gone branches
  ship    Full pipeline: commit → push → merge → sync
```

---

## Subcommand: commit

Create branches and commits based on working tree changes, grouping independent changes into separate branches for isolated review.

### Step 1: Analyze

Run `git status` to see:

- Modified files (staged and unstaged)
- Untracked files
- Deleted files

Read changed files to understand their purpose and relationships.

### Step 2: Group

Categorize changes into **independent change sets**—groups that can be reviewed and merged separately.

**Grouping criteria (in order of priority):**

1. **Semantic purpose:** Files that implement the same feature, fix, or enhancement belong together
2. **Conventional type:** Changes naturally align with commit types (docs, feat, fix, etc.)
3. **Dependency:** Files that must change together to maintain consistency

**Independence test:** Could this group be merged without the others? If yes, it's a valid group.

**Single group scenarios:** If all changes serve one purpose, create one branch (standard behavior).

### Step 3: Confirm

> **IMPORTANT**
>
> Do NOT create any branches until user explicitly approves the groupings.

Present proposed groupings with branch names:

```
## Proposed Change Sets

### Group 1: {description}
Branch: {proposed_branch_name}
Type: {conventional_type}
Files:
- {file_path}
- {file_path}

### Group 2: {description}
Branch: {proposed_branch_name}
Type: {conventional_type}
Files:
- {file_path}

---

Ready to create {N} branches. Proceed? (yes / adjust / combine all)
```

**Wait for explicit user response:**

- **"yes" / "proceed" / "looks good":** Continue to Step 4
- **Adjustment request:** Re-group as requested, present again
- **"combine all" / "single branch":** Merge all groups into one branch
- **No response / unclear:** Ask for clarification, do not proceed

### Step 4: Execute

For each group, starting from main:

1. **Branch:** Create feature branch using Conventional Commit prefix
2. **Stage:** Add only files belonging to this group
3. **Commit:** Create commits with Conventional Commits format
4. **Return:** Switch back to main for next group

**Branch naming:**

| Type      | Use Case                             |
| --------- | ------------------------------------ |
| feat/     | New feature                          |
| fix/      | Bug fix                              |
| docs/     | Documentation only                   |
| style/    | Formatting, no logic change          |
| refactor/ | Code restructure, no behavior change |
| perf/     | Performance improvement              |
| test/     | Adding/updating tests                |
| build/    | Build system, dependencies           |
| ci/       | CI/CD configuration                  |
| chore/    | Maintenance tasks                    |
| revert/   | Reverting previous commit            |

Keep branch names short (≤ 50 chars) yet informative.

**Commit format:**

- Keep titles short (≤ 72 chars), imperative, no trailing period
- Body (optional): explain motivation, context
- Use BREAKING CHANGE: for breaking changes

Do not push, pull, or rebase.

### Step 5: Verify

Run `git status` to confirm:

- Working tree is clean
- No untracked files remain
- No modified files remain

If anything is left uncommitted, determine which group it belongs to and add additional commits.

### Step 6: Report

Output using Commit Report format below.

### Commit Report

```
## Commit Complete

| Metric          | Value   |
| --------------- | ------- |
| Branches        | {count} |
| Total commits   | {count} |
| Total files     | {count} |
| Current branch  | main    |

### Branches Created

#### {branch_name}
- `{hash}`: {message}
- Files: {file_list}

#### {branch_name}
- `{hash}`: {message}
- Files: {file_list}

### Working Tree

{Clean | Issues remaining}

### Next Steps

Run `/git push` on each branch to create PRs:
- `git checkout {branch_1} && /git push`
- `git checkout {branch_2} && /git push`
```

---

## Subcommand: push

Push branch and open a PR on GitHub.

### Step 1: Push

Push the current branch to origin with tracking (`-u` flag).

Do not force push.

### Step 2: Check PR

Check for existing pull request:

```bash
gh pr list --head <current-branch> --json number,url
```

### Step 3: Create or Report

**If PR exists:** Output the existing PR URL and confirm pushed changes are added.

**If no PR exists:** Create a pull request:

```bash
gh pr create --title "<title>" --body "<body>"
```

**Title:** Use Conventional Commits format matching branch prefix (≤ 72 chars, imperative, no trailing period).

**Body:** Generate concise summary from commits:

- Brief description of what changed
- Key implementation details (if relevant)

**Base branch:** Target `main` unless branch name suggests otherwise.

### Step 4: Report

Output using Push Report format below.

### Push Report

```
## Push Complete

| Metric         | Value                            |
| -------------- | -------------------------------- |
| Branch         | {branch_name}                    |
| Commits pushed | {count}                          |
| PR Status      | {Created \| Updated \| Existing} |
| PR URL         | {url}                            |
```

---

## Subcommand: sync

Sync with remote using rebase, update all tracked branches, and delete branches with deleted upstreams.

### Step 1: Status

Check current branch and status:

```bash
git status
```

Determine:

- Current branch name
- Whether branch has upstream tracking
- Modified files (staged and unstaged)
- Untracked files

If no upstream tracking branch, skip to Phase 2.

### Step 2: Stash

If there are any modified or untracked files:

```bash
git stash push --include-untracked -m "Auto-stash for sync"
```

Remember stash state for later restoration.

### Step 3: Fetch

Fetch with prune:

```bash
git fetch --prune
```

This fetches latest and removes dead remote-tracking references.

### Step 4: Update Branches

Find all local branches with upstream tracking:

```bash
git branch -vv
```

For each branch (except current) that can be fast-forwarded:

```bash
git fetch origin remote_branch:local_branch
```

Skip branches requiring merge (not fast-forward).

### Step 5: Rebase

Rebase current branch on its upstream:

```bash
git rebase
```

**If conflicts:**

1. Abort: `git rebase --abort`
2. Restore stash if applicable: `git stash pop`
3. Inform user and exit with failure

### Step 6: Restore

If stashed earlier:

```bash
git stash pop
```

**If conflicts:** Inform user stash needs manual resolution and exit.

### Step 7: Switch Main

If not already on main:

```bash
git checkout main
```

(Try `master` if `main` doesn't exist)

### Step 8: Cleanup

Delete all local branches whose upstream is `[gone]`:

```bash
git for-each-ref --format '%(refname:short) %(upstream:track)' refs/heads | while read branch track; do
  if [ "$track" = "[gone]" ]; then
    git branch -D "$branch"
  fi
done
```

Track deleted branches for report.

### Step 9: Report

Output using Sync Report format below.

### Sync Report

```
## Sync Complete

| Metric           | Value            |
| ---------------- | ---------------- |
| Current branch   | {branch_name}    |
| Branches updated | {count}          |
| Branches deleted | {count}          |
| Stash            | {Applied \| N/A} |

### Deleted Branches

- {branch_name} (upstream gone)

### Remaining Branches

{Output of `git branch -vv`}
```

---

## Subcommand: ship

Complete end-to-end workflow: commit → push → merge → sync.

**Scope:** Ships the current branch only. For multi-branch workflows (from `/git commit` grouping), ship each branch separately or use `/git push` to create PRs for manual review.

### Step 1: Commit Phase

If on main with uncommitted changes:

1. Analyze changes for grouping
2. If multiple independent groups exist, present them and ask user:

> **IMPORTANT**
>
> Do NOT proceed until user explicitly chooses an option.

```
Multiple independent change sets detected:
- Group 1: {description} ({N} files)
- Group 2: {description} ({N} files)

How would you like to proceed?
1. Ship all as one branch (faster, less granular)
2. Ship first group only, leave others uncommitted
3. Abort - run `/git commit` first to review groupings
```

If already on a feature branch, commit any uncommitted changes to current branch.

### Step 2: Push Phase

Execute Subcommand: push protocol:

1. Push branch with tracking
2. Check for existing PR
3. Create PR if needed

### Step 3: Merge Phase

Merge the PR and delete the remote branch:

```bash
gh pr merge <number> --squash --admin --delete-branch
```

### Step 4: Sync Phase

Execute Subcommand: sync protocol:

1. Fetch with prune
2. Switch to main
3. Update main: `git pull --rebase`
4. Delete merged local branches

### Step 5: Report

Output using Ship Report format below.

### Ship Report

```
## Ship Complete

| Phase  | Status                  |
| ------ | ----------------------- |
| Commit | {count} commits created |
| Push   | Branch pushed           |
| PR     | {url}                   |
| Merge  | Squashed to main        |
| Sync   | Cleaned up              |

### Summary

- **Branch:** {branch_name}
- **Commits:** {count}
- **PR:** {url}
- **Merged to:** main

### Remaining Branches

{List any unshipped branches from `/git commit` grouping, or "None"}
```

---

## Standards

- Use Conventional Commits format for branches and messages
- Create cohesive, independently meaningful commits
- Never leave uncommitted changes after `/git commit`
- Generate concise PR descriptions from commit messages
- Squash merge for clean history
- Delete remote branch after merge (merged branches don't linger)

## Constraints

- Never push to main/master directly
- Never force push
- Never use interactive flags (`-i`)
- Do not commit sensitive files (.env, credentials.json, etc.)
- Do not modify git config
- Do not skip hooks (`--no-verify`, `--no-gpg-sign`)
