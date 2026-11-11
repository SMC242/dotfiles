---
name: to-pr
description: >
  Writes a PR description to ./pr-desc.md for the current branch, in Simplified
  Technical English (ASD-STE100), with three sections: Overview, Changes,
  Breaking Changes, plus a See also section for linked issues. Asks the user
  for an optional Motivation to nest under Overview. Diffs against a base ref
  (explicit arg, or inferred when not given) rather than the whole branch
  history. Looks up linked GitHub issues (including cross-repo parent/sub-issue
  trees) and adds "Closes owner/repo#N" lines in See also for the ones this
  diff actually completes. Use when the user says "/to-pr", "write a PR
  description", "create a PR description for this branch", or asks to update
  pr-desc.md after a rebase, reset, or amend. Optional arg: the base
  branch/ref to diff against (e.g. "dev", "feat/contractor-implementation").
---

Output file: `./pr-desc.md` at the repo root, unless the user names a
different path. This skill only ever writes that file and reads from git/gh —
it never pushes, comments, closes, or reopens anything on GitHub. If asked to
reference an issue, add a `Closes owner/repo#N` line in the file; don't call
`gh issue close`/`reopen` unless the user explicitly asks for that as a
separate action.

## 1. Ask for motivation

Before doing any git/gh work, ask the user directly: "Is there a motivation
or background for this work you want recorded (e.g. an incident, a decision,
context that isn't evident from the diff)? Leave blank to skip it." Don't
guess at motivation from commit messages or issue text — this sub-section is
only for what the user explicitly gives you.

If they give a real answer, it becomes a `### Motivation` sub-section nested
under `## Overview` (see step 4). If they decline, give a blank/empty answer,
or say there isn't one, omit the sub-section entirely — don't write
"None provided" or similar filler.

## 2. Resolve the base ref

This is the step most likely to go wrong — get it right before writing
anything.

- If the user names a ref (a branch, "dev", "main", another feature branch in
  a stack), use it exactly. Fetch it first if it's a remote branch
  (`git fetch origin <branch>`).
- Otherwise, don't assume `main` is current. Repos can have a long-lived
  integration branch (`dev`) that's far ahead of `main`, and a branch can be
  one entry in a stack whose real base is another feature branch, not the
  trunk at all. Check, in order:
  1. Does the current branch have an upstream (`git rev-parse --abbrev-ref
     --symbolic-full-name @{u}`)? Use that.
  2. Does `git branch --show-current` look like it's stacked (name implies a
     variant of another local branch, e.g. `feat/x-fix-y` beside `feat/x`)? If
     a plausible parent branch exists locally, diff against it and sanity
     check: the commit list (`git log <candidate>..HEAD --oneline`) should be
     a small, coherent set of new commits, not the whole feature's history.
  3. Otherwise try the repo's default branch (`gh repo view --json
     defaultBranchRef`) and a `dev` branch if one exists, fetching both and
     comparing `git log <ref>..HEAD --oneline` — pick whichever gives a short,
     recent, relevant commit list over one that replays the entire project
     history.
  4. If more than one candidate gives a plausible-looking diff, or none does,
     ask the user rather than guessing.
- State which ref you diffed against in your reply so the user can correct
  it.

## 3. Read the actual diff

Don't infer scope from `git log --oneline` across the whole repo — that can
include hundreds of unrelated historical commits if the branch has a messy
history (rebases, old demo commits, etc). Scope everything to the resolved
base:

```
git log <base>..HEAD --oneline
git diff <base>..HEAD --stat
git log <base>..HEAD --reverse -p -- . ':!pnpm-lock.yaml' ':!package-lock.json'
```

Read the actual patch content for each changed file, not just the stat —
the description must describe what the code does, not guess from file names.

## 4. Find the relevant issue(s)

Only do this if the user asks for `Closes` lines, names an issue, or it's
obvious from commit messages / branch name that this work tracks a specific
issue.

- Issues can live in a different repo than the one you're in (e.g. a backend
  API repo tracking a frontend issue with a `fe` label, or vice versa).
  Check both the current repo and any sibling repo the project talks to.
- Look for a parent/child issue structure before assuming a single issue
  covers everything:
  - `gh api graphql` with `issue(number: N) { subIssues(first: 50) { nodes {
    number title state } } }` lists native sub-issues.
  - The same query's `parent { number title }` on a candidate child issue
    finds its actual parent — don't trust issue text alone ("Part of #X") to
    identify the parent; two issues can share a title or an issue can
    informally reference one number in prose while its real GitHub parent
    link points somewhere else entirely. Verify with `parent`, not grep.
  - A repo can have near-duplicate issues with the same title in different
    repos (a backend epic and a frontend tracking issue mirroring it) — read
    each one's body before assuming which is the real parent of a given
    sub-issue.
- For each candidate issue, check its own checklist/acceptance criteria
  against the diff you actually read in step 2. Only add a `Closes` line for
  an issue whose criteria the diff verifiably satisfies. If an issue is only
  partially done, say so to the user and leave it out of the `Closes` list —
  let them decide whether to add it anyway rather than silently deciding
  either way.
- Don't add a `Closes` line for an issue that's already closed by other work
  (e.g. a backend sub-issue closed by a backend PR) unless this diff is what
  actually closes it.

## 5. Write pr-desc.md

Format:

```markdown
# <Short Title>

## Overview

<2-4 sentences: what this does and why.>

### Motivation

<Only when the user gave a real answer in step 1 — written up in their own
words, tightened to ASD-STE100. Omit this whole sub-section, heading
included, when they gave nothing.>

## Changes

- <one bullet per distinct change, grounded in the diff you read, not the
  commit message alone>

## Breaking Changes

<"None." with one line on why (e.g. new fields are optional with defaults),
or a list of what breaks and what consumers must change.>

## See also

Closes owner/repo#N
Closes owner/repo#M
```

Omit the "See also" section entirely when there are no `Closes` lines to add.

Write in Simplified Technical English (ASD-STE100): short sentences, one
instruction or fact per sentence, active voice, plain approved-word
vocabulary, consistent terms for the same concept throughout (don't vary
wording for the same thing between bullets). Keep it concise — this is a
summary for reviewers, not a design doc.

## 6. Updating after the branch changes

If the user reports the branch changed (reset, rebase, amend, new commits)
and asks to update the description: re-run steps 2-3 against the *same* base
ref as before unless told otherwise, diff the new commit range, and edit only
the parts of `pr-desc.md` that changed — don't regenerate the whole file from
scratch if most of it still holds. Say plainly what dropped out or got added
(e.g. "the reset dropped the two Docker fix commits; feature commits are
unchanged"). Leave an existing `### Motivation` sub-section alone on an
update — don't re-ask unless the user brings it up themselves.
