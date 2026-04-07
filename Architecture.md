# Architecture

## Overview

easy-git has a single entry point (`bin/g`) that routes each subcommand to a dedicated script in `lib/`. Every script sources `lib/core.sh` for shared utilities — colors, prompts, TTY detection, and dry-run support.

```
User types: g commit
     │
     ▼
  bin/g                    ← entry point, dispatch table
     │
     ▼
  lib/commit.sh            ← subcommand implementation
     │
     ▼
  lib/core.sh              ← colors, confirm(), prompt_input(), run_cmd()
     │
     ▼
  git commit ...           ← underlying git command
```

---

## Directory Structure

```
easy-git/
├── bin/
│   └── g                  # Entry point — routes subcommands
├── lib/
│   ├── core.sh            # Shared: colors, helpers, TTY-safe I/O
│   ├── commit.sh          # g commit
│   ├── push.sh            # g push
│   ├── sync.sh            # g sync
│   ├── branch.sh          # g branch
│   ├── diff.sh            # g diff
│   ├── log.sh             # g log
│   ├── status.sh          # g status
│   ├── undo.sh            # g undo
│   ├── revert.sh          # g revert
│   ├── squash.sh          # g squash
│   ├── tag.sh             # g tag
│   ├── conflict.sh        # g conflict
│   ├── stash.sh           # g stash
│   ├── clean.sh           # g clean
│   ├── search.sh          # g search
│   ├── blame.sh           # g blame
│   ├── reflog.sh          # g reflog
│   ├── ignore.sh          # g ignore
│   └── pr.sh              # g pr
├── tests/
│   ├── run_tests.sh       # Test runner
│   ├── helpers.sh         # setup_repo(), assert_*()
│   ├── test_branch.sh
│   ├── test_commit.sh
│   ├── test_undo.sh
│   └── ...
├── install.sh             # Adds bin/ to PATH
├── uninstall.sh
└── CLAUDE.md              # Development rules and conventions
```

---

## Key Design Decisions

### Single entry point

`bin/g` contains only a dispatch table. Adding a subcommand is two steps:

1. Create `lib/<name>.sh` with a `main_<name>()` function
2. Add one `case` arm to `bin/g`

### lib/core.sh is the only shared dependency

Every lib script sources `core.sh` and nothing else. This prevents circular dependencies and keeps each subcommand self-contained.

### No global state

Each subcommand is a standalone function call. There are no global variables mutated between commands.

### Graceful degradation

```bash
# fzf available → fuzzy interactive picker
# fzf absent   → numbered list with read
if command -v fzf &>/dev/null && [ -t 0 ]; then
  printf '%s\n' "${items[@]}" | fzf ...
else
  # numbered fallback
fi
```

### TTY-safe I/O

All `read` calls check `[ -t 0 ]` before reading from `/dev/tty`, with a stdin fallback for CI and non-interactive environments:

```bash
if [ -t 0 ]; then
  read -r answer </dev/tty
else
  read -r answer   # reads from stdin (pipes, CI)
fi
```

### Dry-run support

```bash
G_DRY_RUN=1 g sync     # prints [dry-run] git ... without executing
```

Implemented in `run_cmd()` in `core.sh`:

```bash
run_cmd() {
  if [ "${G_DRY_RUN:-0}" = "1" ]; then
    echo -e "${DIM}[dry-run]${RESET} $*"
  else
    "$@"
  fi
}
```

### Bash 3.2+ compatibility

macOS ships bash 3.2. The codebase avoids:
- `${var,}` / `${var^^}` case conversion (bash 4+) — uses `tr` instead
- `declare -A` associative arrays (bash 4+)
- `readarray` / `mapfile` (bash 4+)

Verified by ShellCheck and CI on every commit.

---

## Adding a New Subcommand

```bash
# 1. Create lib/mycommand.sh
cat > lib/mycommand.sh << 'EOF'
#!/usr/bin/env bash
# lib/mycommand.sh — g mycommand: short description
source "$(dirname "${BASH_SOURCE[0]}")/core.sh"

main_mycommand() {
  require_git_repo
  case "${1:-}" in
    -h|--help) usage_mycommand; return 0 ;;
  esac
  # ... implementation
  success "Done!"
}

usage_mycommand() {
  cat <<HELP
g mycommand — short description

USAGE
  g mycommand [options]

FLAGS
  -h, --help    Show this help
HELP
}
EOF

# 2. Register in bin/g dispatch table (one line):
#   mycommand|my)  source "$LIB/mycommand.sh"; main_mycommand "$@" ;;

# 3. Add tests
# 4. Run: bash tests/run_tests.sh
```

---

*← [[Installation]] | [[Security]] →*
