# Root-Cause Analysis

## Initial symptom

OpenClaw failed to install its gateway service because it could not use `systemctl` for Linux user services.

## Working hypothesis sequence

1. `systemd=true` may be missing from `/etc/wsl.conf`.
2. `systemd=true` may be present, but WSL may need a full restart.
3. `systemd=true` may be present and WSL may have been restarted, but the host WSL runtime may still be too old.
4. A current WSL package might repair the problem in place.
5. If a current WSL package fails, an older official `systemd`-capable WSL release should determine whether the blocker is package corruption or host OS compatibility.

## What was verified

### Ubuntu configuration

- `/etc/wsl.conf` was present and correctly configured.
- PID 1 remained `init` after `wsl --shutdown`.
- `systemctl` was installed, but `systemctl --user` remained offline.

### Windows-side WSL state

- `wsl --version` was not available, which is characteristic of the older inbox WSL CLI.
- `wsl --update` failed.
- The host exposed `LxssManager` and not the newer `WslService`.

### Package upgrade attempts

- Current WSL `2.6.3` MSI path failed.
- Current WSL `2.6.3` MSIX path failed.
- Official WSL `0.67.6` MSIX path failed with an explicit OS-version compatibility error.

## Why the `0.67.6` test mattered

`0.67.6` is important because it is the first official WSL release that added `systemd` support. If that exact release cannot be installed due to the OS version floor, then the host does not meet the minimum baseline for the feature itself.

## Final conclusion

The missing `systemd` behavior was not caused by a misconfigured Ubuntu distro. It was caused by the Windows host being below the minimum supported build for `systemd`-capable Store WSL.

## Decision

Stop distro-side changes. Preserve the distro. Back it up. Move remediation to the Windows host upgrade path.

