# Configuration

## Environment Variables

Control tool behavior with shell environment variables — no config file needed.

| Variable | Effect | Example |
|---|---|---|
| `G_DRY_RUN=1` | Preview all commands without executing — prints `[dry-run] git …` | `G_DRY_RUN=1 g sync` |
| `G_NO_COLOR=1` | Disable color output (auto-disabled when stdout is not a TTY) | `G_NO_COLOR=1 g log` |
| `VERBOSE=1` | Verbose output in the test runner | `VERBOSE=1 bash tests/run_tests.sh` |

### G_DRY_RUN

Useful for validating what `g sync` or `g push` would do inside a CI job without modifying the remote:

```bash
G_DRY_RUN=1 g sync
# → [dry-run] git stash
# → [dry-run] git fetch origin
# → [dry-run] git rebase origin/main
# → [dry-run] git stash pop
```

### G_NO_COLOR

Color is automatically disabled when stdout is not a TTY (e.g. when piping output to `grep` or a file). Set `G_NO_COLOR=1` to force-disable it in all cases.

---

## Pass-through

Any command that easy-git doesn't recognize is passed directly to `git`. You never lose access to the full git surface area.

```bash
g cherry-pick abc123     # → git cherry-pick abc123
g bisect start           # → git bisect start
g rebase -i HEAD~5       # → git rebase -i HEAD~5
g worktree list          # → git worktree list
g submodule update       # → git submodule update
g diff HEAD~3            # → git diff HEAD~3
g stash show -p          # → git stash show -p
```

> **Zero lock-in:** easy-git is purely additive. Every git command you already know keeps working as-is.

---

## Output conventions

All subcommands follow consistent output formatting from `lib/core.sh`:

```bash
# Success
echo -e "${GREEN}✓${RESET} Committed: $message"

# Info / next step
echo -e "${CYAN}→${RESET} Run 'g push' to push your changes"

# Warning
echo -e "${YELLOW}⚠${RESET} No staged files — staging all tracked changes"

# Error (to stderr)
echo -e "${RED}✗${RESET} Not a git repository" >&2
```

---

## Shell compatibility

| Shell | Supported |
|---|---|
| bash 3.2+ (macOS default) | ✓ |
| bash 4.x / 5.x (Linux) | ✓ |
| zsh (install.sh patches PATH) | ✓ |
| fish / sh / dash | ✗ |

The tool must be sourced from `bash`. The installer patches `~/.bashrc` or `~/.zshrc` to add `bin/` to PATH, but the scripts themselves require bash.

---

*← [[Security]] | [[Home]] →*
