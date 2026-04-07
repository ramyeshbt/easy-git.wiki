# Security

easy-git applies defense-in-depth to prevent accidental data loss, credential leakage, and injection attacks.

---

## Zero eval policy

There is no `eval` anywhere in the codebase. Dynamic dispatch uses `case` statements only. Verified by `grep -r 'eval '` in CI on every commit.

---

## Secret detection pre-commit

`g commit` runs `_check_staged_secrets()` before every commit. It scans staged content for known credential patterns and warns before proceeding.

### Detected file patterns

| Pattern | Why |
|---------|-----|
| `.env`, `.env.local` | Environment variable files |
| `.pem`, `.key`, `*_rsa`, `*_dsa` | Private keys |
| `credentials*`, `secrets.*` | Credential files |
| `.p12`, `.pfx`, `.netrc` | Certificate/auth stores |
| `.aws/credentials` | AWS credential file |
| `.docker/config.json` | Docker registry auth |
| `.kube/config` | Kubernetes config |
| `.npmrc`, `terraform.tfvars` | Token-bearing configs |

### Detected content patterns

| Pattern | Example |
|---------|---------|
| AWS access keys | `AKIAIOSFODNN7EXAMPLE` |
| GitHub tokens | `ghp_xxxxxxxxxxxx` |
| GitLab tokens | `glo_xxxx`, `gla_xxxx` |
| npm tokens | `npm_xxxxxxxxxxxx` |
| PyPI tokens | `pypi-xxxxxxxxxxxx` |
| Private key headers | `-----BEGIN RSA PRIVATE KEY-----` |
| Database URIs with credentials | `postgres://user:pass@host/db` |
| JWT tokens | `eyJhbGciOiJIUzI1...` |

---

## Branch name sanitization

User-supplied branch names are passed through a whitelist before any git command runs:

```bash
# Whitelist: alphanumeric + . - / _  only
safe_name=$(echo "$name" \
  | sed 's/[[:space:]]/-/g' \
  | tr '[:upper:]' '[:lower:]' \
  | sed 's/[^a-zA-Z0-9._/\-]//g')
safe_name="${safe_name#-}"      # strip leading -
safe_name="${safe_name#-}"      # strip second - if --
safe_name="${safe_name%.lock}"  # strip .lock suffix (git lock file collision)
```

This prevents:
- Shell metacharacter injection (`$(cmd)`, backticks, `;`, `|`, `&`)
- Flag injection (names starting with `-`)
- `.lock` suffix collision with git's lock files

---

## `--` separator enforcement

All git commands that accept user-supplied refs use `--` to separate options from operands:

```bash
git checkout -- "$file"         # file restore
git branch -d -- "$branch"      # branch delete
git push origin -- "$branch"    # push
git restore -- "$file"          # restore
```

This prevents flag injection via crafted branch or file names.

---

## Protected branch warnings

Pushing directly to protected branches triggers a prominent warning and explicit confirmation:

**Protected by default:** `main`, `master`, `develop`, `release`, `production`, `staging`

```
⚠  You are about to push directly to 'main'
   Direct pushes to protected branches bypass PR review.

? Continue? [y/N]
```

---

## `--force-with-lease` only

No command ever uses `git push --force`. All force-push paths use `--force-with-lease`, which fails if the remote has been updated by someone else since your last fetch — preventing silent overwrites of teammates' work.

---

## TTY-safe I/O

All interactive `read` calls use a `[ -t 0 ]` guard with stdin fallback:

```bash
if [ -t 0 ]; then
  read -r answer </dev/tty
else
  read -r answer   # CI, Docker, piped input
fi
```

Applied consistently to `confirm()`, `prompt_input()`, `fuzzy_select()`, and `undo_last()`. Tested in the suite by piping `echo "y"` to functions.

---

## Non-interactive flag: `--yes` / `-y`

Commands that show a confirmation prompt support `--yes` / `-y` to skip it. This flag is auto-applied when `stdin` is not a TTY (`[ ! -t 0 ] && yes=1`), preventing indefinite hangs in CI pipelines.

Currently supported by: `g undo commit`

---

## Running the security test suite

```bash
bash tests/test_security.sh
```

Covers: branch name injection, flag injection, `.lock` suffix, `--` separator, stash ref validation, protected branch detection.

---

*← [[Architecture]] | [[Configuration]] →*
