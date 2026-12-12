---
name: git-wrapup
description: >
  Wrap up commits, pushes and releases when a project has no local git-wrapup skill.
  Before finishing substantial work or a production deployment, check for unreleased changes
  even on a clean branch. Pair each version bump with a changelog, annotated tag and GitHub Release.
metadata:
  author: cyanheads
  version: "1.4"
  type: workflow
---

## Precedence — check for a local skill first

A project's own `git-wrapup` (`skills/git-wrapup/SKILL.md`, or under `.claude/skills/` / `.agents/skills/`) outranks this one and is followed instead: it names the real gate commands, the version-declaring files, and whether push is part of the release. Look for one before using this.

This skill is the fallback — the standards that hold in every repo, with no project-specific machinery assumed. Anything a framework adds (registry publishes, container images, bundle artifacts) lives in that framework's own skill, never here.

## Before finishing work or deploying

Check the user's request and standing grants for commit, push and release authority. Respect local-only requests, explicit holds and project approval gates. Without commit authority, hand back the diff for review. A request to edit alone grants no git writes.

For a versioned project, compare the working tree and all landed commits with the last release on this line. Check the manifest, changelog, local and remote tags, and GitHub Releases. A clean branch or a successful deploy can still be ahead of the last release.

- Release a completed batch of substantial user-facing changes once. A production deploy of changed behavior qualifies, including a static site or private app. Skip a bump for docs, CI, internal housekeeping or a redeploy of unchanged code alone.
- Every version bump gets a dated changelog entry, an annotated tag and, on GitHub, a published Release. If the bump already landed, verify the release commit and finish only the missing steps. Never bump twice to repair a missing tag or Release.
- Plan the version before deployment so the deployed build and tag agree. If production is already ahead, compare the tagged build with production and redeploy only if the output changed and deployment is authorized.

## Pre-commit gate

A commit means the work is ready, not that the edits are done. Every item true before staging anything:

- [ ] **Work remains** — uncommitted files, unreleased commits or an incomplete release
- [ ] **Work is complete** — no half-finished unit, no TODO placeholder, no "test later"
- [ ] **Nothing that shouldn't ship** — no secrets, `.env` files, keys, or credentials; no large binaries or build output the repo doesn't track by convention; no scratch, debug, or log files
- [ ] **The project's own gates pass** — discover them, don't assume: `package.json` scripts (`check`, `devcheck`, `typecheck`, `lint`, `test`, `build`), a Makefile, or the CI workflow. Run what exists, raw, and read the output — a zero exit with warnings printed is not a clean gate
- [ ] **Simplified** — if the diff is large or spans several files, run the `code-simplifier` skill across it first
- [ ] **No known regressions** — the change doesn't break what worked
- [ ] **Docs current** — surgical updates where the change made a doc wrong; no rewrites of docs that are still accurate

If a gate is red, fix it first — including a failure that predates this session. Starting a wrap-up on a broken tree burns a version number and creates an amend-or-revert mess.

## Steps

### 1. Review the diff

```bash
git branch --show-current   # empty output = detached HEAD
git status
git diff HEAD --stat        # every uncommitted change, staged or not
git diff HEAD               # read the actual content, not just the file list
git ls-files --others --exclude-standard   # new files, which never appear in the diff
git log <last-tag>..HEAD --oneline    # versioned projects: what's already landed
```

**Check the branch first.** Empty output from `git branch --show-current` means a detached HEAD: halt. A branch that doesn't match the project's flow (it releases from a dedicated release branch and you're on `main`, or the reverse) → stop and report before committing anything.

Diff against `HEAD`, not the index: plain `git diff` omits staged changes, so a group staged before wrap-up began (a `git mv`, a hook's output) shows up as a `git status` line to scroll past and nowhere in the review. Whatever is staged is part of what ships and gets grouped in step 2 like everything else.

**Read every untracked file in full.** New files ship through `git add` like any other change, but no diff shows their content, and `git status` collapses a new directory to a single line.

**Ship only finished work no one is still writing.** Uncommitted changes outside the work you were asked to land are candidates, not automatic exclusions: git records no author for them, so judge each from the evidence. A complete, safe change that has sat idle for hours folds in as its own commit. A change this run didn't make, modified in the last few minutes (check mtimes) or visibly half-done, may belong to a session still writing it: leave it uncommitted and report it, since committing it would ship work in progress and leave its writer editing on top of a commit. Anything unsafe or secret-bearing stays out regardless.

With a clean tree and no new commits since the last tag, verify the corresponding GitHub Release before stopping. For a missing release, resume at step 8 after checking the tag and its commit.

### 2. Group by concern

Never `git add -A` into one blob; never one-file-per-commit ceremony. Group the tree by logical concern — a fix and its test are one commit; two unrelated fixes in two files are two commits. For a tree spanning N distinct ideas, expect roughly N commits.

**The file is the atomic boundary.** Never split one file's changes across commits — not with `git add -p`, not by editing the file between commits, not by any other mechanism. When one file serves two concerns it ships whole, in the commit of its dominant concern. If that feels wrong, extract the shared part as its own commit first, then build on it.

**Order the stack foundations first.** An extracted helper or a refactor lands before the feature that uses it, so each commit builds on its own and `git bisect` stays usable.

Stage each group explicitly and commit it by pathspec before moving to the next:

```bash
git add <paths-for-this-concern>
git commit --only <paths-for-this-concern> -m "<subject>" -m "<one-line body>"
```

**Commit by pathspec, never the bare index.** A bare `git commit` commits everything staged, not the paths just added, so anything staged before wrap-up began — or staged concurrently by another session or a hook — rides into the first concern's commit. `--only` takes the named paths' working-tree content and disregards the rest of the index; a pre-staged group stays staged, to be committed as its own concern or reported. Anything still staged at step 6 fails the clean-tree check instead of shipping silently.

### 3. Write the messages

Conventional Commits — `feat|fix|refactor|chore|docs|test|build(scope): message`. Subject around 50 characters as a soft target; longer only when it earns it.

**Every commit carries a body of one or two lines** — uniform across the stack. Never subject-only, never a paragraph. One sentence for the *why* or the load-bearing constraint; a second only if the first genuinely can't carry it.

```
fix: handle empty result sets

Upstream returns 200 with an empty array rather than 404.
```

A body is too long the moment it enumerates the files touched (that's `git show --stat`), walks through how the code works (that's the code), or narrates a mechanism across sentences (that's the changelog).

Rules:
- Commit messages use plain `-m` flags only — no heredoc, no command substitution. Never put a backtick inside a double-quoted `-m`: the shell runs it as command substitution and the span disappears from the message. Tag messages go through a file instead (step 5)
- No `Co-authored-by` or `Generated with` trailers
- No marketing adjectives — "comprehensive", "robust", "enhanced", "seamless", "improved". State the change, not its quality
- Each message stands alone for someone reading `git log` weeks later — no chat context, no option numbers, no "as discussed"
- **No closing keywords in the body.** `Fixes #N` / `Closes #N` close the issue the instant the commit is pushed, before any close-out comment records what shipped. Use bare `(#N)` backlinks; closing is a deliberate later step

### 4. Versioned projects: bump, then release commit on top

Skip steps 4–5 for unversioned projects and batches that need no release. If the intended version is already committed, verify it and resume at the first missing step.

Use the user's version or the project's versioning rules. Otherwise default to a patch for fixes and performance work, a minor for new capabilities, and a major for breaking changes on a stable line. Confirm ambiguous compatibility changes. Update the manifest, README badge and other current version declarations. Search for the old version, preserving historical entries. Regenerate the lockfile if it records the project's own version.

**Changelog.** A project with a `changelog/` directory of per-version files keeps its source of truth there: author `changelog/<major.minor>.x/<version>.md` — frontmatter `summary` (≤350 chars, quoted, single line) plus `breaking` / `security` flags — then regenerate the rollup with the project's `changelog:build` script. `CHANGELOG.md` is generated; never hand-edit it. Format reference: `changelog/template.md` in the project, or the `new-project` skill's `references/changelog.md`. A project with a single hand-maintained `CHANGELOG.md` gets a new dated version section at the top, same section order (Added, Changed, Deprecated, Removed, Fixed, Security), same one-sentence-per-bullet discipline.

Version bump, changelog entry, and regenerated artifacts land in a **single release commit on top of the work stack** — never mixed into a feature commit. Its subject leads with the version: `chore(release): 0.4.2 — <theme>`.

Exception: for a small release that is one cohesive change, the version files may ride with the work in one commit whose subject leads with the version. The failure to avoid is the inverse — a multi-concern diff collapsed into one release commit.

Run the project's gate on the versioned tree and rebuild any affected artifacts before tagging.

### 5. Annotated tag

Check the tag locally and on the remote. Reuse a matching annotated tag at the verified release commit. Stop on a conflicting tag and report both SHAs. Create a missing tag at the release commit, which can predate HEAD when resuming a release.

```bash
git tag -a v<version> --cleanup=whitespace -F <message-file> <release-commit>
```

Write the message to a file outside the repo with the file-writing tool, pass it with `-F`, and delete the file once the tag exists. Markdown passed as a shell argument breaks silently: inside double quotes every backticked span runs as command substitution and vanishes from the release notes, and an apostrophe ends a single-quoted string early.

`--cleanup=whitespace` is load-bearing when the message is markdown: the default (`strip`) deletes `#`-leading lines as comments, silently eating headers. `verbatim` is worse — it skips end-of-message normalization, so with tag signing on, the signature appends flush against the last character, git can't parse it, and the whole signature block publishes into the release body.

The tag is a **headline digest**, not a changelog mirror: a subject line omitting the version (hosts prepend it), flat bullets naming the notable changes with `(#N)` backlinks, one compact grouped bullet for minor/internal items, dependencies on one line naming only what earns it. No section headers, no gates line, no narrative preamble. Depth belongs in the changelog; the tag records existence.

### 6. Verify end state

```bash
git log --oneline -8     # work commits, release commit on top
git status               # clean, apart from changes reported as excluded in step 1
git show v<version> --stat | head -20    # for a release, check the intended commit
```

### 7. Update tracked issues

Check existing comments first. Record what landed and the commit SHAs once per issue. Closing an issue stays a separate, deliberate step.

### 8. Push and verify the release

Follow the user's instructions and the project's standing grants. If a required push or release lacks authorization, identify the pending action. Keep registry publishing, production deployment and visibility changes under their own grants.

Push the intended branch and, for a release, only its version tag. Verify the remote tag resolves to the release commit. On GitHub, check for an existing Release first, including any created by automation. Preserve intentional drafts and prereleases.

For a missing Release, run `gh release create v<version> --verify-tag --notes-from-tag --title "v<version>: <tag subject>"` with the project’s title format. Set the title explicitly because `--notes-from-tag` can leave it blank. Read back the published tag, title, notes and URL with `gh release view v<version>`. Confirm the deployed build if applicable and include the Release URL in the handoff.

**If the push is rejected, never force-push.** For an untagged push, `git pull --rebase`, re-run the gate, and retry. For a tagged release, halt and report instead: rebasing replaces the commits and leaves the tag pointing at one that is no longer on the branch, and moving a tag needs explicit authorization.

## Constraints

- **Never `git stash`** — not for a quick check, not for a clean baseline, not for any reason. Read-only `git diff` / `git show` instead
- **Never destructive** — no `git reset --hard`, `git restore .`, `git clean -f`, `git checkout -- .` without an explicit request
- **Bash git only**
- **Never `--no-verify`** — a failing hook is a red gate. When a pre-commit hook fails, the commit did not happen: fix the cause and commit again, never `--amend`, which would rewrite the previous commit. When a hook reformats files, re-stage those paths before retrying
- **Never git worktrees** — not the shell command, not an agent isolation flag, not an MCP tool
- Never edit a file to shape how its diff will look before staging — that's the signal to rethink the commit structure, not to massage the file
- Never move or delete an existing tag without explicit authorization

## Checklist

- [ ] Commit, push and release scope checked against the request and standing grants
- [ ] Full change since the previous release reviewed, including pushes and production deploys
- [ ] No project-local `git-wrapup` skill that should have been followed instead
- [ ] On the branch the project's flow expects; not a detached HEAD
- [ ] Diff and every untracked file reviewed end-to-end
- [ ] Other writers' recent changes left out and reported; nothing secret-bearing or scratch staged
- [ ] Project gates run raw and green; no hook bypassed
- [ ] Work grouped by concern, foundations first; no file split across commits
- [ ] Every commit has a one-or-two-line body; no trailers, no marketing adjectives
- [ ] For a release, version declarations and dated changelog agree with the release commit
- [ ] Annotated tag resolves to the release commit and the published GitHub Release matches its notes
- [ ] Working tree clean apart from reported exclusions, deployed build verified where applicable
- [ ] Each addressed issue commented with what landed and the commit SHAs
- [ ] Nothing pushed unless the project's flow or the user called for it; no force-push
