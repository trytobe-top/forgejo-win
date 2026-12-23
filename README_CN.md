[English](README.md) | 简体中文

> **这是 Forgejo 的 Windows 版本**（Windows amd64 移植，非上游官方发布）。
> 本仓库提供可直接在 Windows 11 / Windows 10 1803+ 上运行的 Forgejo 服务端单文件包与配套 Actions runner。
> 源码改造基于 Forgejo 上游快照 `dd9549b`，补丁见 `0001-add-initial-windows-support.patch`（20 个文件、+422/−4 行）。
>
> **Forgejo 版本**：基于 Codeberg [`forgejo/forgejo`](https://code.forgejo.org/forgejo/forgejo) 的 `forgejo`（main 开发分支）**2026-12-22 快照**。当时最新正式版为 **v17.0.4**（2026-12-17），`18.0.0.md` 发布说明仍为占位文件，因此本包对应 **v18.0.0-dev** 开发快照；源码不含 `VERSION` 文件和 git tag，故二进制 `--version` 显示 `development built with go1.27.5`。Gitea 兼容标记为 `gitea-1.22.0`，依赖 `code.forgejo.org/forgejo/runner/v13 v13.3.0`（与下方推荐的 runner 版本一致）。

## 推荐的 Windows Runner

**推荐使用社区项目 [`Crown0815/Forgejo-runner-windows-builder`](https://github.com/Crown0815/Forgejo-runner-windows-builder) 构建的 `forgejo-runner-windows-amd64.exe`（v13.3.0）**，本仓库已附带该文件（见下方「二、Actions runner」）。

- Forgejo 官方 `forgejo/runner` release 只发布 Linux amd64/arm64，**没有 Windows 二进制**；该社区构建是 Forgejo runner 仓库 `Windows` 标签指向的 Windows 版本来源。
- 使用 host 模式标签 `windows-amd64:host`（Windows 不依赖 Docker），workflow 里写 `runs-on: windows-amd64` 并显式指定 `shell: powershell`。
- 已实测：注册、领取任务、执行 workflow 并返回 `success`（日志含 `OS=Windows_NT`、`git version 2.56.1.windows.2`）。
- SHA-256：`1650b9993bdcf6bacce7da0209ee7aa41472017c4ea4da6d1261645cec7b6ecd`（见 `SHA256SUMS.txt`）。

---

# Forgejo Windows 便携包（服务端 + Actions runner）

已在 Windows 11 上实测可用的组合包。两个可执行文件都可单独运行，放在一起便于搭建完整的 Forgejo + Actions 环境。

## 包含文件

| 文件 | 大小 | 说明 |
|---|---:|---|
| `forgejo-windows-amd64.exe` | 115.88 MB | Forgejo 服务端，**单文件自包含**：内嵌 SQLite 驱动、前端页面、模板、选项配置，无需附带任何静态资源目录 |
| `forgejo-runner-windows-amd64.exe` | 21.92 MB | Forgejo Actions runner v13.3.0（社区构建，host 模式） |
| `SHA256SUMS.txt` | — | 两个文件的 SHA-256 校验值 |

## 前置条件

1. **Windows 10 1803 / Windows 11 或更高版本**：内部管理 API 使用 AF_UNIX socket，旧系统不支持。
2. **Git for Windows**（如 PortableGit 2.56.1.2）：Git hooks 依赖 bash/coreutils。安装后把 `cmd` 和 `bin` 两个目录加入 PATH，否则 push 时的 hook 会失败。
3. **工作目录路径要短**：AF_UNIX socket 路径有长度限制（约 108 字节）。路径太长会导致 `bind: invalid argument (10022)`，Forgejo 起不来。建议放在 `C:\forgejo\` 这类短路径下。
4. 本包中 Forgejo 用 SQLite，无需额外安装数据库。

---

## 一、启动 Forgejo 服务端

### 推荐目录结构

```
C:\forgejo\
├─ forgejo-windows-amd64.exe
├─ custom\conf\app.ini      (首次启动后生成)
├─ data\                    (数据库、仓库、LFS)
└─ log\
```

### 1. 首次启动（安装模式）

```powershell
cd C:\forgejo
.\forgejo-windows-amd64.exe web -c custom\conf\app.ini -w .
```

浏览器打开 `http://127.0.0.1:3300/`，填写站点 URL、管理员账号和密码，提交安装。

### 2. 安装后必须重启进程

安装完成后，安装用的 HTTP 服务会关闭，但内部 Unix 监听不会自动退出，进程会卡住不进入正常模式（Windows/Linux 均如此）。**重启一次即可**：

```powershell
# 停掉当前进程
.\forgejo-windows-amd64.exe manager shutdown -c custom\conf\app.ini -w .

# 重新启动，进入正常模式
.\forgejo-windows-amd64.exe web -c custom\conf\app.ini -w .
```

之后 `INSTALL_LOCK = true`，Web、API、Git 服务正常提供。

### 3. 关键配置（app.ini）

```ini
RUN_USER = <你的 Windows 用户名，如 DOMAIN\username>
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

> 前端已内嵌，**不要设置 `STATIC_ROOT_PATH`**（指向不存在的路径也没问题）。

### 4. 验证

```powershell
Invoke-RestMethod http://127.0.0.1:3300/api/healthz
Invoke-RestMethod http://127.0.0.1:3300/api/v1/version
```

---

## 二、Actions runner

### 1. 生成 runner token

先确保 Forgejo 已启动，然后：

```powershell
.\forgejo-windows-amd64.exe actions generate-runner-token -c custom\conf\app.ini -w .
```

输出一串 token，复制备用。

### 2. 写 runner 配置

创建 `C:\forgejo-runner\config.yaml`：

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

`windows-amd64:host` 表示在 Windows 本机直接执行（host 模式），不依赖 Docker。

### 3. 注册 runner

```powershell
.\forgejo-runner-windows-amd64.exe register -c config.yaml --no-interactive --instance http://127.0.0.1:3300/ --token <上一步的token> --name win-runner --labels "windows-amd64:host"
```

> v13 会提示 `register` 已弃用，但功能正常。

### 4. 启动 runner

```powershell
.\forgejo-runner-windows-amd64.exe daemon -c config.yaml
```

日志出现 `[poller] launched` 即表示已连上 Forgejo 并等待任务。

### 5. workflow 示例

在仓库创建 `.forgejo/workflows/windows.yml`：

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

推送后在仓库的 Actions 页面查看结果。实测状态为 `success`，日志包含 `Hello from Windows runner`、`OS=Windows_NT`、`git version 2.56.1.windows.2`。

---

## 三、已知限制

1. **首次安装后需重启进程**（见第一节第 2 步）。
2. **无优雅重启**：`manager restart` 返回 501，更新/重启需要停进程再起。
3. **Windows 服务模式未实测**：代码已实现，但尚未用 `sc.exe` 安装为系统服务实测；目前验证的是控制台方式。
4. **内部 AF_UNIX socket 路径不能太长**；旧版 Windows 需要 named pipe / TCP 回环回退方案（尚未实现）。
5. **SSPI 域登录、GnuPG、symlink、NTFS 权限**未恢复或未验证。
6. **runner 是社区构建**（`Crown0815/Forgejo-runner-windows-builder`），不是 Forgejo 官方 release；v13 的 `register` 已弃用。
7. **这是本地试验产物**，上游 `CONTRIBUTING.md` 禁止 AI 生成代码并要求 DCO，请勿直接提交上游；长期维护应走 forgejo-contrib 路线并由人工审阅。

## 四、校验

```powershell
Get-FileHash -Algorithm SHA256 .\forgejo-windows-amd64.exe
Get-FileHash -Algorithm SHA256 .\forgejo-runner-windows-amd64.exe
```

应与 `SHA256SUMS.txt` 一致。

