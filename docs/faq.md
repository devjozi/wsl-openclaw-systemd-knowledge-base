# FAQ

## Why does `openclaw gateway install` fail with `systemctl not available` on WSL?

Because OpenClaw needs `systemd` user services on Linux. Under WSL, that only works when WSL boots the distro with `systemd` as PID 1. If Ubuntu still boots with `init`, `systemctl --user` will not have a working user bus.

## If `/etc/wsl.conf` already says `systemd=true`, why is the error still happening?

That setting only matters if the installed WSL runtime actually supports `systemd` and if the distro is rebooted afterward. A correct `wsl.conf` does not override an older Windows-side WSL runtime.

## How can I verify whether the problem is inside Ubuntu or on the Windows host?

Run:

```bash
ps -p 1 -o comm=
systemctl --user is-system-running
```

If PID 1 is `init` and user systemd is `offline`, the distro is not booting with `systemd`. At that point, inspect the Windows-side WSL runtime and host OS build.

## Does restarting WSL always fix this?

No. Restarting WSL only helps if the host already supports `systemd=true` and the distro was simply running from an older session.

## Does the Node warning cause the OpenClaw gateway install failure?

Not in this case. OpenClaw already detected a compatible `nvm`-managed Node runtime and stated it would use that for the daemon. The hard failure remained the missing `systemd` user service environment.

## What was the actual root cause in the verified case?

The Windows host was on build `10.0.21996.1`, which is below the minimum OS version required by the first official WSL release that supports `systemd`.

## What proved that conclusively?

Installing Microsoft WSL `0.67.6` failed with an explicit compatibility error stating that it requires Windows build `10.0.22000.0` or higher, while the device was running `10.0.21996.1`.

## What is the correct fix?

Upgrade Windows to build `22000` or newer, then install or update WSL to a Store/MSIX release with `systemd` support, restart WSL, and retry the OpenClaw install.

## Is there a safe workaround that avoids upgrading Windows?

Not for this specific requirement. If the application hard-requires `systemd` user services, and the host cannot run a `systemd`-capable WSL runtime, the reliable options are a host OS upgrade or moving the workload to another Linux environment.

