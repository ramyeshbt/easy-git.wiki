# easy-git (`g`) — Git, without the ceremony.

> One smart command that replaces 20 memorized git spells. Works on macOS and Linux, bash 3.2+.

[![Version](https://img.shields.io/badge/version-v1.0.1-00c8ff?style=flat-square)](https://github.com/ramyeshbt/easy-git/releases/tag/v1.0.1)
[![License](https://img.shields.io/badge/license-Apache%202.0-00e89a?style=flat-square)](https://github.com/ramyeshbt/easy-git/blob/master/LICENSE)
[![Bash](https://img.shields.io/badge/bash-3.2%2B-ffb224?style=flat-square)](https://www.gnu.org/software/bash/)
[![Tests](https://img.shields.io/badge/tests-118%20passing-00e89a?style=flat-square)](https://github.com/ramyeshbt/easy-git/actions)

---

## What is easy-git?

**easy-git** is a bash CLI wrapper around git that makes everyday git workflows dramatically faster and more intuitive. It replaces 10–20 memorized git commands with one smart `g` command with intelligent defaults.

```bash
# Instead of this:
git add -A && git commit -m "feat(auth): add login"
git push --set-upstream origin feature/auth

# You do this:
g commit     # interactive conventional commit builder
g push       # auto-sets upstream, warns on protected branches
```

---

## Quick Start

```bash
# 1. Clone and install
git clone https://github.com/ramyeshbt/easy-git.git
cd easy-git
bash install.sh

# 2. Verify
g --doctor

# 3. Use in any git repo
g status
g commit
g push
```

---

## Wiki Pages

| Page | Contents |
|------|----------|
| **[[Commands]]** | Complete reference for all 19 subcommands |
| **[[Installation]]** | Install, update, uninstall |
| **[[Architecture]]** | How the tool works internally |
| **[[Security]]** | Secret detection, branch sanitization, TTY safety |
| **[[Configuration]]** | Environment variables and pass-through |

---

## Command Overview

| Command | Alias | Description |
|---------|-------|-------------|
| `g init` | `g i` | Guided setup wizard |
| `g commit` | `g c` | Interactive conventional commit |
| `g push` | `g p` | Push with auto-upstream |
| `g sync` | `g sy` | Sync with main |
| `g status` | `g s` | Enhanced status with hints |
| `g diff` | `g d` | Diff unstaged / staged / vs-branch |
| `g log` | `g l` | Pretty colored graph log |
| `g branch` | `g b` | Create / switch / delete branches |
| `g squash` | `g sq` | Squash WIP commits |
| `g revert` | `g rv` | Safe undo of a pushed commit |
| `g tag` | `g t` | Release tag management |
| `g undo` | `g u` | Safe undo with preview |
| `g conflict` | `g cf` | Guided conflict resolution |
| `g reflog` | `g rl` | Reflog viewer + recovery |
| `g search` | `g sr` | Search commits and code |
| `g blame` | `g bl` | Enhanced blame |
| `g stash` | — | Named stash management |
| `g clean` | `g cl` | Remove merged branches |
| `g ignore` | `g gi` | Manage .gitignore |
| `g pr` | — | Open/create pull requests |
| `g --doctor` | — | Check dependencies |

---

## Interactive Documentation

A full interactive wiki page with animated terminal demo is available at:
**https://ramyeshbt.github.io/easy-git/**

---

*Authors: [ramyeshbt](https://github.com/ramyeshbt) · Claude Sonnet 4.6 (Anthropic) · Apache 2.0*
