# Troubleshooting Runbook

Use this flow when an application on Ubuntu under WSL reports that `systemctl` or `systemd` user services are unavailable.

## 1. Confirm the actual failure

```bash
openclaw gateway install
```

If the failure mentions `systemctl not available` or `systemd user services are required`, continue.

## 2. Verify distro-side configuration

```bash
cat /etc/wsl.conf
ps -p 1 -o comm=
systemctl --user is-system-running
```

Expected if healthy:

- `/etc/wsl.conf` contains `[boot]` and `systemd=true`
- PID 1 is `systemd`
- `systemctl --user` does not return `offline`

## 3. If `systemd=true` is present but PID 1 is still `init`

Restart WSL from Windows:

```powershell
wsl --shutdown
```

Then reopen Ubuntu and re-check PID 1.

## 4. If restart does not help

Check the Windows-side WSL runtime:

```powershell
wsl --status
wsl --version
cmd /c ver
```

Interpretation:

- If `wsl --version` is unsupported, the system may still be using legacy inbox WSL.
- If the host OS build is below the minimum required by a `systemd`-capable WSL package, distro-side changes will not fix the problem.

## 5. Verify the host compatibility floor

Attempt to install the earliest official WSL release with `systemd` support: `0.67.6`.

If Windows returns an error that the package requires OS version `10.0.22000.0` or higher, the host must be upgraded first.

## 6. Preserve state before host changes

Export the distro:

```powershell
wsl --shutdown
wsl --export Ubuntu C:\path\to\Ubuntu-pre-upgrade.tar
```

## 7. Real fix path

1. Upgrade Windows to build `22000` or newer.
2. Upgrade WSL to a Store/MSIX release with `systemd` support.
3. Run `wsl --shutdown`.
4. Reopen Ubuntu.
5. Verify PID 1 is `systemd`.
6. Re-run the application install.

