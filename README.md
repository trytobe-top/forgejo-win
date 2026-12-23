English | [简体中文](README_CN.md)

> **This is the Windows edition of Forgejo** (Windows amd64 port, not an official upstream release).
> This repository provides a single-file Forgejo server package and a matching Actions runner that run directly on Windows 11 / Windows 10 1803+.
> The source modifications are based on upstream Forgejo snapshot `dd9549b`; see `0001-add-initial-windows-support.patch` (20 files, +422/−4 lines).
>
> **Forgejo version**: built from a **2026-12-22 snapshot of the `forgejo` (main development) branch** of [`forgejo/forgejo`](https://code.forgejo.org/forgejo/forgejo) on Codeberg. At snapshot time the latest stable release was **v17.0.4** (2026-12-17) and `release-notes-published/18.0.0.md` was still a placeholder, so this bundle corresponds to a **v18.0.0-dev** development snapshot. The snapshot has no `VERSION` file or git tags, so `--version` reports `development built with go1.27.5`. Gitea compatibility is `gitea-1.22.0`, and it depends on `code.forgejo.org/forgejo/runner/v13 v13.3.0` (matching the recommended runner version below).

## Recommended Windows Runner

**Use `forgejo-runner-windows-amd64.exe` (v13.3.0) from the community project [`Crown0815/Forgejo-runner-windows-builder`](https://github.com/Crown0815/Forgejo-runner-windows-builder)** — the binary is included in this repository (see [Actions runner](#2-actions-runner) below).

- Official `forgejo/runner` releases only publish Linux amd64/arm64 binaries, **with no Windows build**; this community project is the Windows source pointed to by the `Windows` label in the Forgejo runner repository.
- Use the host-mode label `windows-amd64:host` (no Docker needed on Windows); in workflows use `runs-on: windows-amd64` and explicitly set `shell: powershell`.
- Verified end to end: registration, task pickup, workflow execution returning `success` (logs contain `OS=Windows_NT` and `git version 2.56.1.windows.2`).
- SHA-256: `1650b9993bdcf6bacce7da0209ee7aa41472017c4ea4da6d1261645cec7b6ecd` (see `SHA256SUMS.txt`).

---

# Forgejo Windows Portable Bundle (Server + Actions Runner)

A bundle tested on Windows 11. Both executables work standalone; shipping them together makes it easy to set up a complete Forgejo + Actions environment.

## Included Files

| File | Size | Description |
|---|---:|---|
| `forgejo-windows-amd64.exe` | 115.88 MB | Forgejo server, **single self-contained file**: bundled SQLite driver, frontend assets, templates, and options — no static asset directory required |
| `forgejo-runner-windows-amd64.exe` | 21.92 MB | Forgejo Actions runner v13.3.0 (community build, host mode) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for both executables |

> The 115.88 MB server executable is stored with **Git LFS**. Run `git lfs install` before cloning, otherwise you will only get the LFS pointer file.

## Prerequisites

1. **Windows 10 1803 / Windows 11 or newer**: the internal management API uses an AF_UNIX socket, which older systems do not support.
2. **Git for Windows** (e.g. PortableGit 2.56.1.2): Git hooks depend on bash/coreutils. Add both `cmd` and `bin` to `PATH`, otherwise hooks on push will fail.
3. **Short working directory path**: AF_UNIX socket paths are length-limited (~108 bytes). An overly long path causes `bind: invalid argument (10022)` and Forgejo will not start. Use a short path such as `C:\forgejo\`.
4. Forgejo uses SQLite in this bundle — no separate database server is needed.

---

## 1. Running the Forgejo Server

### Recommended Directory Layout

```
C:\forgejo\
├─ forgejo-windows-amd64.exe
├─ custom\conf\app.ini      (generated on first start)
├─ data\                    (database, repositories, LFS)
└─ log\
```

### 1.1 First Start (Install Mode)

```powershell
cd C:\forgejo
.\forgejo-windows-amd64.exe web -c custom\conf\app.ini -w .
```

Open `http://127.0.0.1:3300/` in a browser, fill in the site URL and administrator account/password, and submit the installation.

### 2. Restart After Installation

After installation completes, the install HTTP server shuts down but the internal Unix listener does not exit on its own, so the process hangs instead of entering normal mode (this happens on both Windows and Linux). **A single restart fixes it**:

```powershell
# Stop the current process
.\forgejo-windows-amd64.exe manager shutdown -c custom\conf\app.ini -w .

# Start again in installed mode
.\forgejo-windows-amd64.exe web -c custom\conf\app.ini -w .
```

Once `INSTALL_LOCK = true` is written, Web, API, and Git services work normally.

### 3. Key Configuration (`app.ini`)

```ini
RUN_USER = <your Windows user name, e.g. DOMAIN\username>
WORK_PATH = C:\forgejo

[server]
HTTP_ADDR = 127.0.0.1
HTTP_PORT = 3300
ROOT_URL = http://127.0.0.1:3300/
DISABLE_SSH = true

[database]
DB_TYPE = sqlite3
PATH = C:\forgejo\data\forgejo.db

[actions]
ENABLED = true
```

> Frontend assets are embedded — **do not set `STATIC_ROOT_PATH`** (pointing it to a non-existent path is also fine).

### 4. Verify

```powershell
Invoke-RestMethod http://127.0.0.1:3300/api/healthz
Invoke-RestMethod http://127.0.0.1:3300/api/v1/version
```

---

## 2. Actions Runner

### 1. Generate a Runner Token

With Forgejo running:

```powershell
.\forgejo-windows-amd64.exe actions generate-runner-token -c custom\conf\app.ini -w .
```

Copy the token printed to stdout.

### 2. Write the Runner Config

Create `C:\forgejo-runner\config.yaml`:

```yaml
log:
  level: info
runner:
  file: C:\forgejo-runner\.runner
  capacity: 1
  labels:
    - "windows-amd64:host"
cache:
  enabled: false
```

`windows-amd64:host` means jobs run directly on the Windows host (host mode), without Docker.

### 3. Register the Runner

```powershell
.\forgejo-runner-windows-amd64.exe register -c config.yaml --no-interactive --instance http://127.0.0.1:3300/ --token <token-from-step-1> --name win-runner --labels "windows-amd64:host"
```

> v13 prints a deprecation warning for `register`, but it still works.

### 4. Start the Runner

```powershell
.\forgejo-runner-windows-amd64.exe daemon -c config.yaml
```

Seeing `[poller] launched` in the log means it is connected and waiting for jobs.

### 5. Example Workflow

Create `.forgejo/workflows/windows.yml` in a repository:

```yaml
name: Windows Test
on: [push]
jobs:
  build:
    runs-on: windows-amd64
    steps:
      - shell: powershell
        run: |
          Write-Output "Hello from Windows runner"
          Write-Output "OS=$env:OS"
          git --version
```

After pushing, check the result on the repository's Actions page. Verified status: `success`, with logs containing `Hello from Windows runner`, `OS=Windows_NT`, and `git version 2.56.1.windows.2`.

---

## 3. Known Limitations

1. **A restart is required after first-time installation** (see section 1.2).
2. **No graceful restart**: `manager restart` returns 501; stop and start the process to restart.
3. **Windows service mode is untested**: the code is implemented, but running via `sc.exe` as a system service has not been verified; only console mode was tested.
4. **Internal AF_UNIX socket paths must be short**; older Windows versions need a named-pipe / TCP loopback fallback (not implemented yet).
5. **SSPI domain login, GnuPG, symlinks, and NTFS permissions** have not been restored or verified.
6. **The runner is a community build** (`Crown0815/Forgejo-runner-windows-builder`), not an official Forgejo release; `register` is deprecated in v13.
7. **This is a local experimental build**: upstream `CONTRIBUTING.md` prohibits LLM/AI-generated code and requires DCO — do not submit it directly upstream. For long-term maintenance, follow the forgejo-contrib route with human review.

## 4. Checksums

```powershell
Get-FileHash -Algorithm SHA256 .\forgejo-windows-amd64.exe
Get-FileHash -Algorithm SHA256 .\forgejo-runner-windows-amd64.exe
```

Compare with `SHA256SUMS.txt`.

