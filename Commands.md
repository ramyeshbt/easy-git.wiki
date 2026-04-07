# Command Reference

All commands support `-h` / `--help`. Any unrecognized command is passed directly to `git` — see [[Configuration#pass-through]].

---

## Setup

### `g init` · `g i`

Guided repository setup wizard.

```
g init
```

**Steps:**
1. Set git identity (name + email)
2. Choose default branch name
3. Pick a `.gitignore` template
4. Optionally create a README
5. Make an initial commit

---

## Daily Workflow

### `g commit` · `g c`

Interactive conventional commit builder with secret detection.

```bash
g commit              # interactive builder
g commit --amend      # amend last commit
```

**Conventional commit types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`

**Secret detection** blocks commits containing AWS keys, GitHub tokens, private key headers, `.env` files, database URIs with credentials, and more. See [[Security]].

---

### `g push` · `g p`

Push with automatic upstream detection and protected branch warnings.

```bash
g push                # push current branch, set upstream if needed
g push --force        # force push (uses --force-with-lease)
```

Warns before pushing to `main`, `master`, `develop`, `release`, `production`, or `staging`.

---

### `g sync` · `g sy`

Safely sync with the main branch: stash → fetch → rebase → pop.

```bash
g sync                # sync with default remote's main/master
```

**Flow:**
1. Stash any dirty working tree
2. Fetch from remote
3. Rebase current branch onto main
4. Restore stash

---

### `g status` · `g s`

Enhanced status with context-aware hints.

```bash
g status
```

Shows staged count, unstaged count, untracked count, and a hint for the logical next step.

---

### `g diff` · `g d`

```bash
g diff                # unstaged changes
g diff --staged       # staged changes only
g diff main           # vs. another branch
g diff HEAD~3         # vs. 3 commits ago
```

---

### `g log` · `g l`

Pretty colored graph log — no flags needed.

```bash
g log                 # graph log, all branches
g log --short         # condensed one-liner format
```

---

## Branching & History

### `g branch` · `g b`

Create, switch, or delete branches. Uses `fzf` for interactive fuzzy switching if available.

```bash
g branch                       # interactive switch (fuzzy if fzf available)
g branch feature/payments      # create and switch
g branch -d feature/old        # delete merged branch
g branch -D feature/force      # force delete
g branch -m new-name           # rename current branch
```

---

### `g squash` · `g sq`

Squash all WIP commits ahead of main into a single clean commit.

```bash
g squash               # interactive — shows commits, asks for new message
```

> ⚠ Rewrites history. Only use on private/feature branches before merging.

---

### `g revert` · `g rv`

Undo a pushed commit safely by creating a new revert commit (does not rewrite history).

```bash
g revert               # revert HEAD
g revert abc1234       # revert a specific commit
```

---

### `g tag` · `g t`

Create, list, delete, and push annotated release tags.

```bash
g tag                         # list all tags
g tag v1.2.0                  # create annotated tag (prompts for message)
g tag v1.2.0 -m "Stable"      # create with inline message
g tag --push v1.2.0           # push tag to remote
g tag -d v1.2.0               # delete local tag
```

---

## Fixes & Recovery

### `g undo` · `g u`

Safe undo with preview — always shows what will happen before doing it.

```bash
g undo                    # interactive menu — pick what to undo
g undo commit             # undo last commit, keep changes unstaged (mixed reset)
g undo commit --soft      # undo last commit, keep changes staged
g undo commit --hard      # undo last commit, discard all changes (irreversible)
g undo commit --yes       # skip confirmation (auto-applied in non-TTY environments)
g undo push               # undo last push (force-with-lease)
g undo file <path>        # discard uncommitted changes to one file
```

---

### `g conflict` · `g cf`

Guided merge conflict resolution. Handles all three in-progress states: merge, rebase, cherry-pick.

```bash
g conflict                       # show conflicted files + options
g conflict edit <file>           # open file in $EDITOR
g conflict resolve <file>        # mark file as resolved (git add)
g conflict abort                 # abort the current merge/rebase/cherry-pick
```

---

### `g reflog` · `g rl`

Show the reflog with a recovery wizard for lost commits or deleted branches.

```bash
g reflog                  # show reflog entries
g reflog --recover        # guided wizard: pick what to recover
```

---

## Research & Housekeeping

### `g search` · `g sr`

Search commit messages and code changes across history.

```bash
g search "OAuth"              # search commit messages
g search --code "secret_key"  # search code changes (added/removed lines)
g search --author "Jane"      # filter by author
```

---

### `g blame` · `g bl`

Enhanced git blame with author and date context.

```bash
g blame src/auth.sh           # who wrote each line
g blame src/auth.sh -L 10,20  # specific line range
```

---

### `g stash`

Named stash management.

```bash
g stash save "WIP: payment form"   # save with a name
g stash list                        # list all stashes
g stash pop                         # pop most recent (interactive if fzf)
g stash pop stash@{0}               # pop specific stash
g stash show stash@{0}              # show diff of a stash
g stash drop stash@{0}              # delete a stash
```

---

### `g clean` · `g cl`

Remove merged branches and branches whose remote is gone.

```bash
g clean               # show merged/gone branches, confirm before deleting
g clean --dry-run     # preview what would be deleted
```

---

### `g ignore` · `g gi`

Add and manage `.gitignore` entries.

```bash
g ignore node_modules         # add a pattern
g ignore .env                 # add a file
g ignore --list               # show current .gitignore
```

---

### `g pr`

Open or create GitHub pull requests. Requires `gh` CLI.

```bash
g pr create           # create PR for current branch
g pr open             # open current branch's PR in browser
g pr status           # show CI status for current PR
g pr checkout 42      # checkout PR #42 locally
```

---

### `g --doctor`

Check all dependencies and git identity configuration.

```bash
g --doctor
```

---

*← [[Installation]] | [[Architecture]] →*
