# Publishing Checklist

Use this checklist before turning this repository into a public GitHub repository, issue comment, blog post, or article source set.

## 1. Re-check sensitive details

Review and generalize as needed:

- Windows username
- hostname
- local filesystem paths
- exact timestamps if they are unnecessary
- unrelated installed package names

## 2. Decide what stays private

Good candidates to keep private:

- raw logs
- raw event log extracts
- full local backup paths
- machine-specific inventory details

Good candidates to publish:

- root cause
- compatibility finding
- minimum Windows build requirement
- verification commands
- safe remediation path

## 3. Choose a license

This public repo is prepared for documentation-style reuse under `CC BY 4.0`. If your publication target needs a different license, change it before pushing.

## 4. Keep the story evidence-based

When publishing, retain this order:

1. exact error
2. distro configuration check
3. PID 1 verification
4. Windows build verification
5. official WSL package compatibility result
6. conclusion

## 5. Suggested GitHub push flow

```powershell
cd <repo-dir>
git remote add origin https://github.com/devjozi/wsl-openclaw-systemd-knowledge-base.git
git push -u origin main
```

## 6. Suggested contribution targets

- OpenClaw issue tracker or documentation
- WSL community discussions
- Stack Overflow answers
- technical blog posts
- research notes on host-guest dependency failures

## 7. Private archive rule

Keep raw logs, private notes, and full local backup paths outside this repo. If a future case needs evidence retention, store it in a sibling private archive rather than under version control here.
