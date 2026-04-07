# Installation

## Requirements

| Requirement | Minimum | Notes |
|---|---|---|
| `bash` | 3.2+ | macOS ships 3.2; Linux typically 5.x |
| `git` | 2.0+ | Any modern version |
| `fzf` | any | **Optional** — enables fuzzy search |
| `gh` | any | **Optional** — enables PR creation |
| `delta` | any | **Optional** — better diff pager |

---

## Install

```bash
git clone https://github.com/ramyeshbt/easy-git.git
cd easy-git
bash install.sh
```

The installer adds `bin/` to your PATH in `~/.bashrc` or `~/.zshrc`. Open a new shell and run:

```bash
g --doctor    # verify everything is working
g --version   # should print: g (easy-git) v1.0.1
```

### Idempotent

Running `bash install.sh` twice is safe — it will not duplicate PATH entries.

---

## Update

```bash
cd easy-git
git pull
# No re-install needed — bin/g is updated in place
```

---

## Uninstall

```bash
bash uninstall.sh
```

This removes the PATH entry from your shell config. It does **not** delete the cloned directory.

---

## Verify the install

```bash
g --doctor
```

Example output:

```
✓  git  — git version 2.53.0
✓  bash — GNU bash, version 5.2.37
○  fzf  — not installed (optional — brew install fzf)
✓  gh   — gh version 2.89.0
✓  Git identity: you <you@example.com>

g version: 1.0.1
```

---

## Optional Dependencies

### fzf — fuzzy finder

Without `fzf`, commands like `g branch` (interactive switch) and `g stash pop` fall back to a numbered list. Install it for the best experience:

```bash
# macOS
brew install fzf

# Ubuntu / Debian
apt install fzf

# Any platform (latest)
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf && ~/.fzf/install
```

### gh — GitHub CLI

Required for `g pr create`, `g pr open`, `g pr status`, `g pr checkout`.

```bash
# macOS
brew install gh

# Ubuntu / Debian
apt install gh

# Windows
winget install GitHub.cli
```

After install, authenticate: `gh auth login`

---

*← [[Home]] | [[Commands]] →*
