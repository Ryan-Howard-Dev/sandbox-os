# WSL2 dev bench — Windows workbench

**Last updated:** 2026-07-07

This documents the existing private Windows/WSL2 development workbench, not a public Sandbox OS installation procedure. WSL2 is the **factory**; the private Sandbox ISO is the **product**. The runnable shell, ISO and Spread host are not included in this public repository. The current setup helper is founder-workbench-specific and requires the existing private tier34 worktree; a public documentation-only checkout cannot complete this setup.

## What you have

| Piece | Role |
|-------|------|
| **WSL2 Ubuntu 24.04** | Build host (Debian optional — same script) |
| **tier34 systemd system service** | Sandbox Server on port **3001** (the setup helper removes the old duplicate user unit) |
| **QEMU** | Boot test ISOs when ready |

## One-time setup

**Private workbench only:** The current helper hardcodes the tier34 source path `/mnt/c/Users/RH/Downloads/sovereign-music-console` and expects its existing `npm run start:tier34` script. The command examples below also use the original founder checkout path. Do not run the setup helper against a documentation-only checkout or on a different installation until those paths and the required private source have been reviewed. The helper installs system packages and writes/enables the system service; it is not a read-only probe. Its generated system service contains an `ExecStartPre` hook that can terminate whichever process is listening on TCP port 3001. That hook can run during startup and restart. Only invoke the setup helper or restart the service when port 3001 is unused or owned by this exact tier34 service and it is safe to interrupt; otherwise stop.

**PowerShell:**

```powershell
wsl -d Ubuntu -- bash /mnt/c/Users/RH/Downloads/sandbox-os/scripts/wsl/setup-dev-bench.sh
```

**Optional Debian** (instead of or alongside Ubuntu):

```powershell
.\scripts\wsl\install-debian-wsl.ps1
wsl -d Debian -- bash /mnt/c/Users/RH/Downloads/sandbox-os/scripts/wsl/setup-dev-bench.sh
```

## Open tier34 **in Cursor** (not external browser)

The existing Cursor helper is not read-only: if its health check fails it attempts to start tier34 on Windows from the original founder worktree. Do not run it unless you have that private source. If health is not already verified, only run the helper when port 3001 is unused; if a listener remains, do not trigger its automatic Windows start.

```powershell
.\scripts\wsl\open-tier34-in-cursor.ps1
```

Or **Command Palette** → `Simple Browser: Show` → `http://localhost:3001/health`

**For IDE work:** run tier34 on **Windows** (stable for Cursor panel) only when you have the original private worktree. First establish port 3001 ownership in Windows and WSL. If the known WSL tier34 service is running and it is safe to interrupt it, stop that service first: `wsl -d Ubuntu -- sudo systemctl stop tier34`. Verify that the port is then unused before starting the Windows process. If a listener remains, ownership is unknown, or the existing service must stay running, do not start another instance.

```powershell
cd C:\Users\RH\Downloads\sovereign-music-console
npm run start:tier34
```

## Daily commands

The service restart commands below are for the known private workbench only. First establish whether port 3001 is unused or is owned by this tier34 service; if ownership is unknown, do not restart.

| Task | Command |
|------|---------|
| tier34 status | `wsl -d Ubuntu -- sudo systemctl status tier34` |
| tier34 restart | `wsl -d Ubuntu -- sudo systemctl restart tier34` |
| tier34 logs | `wsl -d Ubuntu -- sudo journalctl -u tier34 -f` |
| Health (Windows browser) | http://localhost:3001/health |
| QEMU version | `wsl -d Ubuntu -- qemu-system-x86_64 --version` |

## Test boot an ISO (when you have one)

```bash
qemu-system-x86_64 -m 4096 -smp 2 -enable-kvm \
  -cdrom /path/to/sandbox-os.iso
```

In WSL2, `-enable-kvm` may not work — drop it for software emulation (slower).

## Paths

| Windows | WSL |
|---------|-----|
| `C:\Users\RH\Downloads\sandbox-os` | `/mnt/c/Users/RH/Downloads/sandbox-os` |
| `C:\Users\RH\Downloads\sovereign-music-console` | `/mnt/c/Users/RH/Downloads/sovereign-music-console` |

## Requirements

- **Node 22+** in WSL (tier34 uses `node:sqlite`)
- **systemd** enabled in WSL (`/etc/wsl.conf`: `[boot] systemd=true`)

## Troubleshooting `ERR_CONNECTION_REFUSED` on :3001

| Cause | Check | Fix |
|-------|-------|-----|
| **WSL stopped** | `wsl -d Ubuntu -- echo ok` fails | `wsl -d Ubuntu` (keeps VM alive) |
| **tier34 still starting** | Service `active` but no port yet | Wait **20–40s** (slow on `/mnt/c/` repo), retry |
| **Service not running** | `sudo systemctl is-active tier34` → failed | Check port ownership first; restart only this known service if the port is unused or is owned by this tier34 service. |
| **Port 3001 in use (EADDRINUSE)** | A duplicate tier34 instance or another process may own the port | Identify the listener and stop only a known duplicate tier34 service, when safe, before retrying. Do not blindly terminate an unrelated process. |

**Quick check from PowerShell (known private workbench only):**

The status helper targets Ubuntu explicitly and its WSL probe may start that distro. Use it only if starting Ubuntu is appropriate; Debian installations must use the appropriate distro in their manual status commands. On health-check failure it prints a service restart suggestion. Do not follow that suggestion without first checking port ownership and confirming that restarting this known service will not interrupt unrelated work.

```powershell
.\scripts\wsl\tier34-status.ps1
```

**Manual (known private service only, after checking port ownership):**

```powershell
wsl -d Ubuntu -- sudo systemctl restart tier34
Start-Sleep -Seconds 30
curl http://localhost:3001/health
```

### Keep WSL / tier34 alive (optional)

Create `%UserProfile%\.wslconfig`:

```ini
[wsl2]
vmIdleTimeout=-1
localhostForwarding=true
```

Applying the configuration requires an intentional WSL shutdown. `wsl --shutdown` stops the WSL virtual machine and all running distributions, not just Ubuntu or tier34. Save work and ensure all WSL sessions and workloads can be interrupted before using it; defer this step if other work is active. Reopen Ubuntu only when that shutdown is appropriate.

## Next step

Continue the existing private `sandbox-os-core` tree (Sandbox shell and live-build ISO recipes); public release and a portable installation procedure are not available here.
