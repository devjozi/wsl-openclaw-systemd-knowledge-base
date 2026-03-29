# Draft Article

## When `systemd=true` in WSL Still Does Not Enable `systemd`

It is easy to assume that if `/etc/wsl.conf` already contains `systemd=true`, then any remaining `systemctl` error must be inside the Linux distro. In one verified OpenClaw gateway installation failure, that assumption was wrong.

The observed error was:

```text
Gateway install failed: Error: systemctl not available; systemd user services are required on Linux.
```

At first glance, the standard advice seemed sufficient: add `systemd=true` under `[boot]`, run `wsl --shutdown`, reopen the distro, and try again. But the distro was already configured that way. After a full restart, `ps -p 1 -o comm=` still returned `init`, not `systemd`. The Linux side was configured correctly and still could not boot with `systemd`.

The key shift in diagnosis was to stop treating the distro as the primary suspect and inspect the Windows-side WSL runtime instead. The host was running Windows build `10.0.21996.1`. The inbox `wsl.exe` did not support `wsl --version`, which pointed to an older WSL stack. Attempts to install current Store WSL packages failed. The decisive test was installing Microsoft WSL `0.67.6`, the first official release that introduced `systemd` support. Windows rejected it with an explicit compatibility message: the package required OS version `10.0.22000.0` or higher.

That result changed the remediation path completely. The problem was not a stale Ubuntu session and not a broken `/etc/wsl.conf`. The host Windows build was below the minimum required baseline for the feature itself. No safe Ubuntu-only fix existed.

This distinction matters because many Linux-on-WSL troubleshooting guides implicitly treat `systemd=true` as the last required step. In practice, there is a dependency chain:

1. The host Windows build must support the required WSL package.
2. The WSL runtime must be new enough to honor `systemd=true`.
3. The distro must be configured for `systemd`.
4. The distro must be restarted after configuration changes.

If step 1 fails, steps 2 through 4 never become effective.

For tooling authors, this is also a documentation opportunity. An application that requires `systemd` user services on WSL should ideally tell the user how to distinguish between:

- missing `systemd=true`
- stale WSL sessions
- legacy inbox WSL
- host OS builds too old for `systemd`-capable Store WSL

For practitioners, the practical sequence is straightforward: verify PID 1, verify the Windows build, test the earliest supported WSL package if necessary, and export the distro before any host upgrade. That sequence turns a vague Linux-side service error into a concrete Windows compatibility diagnosis.

