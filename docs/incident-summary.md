# Incident Summary

## Problem

On 2026-03-29, `openclaw gateway install` failed inside Ubuntu on WSL with the message:

```text
Gateway install failed: Error: systemctl not available; systemd user services are required on Linux.
```

## Environment

- Host OS: Windows 10 Pro, build `10.0.21996.1`
- WSL mode: WSL 2
- Distro: Ubuntu 24.04.4 LTS
- OpenClaw version reported by the CLI: `2026.3.24-beta.2`
- System Node: `v18.19.1`
- OpenClaw-selected Node runtime: `v24.13.0` under `nvm`

## Key findings

- `/etc/wsl.conf` already had `[boot]` and `systemd=true`.
- After `wsl --shutdown`, Ubuntu still booted with `init` as PID 1.
- `systemctl` existed, but `systemctl --user` was offline because `systemd` was not PID 1.
- `wsl --version` was not supported by the inbox `wsl.exe`.
- Newer Microsoft WSL packages could not be applied successfully.
- The first official `systemd`-capable WSL release, `0.67.6`, explicitly required host OS version `10.0.22000.0` or newer.

## Root cause

The Ubuntu distro was not the limiting factor. The Windows host build was too old for the official `systemd`-capable WSL runtime.

## Safe conclusion

There was no safe Ubuntu-only fix. The required remediation path is:

1. Upgrade Windows to build `22000` or newer.
2. Upgrade WSL to a Store/MSIX version with `systemd` support.
3. Restart WSL.
4. Re-run the OpenClaw gateway install.

