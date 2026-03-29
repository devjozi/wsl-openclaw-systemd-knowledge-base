# WSL Systemd and OpenClaw Knowledge Base

Prepared on 2026-03-29 UTC.

This repository packages one verified troubleshooting case into reusable material for future GitHub issues, forum answers, documentation patches, research notes, or article drafts.

## Short answer

If `openclaw gateway install` fails on Ubuntu under WSL with:

```text
Gateway install failed: Error: systemctl not available; systemd user services are required on Linux.
```

and `/etc/wsl.conf` already contains:

```ini
[boot]
systemd=true
```

the problem may still be the Windows host, not the Ubuntu distro.

In the verified case documented here:

- Ubuntu was already configured correctly.
- WSL was running on Windows build `10.0.21996.1`.
- Ubuntu still booted with `init` as PID 1.
- The first official WSL release with `systemd` support, `0.67.6`, could not be installed because it requires Windows build `10.0.22000.0` or newer.

That means there was no safe Ubuntu-only fix. The real fix path was a Windows upgrade followed by a Store/MSIX WSL upgrade.

## Status

- Problem state at capture time: unresolved on the current host
- Root cause status: confirmed
- Safe backup created before any host upgrade: yes

## Repository layout

- `docs/incident-summary.md`: compact case summary
- `docs/faq.md`: publication-ready answers to likely questions
- `docs/root-cause-analysis.md`: evidence-based reasoning
- `docs/troubleshooting-runbook.md`: step-by-step verification and remediation flow
- `docs/public-article-draft.md`: longer article-style writeup
- `docs/contribution-angles.md`: suggested public contribution formats
- `docs/source-links.md`: primary references
- `PUBLISHING.md`: release checklist for GitHub and article reuse
- `CONTRIBUTING.md`: rules for keeping the public repo sanitized

## Safe usage

This repo is intentionally sanitized for publication. Machine-specific evidence, raw logs, and local backup paths should stay in a separate private archive and not be committed here.

## Publication target

- Intended public URL: `https://github.com/devjozi/wsl-openclaw-systemd-knowledge-base`
- Intended branch: `main`

## Current bottom line

`openclaw gateway install` will not succeed on the captured host until Windows is upgraded to build `22000` or newer and WSL is updated to a `systemd`-capable Store/MSIX release.
