<div align="center">
  <h1>🪟 Windows-MCP</h1>

  <a href="https://github.com/CursorTouch/Windows-MCP/blob/main/LICENSE.md">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  </a>
  <img src="https://img.shields.io/badge/python-3.14%2B-blue" alt="Python">
  <img src="https://img.shields.io/badge/platform-Windows%2010–11-blue" alt="Platform: Windows 10 and 11">
  <img src="https://img.shields.io/github/last-commit/CursorTouch/Windows-MCP" alt="Last Commit">
  <a href="https://pepy.tech/projects/windows-mcp">
    <img src="https://static.pepy.tech/personalized-badge/windows-mcp?period=total&amp;units=INTERNATIONAL_SYSTEM&amp;left_color=BLACK&amp;right_color=GREEN&amp;left_text=downloads" alt="PyPI Downloads">
  </a>
  <br>
  <a href="https://x.com/CursorTouch">
    <img src="https://img.shields.io/badge/follow-%40CursorTouch-1DA1F2?logo=twitter&style=flat" alt="Follow on Twitter">
  </a>
  <a href="https://discord.com/invite/Aue9Yj2VzS">
    <img src="https://img.shields.io/badge/Join%20on-Discord-5865F2?logo=discord&logoColor=white&style=flat" alt="Join us on Discord">
  </a>

  <a href="https://trendshift.io/repositories/20935?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-20935" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/20935/daily?language=Python" alt="CursorTouch%2FWindows-MCP | Trendshift" width="250" height="55"/></a>

</div>

**Windows-MCP** is a lightweight, open-source project that enables seamless integration between AI agents and the Windows operating system. Acting as an MCP server bridges the gap between LLMs and the Windows operating system, allowing agents to perform tasks such as **file navigation, application control, UI interaction, QA testing,** and more.

mcp-name: io.github.CursorTouch/Windows-MCP

> [!TIP]
> **Run it in Windows Sandbox.** `windows-mcp sandbox start` boots the server inside a
> disposable Windows Sandbox, so the agent gets its own mouse, keyboard and filesystem while
> you keep using your PC, and nothing it does survives closing the window. See
> [Windows Sandbox Mode](#-windows-sandbox-mode-recommended).

## 🔒 Fork Customizations (`vluzrmos/Windows-MCP`)

This fork includes security, privacy, and UX improvements over the upstream repository:

0. **Windows Sandbox Mode (`windows-mcp sandbox start|stop`) — recommended:**
   - Runs the server inside a disposable Windows Sandbox session: the agent no longer competes with you for the mouse and keyboard, and its shell, file and registry changes stay in a throwaway VM. Each start uses a fresh bearer key and a host-only IP allowlist. See [Windows Sandbox Mode](#-windows-sandbox-mode-recommended).
   - Adds `control.mouse_takeover` (default `true`); the sandbox sets it to `false` so a stray mouse movement never stops the agent.
1. **Telemetry Disabled by Default (`ANONYMIZED_TELEMETRY=false`):**
   - PostHog telemetry is disabled out-of-the-box in `src/windows_mcp/__main__.py` and the embedded `POSTHOG_API_KEY` has been removed from `src/windows_mcp/infrastructure/analytics.py`.
2. **Strict Control Policy by Default (`--control-policy strict`):**
   - All MCP tools (including `Snapshot`, `Screenshot`, `Scrape`, and `Wait`) activate and maintain the AI desktop control HUD overlay, preventing accidental user takeover while the agent is observing or reading content.
3. **Immediate HUD Release (`ControlStatus(release=true)` or `action="release"`):**
   - AI control lasts until it is released (no lease timeout between calls), so the HUD does not disappear while the LLM is processing long content.
   - The server instructions tell the agent to release control as its last tool call, so the HUD overlay turns off and control returns to the user right before the final response. `action="release"` is kept as an alias of upstream's `release=true`.
4. **Screenshot Capture Flash Disabled by Default (`WINDOWS_MCP_DISABLE_FLASH=1`):**
   - Disables the orange-red capture flash overlay (`flash_overlay.py`) by default so only the primary blue AI control HUD indicates active agent operation.
5. **Dual Screenshot Resolution Modes (`resolution="compact" | "normal"`):**
   - Added `resolution` parameter to both `Snapshot` and `Screenshot` tools (`src/windows_mcp/tools/snapshot.py` and `src/windows_mcp/tools/_snapshot_helpers.py`).
   - **`compact` (Default):** Downscales standard/QHD displays to `1280x720` (720p) and 4K+ (`>=3840x2160`) displays to `1920x1080` (1080p), encoding as JPEG (`quality=95`, `optimize=True`). Reduces pixel count by ~55–75% and payload size by ~80% while preserving native UI Tree coordinates and automatic `Screenshot Coordinate Scale` metadata.
   - **`normal`:** Captures up to `1920x1080` (1080p) lossless PNG on standard displays and up to `2560x1440` (1440p) lossless PNG on 4K+ displays when fine visual detail is needed.
6. **Hybrid Local Vision Backends (`vision_mode="image" | "winocr" | "llm" | "winocr+llm"`):**
   - Added [`_local_vision.py`](src/windows_mcp/tools/_local_vision.py) to process screenshots locally and return structured JSON/text directly in the tool response without uploading images:
     - **`winocr`:** Uses native `Windows.Media.Ocr` (`winocr`) in ~80–150ms to extract all visible text and line bounding boxes mapped back to real screen coordinates (`center: [x, y]`, `bbox: [l, t, r, b]`).
     - **`llm`:** Sends the screenshot to any OpenAI-compatible `/v1/chat/completions` vision endpoint configured on the server via `WINDOWS_MCP_LLM_BASE_URL` / `WINDOWS_MCP_LLM_API_KEY` / `WINDOWS_MCP_LLM_MODEL` or `[vision]` in `~/.windows-mcp/config.toml` (the tool call may override only `llm_model` and `vision_prompt`; the endpoint and key are never taken from tool arguments).
     - **`winocr+llm`:** Combines both native Windows OCR and the OpenAI-compatible Vision LLM in a single JSON payload.
   - **Default:** when a call omits `vision_mode`, the server uses `WINDOWS_MCP_VISION_MODE` or `[vision] mode` from `config.toml`, falling back to `winocr`. Pass `vision_mode="image"` explicitly to get the screenshot image itself.
7. **Python 3.13+ Compatibility:**
   - Relaxed `requires-python` in `pyproject.toml` from `>=3.14` to `>=3.13`.

## Updates
- Windows-MCP reached `2M+ Users` in [Claude Desktop Extensiosn](https://claude.ai/directory). 
- Try out [🪟Windows-Use](https://pypi.org/project/windows-use/), an agent built using Windows-MCP.
- Windows-MCP is now available on [PyPI](https://pypi.org/project/windows-mcp/) (thus supports `uvx windows-mcp`)
- Windows-MCP is added to [MCP Registry](https://github.com/modelcontextprotocol/registry)

### Supported Operating Systems

- Windows 10
- Windows 11

The current package requires Python 3.14+, which [supports Windows 10 and newer](https://docs.python.org/3.14/using/windows.html#supported-versions). Earlier Windows versions are not supported by the current installation.

## 🎥 Demos

<https://github.com/user-attachments/assets/d0e7ed1d-6189-4de6-838a-5ef8e1cad54e>

<https://github.com/user-attachments/assets/d2b372dc-8d00-4d71-9677-4c64f5987485>

## ✨ Key Features

- **Seamless Windows Integration**  
  Interacts natively with Windows UI elements, opens apps, controls windows, simulates user input, and more.

- **Use Any LLM (Vision Optional)**
   Unlike many automation tools, Windows-MCP doesn't rely on any traditional computer vision techniques or specific fine-tuned models; it works with any LLMs, reducing complexity and setup time.

- **Rich Toolset for UI Automation**  
  Includes tools for basic keyboard, mouse operation and capturing window/UI state.

- **Lightweight & Open-Source**  
  Minimal dependencies and easy setup with full source code available under MIT license.

- **Customizable & Extendable**  
  Easily adapt or extend tools to suit your unique automation or AI integration needs.

- **Real-Time Interaction**  
  Typical latency between actions (e.g., from one mouse click to the next) ranges from **0.2 to 0.5 secs**, and may slightly vary based on the number of active applications and system load, also the inferencing speed of the llm.

- **DOM Mode for Browser Automation**  
  Special `use_dom=True` mode for State-Tool that focuses exclusively on web page content, filtering out browser UI elements for cleaner, more efficient web automation. Supports Chrome, Edge, and Firefox (Firefox uses an IAccessible2 fallback since it doesn't expose `RootWebArea` via UIA).

## 🛠️Installation

**Note:** When you install this MCP server for the first time it may take a minute or two because of installing the dependencies in `pyproject.toml`. In the first run the server may timeout ignore it and restart it.

### Prerequisites

- Python 3.14+
- UV (Package Manager) from Astra, install with `pip install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`
- The `App` tool resolves localized Start Menu display names as well as internal app names; an English Windows display language is not required.

### Run at Login

Run the server directly when needed:

```shell
uvx windows-mcp serve
uvx windows-mcp serve --transport sse --host localhost --port 8000
uvx windows-mcp serve --transport streamable-http --host localhost --port 8000
```

Install it as a background task that starts now and at every login:

```shell
windows-mcp install

# Or choose the HTTP transport and bind address explicitly
windows-mcp install --transport sse --host 127.0.0.1 --port 8000
```

This creates a per-user Scheduled Task named `windows-mcp-server` and a wrapper script at
`~/.windows-mcp/start-server.cmd`. Use `windows-mcp uninstall` to remove it. Logs are written
to `~/.windows-mcp/server.log` and `~/.windows-mcp/server.error.log`.

<details>
  <summary>Install in Claude Desktop</summary>

  1. Install [Claude Desktop](https://claude.ai/download).

```shell
npm install -g @anthropic-ai/mcpb
```

  2. Configure the MCP server.

  **Option A: Install from PyPI (Recommended)**
  
  Use `uvx` to run the latest version directly from PyPI.

  Add this to your `claude_desktop_config.json`:
  ```json
  {
    "mcpServers": {
      "windows-mcp": {
        "command": "uvx",
        "args": [
          "windows-mcp",
          "serve"
        ]
      }
    }
  }
  ```

  **Option B: Install from Source**

  1. Clone the repository:
  ```shell
  git clone https://github.com/CursorTouch/Windows-MCP.git
  cd Windows-MCP
  ```

  2. Add this to your `claude_desktop_config.json`:
  ```json
  {
    "mcpServers": {
      "windows-mcp": {
        "command": "uv",
        "args": [
          "--directory",
          "<path to the windows-mcp directory>",
          "run",
          "windows-mcp",
          "serve"
        ]
      }
    }
  }
  ```
  3. Fully restart Claude Desktop and verify the server appears in the MCP tools list.

  **Claude Desktop MSIX (Windows Store)**

  The MSIX-packaged Claude Desktop (Microsoft Store version) virtualizes `%APPDATA%`. This causes two main issues:
  1. The config file is located at: `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\claude_desktop_config.json` (not `%APPDATA%\Claude\`).
  2. Automatic installation from the "Claude Directory" will fail because the `${__dirname}` variable resolves to the incorrect (non-virtualized) path.

  **To configure Windows-MCP on the Windows Store version of Claude:**
  
  You must manually edit the configuration file. Note that Electron apps in the MSIX sandbox do not inherit the system `PATH`, so you must use the **full absolute path** to `uvx.exe` (or `uv.exe`).

  **Option A: Using pre-installed executable**

  1. In a terminal, run `uv tool install windows-mcp`.
  2. Use the generated executable in your config:
  ```json
  {
    "mcpServers": {
      "windows-mcp": {
        "command": "C:\\Users\\<user>\\.local\\bin\\windows-mcp.exe",
        "args": ["serve"]
      }
    }
  }
  ```

  **Option B: Using uvx**
  ```json
  {
    "mcpServers": {
      "windows-mcp": {
        "command": "C:\\Users\\<user>\\.local\\bin\\uvx.exe",
        "args": ["windows-mcp", "serve"]
      }
    }
  }
  ```

  **Option C: Install from Source**
  ```json
  {
    "mcpServers": {
      "windows-mcp": {
        "command": "C:\\Users\\<user>\\.local\\bin\\uv.exe",
        "args": [
          "--directory",
          "C:\\path\\to\\Windows-MCP",
          "run",
          "windows-mcp",
          "serve"
        ]
      }
    }
  }
  ```

  Replace `<user>` with your Windows username. To find the correct paths, run `where uvx`, `where windows-mcp`, or `where uv`. Fully quit Claude Desktop (Tray → Quit) and reopen after saving the config.

  For additional Claude Desktop integration troubleshooting, see the [MCP documentation](https://modelcontextprotocol.io/quickstart/server#claude-for-desktop-integration-issues).
</details>

<details>
  <summary>Install in Perplexity Desktop</summary>

  1. Install [Perplexity Desktop](https://apps.microsoft.com/detail/xp8jnqfbqh6pvf).
  2. Open Perplexity Desktop and go to `Settings -> Connectors -> Add Connector -> Advanced`.
  3. Enter the name as `Windows-MCP`, then paste one of the following configs.


  **Option A: Install from PyPI (Recommended)**

  ```json
  {
    "command": "uvx",
    "args": [
      "windows-mcp",
      "serve"
    ]
  }
  ```

  **Option B: Install from Source**

  ```json
  {
    "command": "uv",
    "args": [
      "--directory",
      "<path to the windows-mcp directory>",
      "run",
      "windows-mcp",
      "serve"
    ]
  }
  ```

  4. Click `Save`, then restart Perplexity Desktop if needed.

For additional Claude Desktop integration troubleshooting, see the [Perplexity MCP Support](https://www.perplexity.ai/help-center/en/articles/11502712-local-and-remote-mcps-for-perplexity). The documentation includes helpful tips for checking logs and resolving common issues.
</details>

<details>
  <summary> Install in Gemini CLI</summary>

  1. Install Gemini CLI.

```shell
npm install -g @google/gemini-cli
```

  2. Open `%USERPROFILE%/.gemini/settings.json`.
  3. Add the `windows-mcp` config and save it.

```json
{
  "theme": "Default",
  ...
  "mcpServers": {
    "windows-mcp": {
      "command": "uvx",
      "args": [
        "windows-mcp",
        "serve"
      ]
    }
  }
}
```
*Note: To run from source, replace the command with `uv` and args with `["--directory", "<path>", "run", "windows-mcp", "serve"]`.*

  4. Restart Gemini CLI.
</details>

<details>
  <summary>Install in Qwen Code</summary>
  1. Install Qwen Code.

```shell
npm install -g @qwen-code/qwen-code@latest
```
  2. Open `%USERPROFILE%/.qwen/settings.json`.
  3. Add the `windows-mcp` config and save it.

```json
{
  "mcpServers": {
    "windows-mcp": {
      "command": "uvx",
      "args": [
        "windows-mcp",
        "serve"
      ]
    }
  }
}
```
*Note: To run from source, replace the command with `uv` and args with `["--directory", "<path>", "run", "windows-mcp", "serve"]`.*

  4. Restart Qwen Code.
</details>

<details>
  <summary>Install in Codex CLI</summary>
  1. Install Codex CLI.

```shell
npm install -g @openai/codex
```
  2. Open `%USERPROFILE%/.codex/config.toml`.
  3. Add the `windows-mcp` config and save it.

```toml
[mcp_servers.windows-mcp]
command="uvx"
args=[
  "windows-mcp",
  "serve"
]
```
*Note: To run from source, replace the command with `uv` and args with `["--directory", "<path>", "run", "windows-mcp", "serve"]`.*

  4. Restart Codex CLI.
</details>

<details>
  <summary>Install in Autohand Code</summary>

  Add the published stdio server from a Windows terminal:

  ```shell
  autohand mcp add windows-mcp uvx windows-mcp serve
  ```

  Add `--scope project` after `add` to keep the server configuration in the current project. See [Autohand Code](https://github.com/autohandai/code-cli/) for current installation and CLI details.
</details>

<details>
  <summary>Install in Claude Code</summary>

  1. Install [Claude Code](https://code.claude.com/docs/en/setup):

```shell
npm install -g @anthropic-ai/claude-code
```

  2. Configure the server:

  **Option A: Install from PyPI (Recommended)**

  Use `uvx` to run the latest version directly from PyPI.

  ```shell
  claude mcp add --transport stdio windows-mcp -- uvx windows-mcp serve
  ```

  **Option B: Install from Source**

  1. Clone the repository:
  ```shell
  git clone https://github.com/CursorTouch/Windows-MCP.git
  cd Windows-MCP
  ```

  2. Run the following command in your terminal:
  ```shell
  claude mcp add --transport stdio windows-mcp -- uv --directory "<path>" run windows-mcp serve
  ```

  *Note: To make the server available across all projects, add `--scope user` to the command.*

  3. Rerun Claude Code in terminal. Enjoy 🥳

  **Note:** On Windows, if you encounter "Connection closed" errors, use the full path to `uvx.exe`:

  ```shell
  claude mcp add --transport stdio windows-mcp -- C:\Users\<user>\.local\bin\uvx.exe windows-mcp serve
  ```

  To verify the server is registered, run `claude mcp list`. Inside Claude Code, use `/mcp` to check server status.

  **Startup timeout.** Claude Code waits 30 seconds for an MCP server to start (`MCP_TIMEOUT`). The first `uvx` launch downloads and installs dependencies, and on a busy or antivirus-scanned machine even a warm start can take 15-30 seconds, so the server may show as failed in `/mcp`. Either pre-install it with `uv tool install windows-mcp` and register `windows-mcp.exe serve`, or raise the timeout before starting Claude Code:

  ```powershell
  $env:MCP_TIMEOUT = "120000"; claude
  ```

  **Environment variables.** Pass settings with `--env`, for example to turn off telemetry:

  ```shell
  claude mcp add --transport stdio --env ANONYMIZED_TELEMETRY=false windows-mcp -- uvx windows-mcp serve
  ```

  **Large results.** Claude Code warns when a tool result passes 10,000 tokens and caps it at 25,000 (`MAX_MCP_OUTPUT_TOKENS`); text over 50,000 characters is saved to a file instead, except `Snapshot`, which allows up to 100,000 characters inline. Prefer `Screenshot` over `Snapshot` when you only need to see the screen, pass `region` or `display` to capture less, and lower `WINDOWS_MCP_MAX_TREE_ELEMENTS` if UI trees are too large.

  **WSL (Windows Subsystem for Linux)**

  If you run Claude Code from WSL, the MCP server must still execute on the Windows side (it needs Windows APIs for UI automation). Use `powershell.exe` as the command to bridge WSL and Windows:

  1. Install `uv` on **Windows** (from a PowerShell terminal):
  ```powershell
  irm https://astral.sh/uv/install.ps1 | iex
  ```

  2. From your **WSL terminal**, register the server:
  ```shell
  claude mcp add windows-mcp --transport stdio -s user -- powershell.exe -Command "C:\Users\<user>\.local\bin\uvx.exe windows-mcp serve"
  ```

  Replace `<user>` with your Windows username. The `-s user` flag makes the server available across all projects.

  3. Restart Claude Code and verify with `/mcp`.
</details>

---

## 🖥️ Running Windows-MCP

Windows-MCP runs directly on your Windows machine and exposes its tools to the connected MCP client.
To keep the agent off your own desktop, prefer
[Windows Sandbox Mode](#-windows-sandbox-mode-recommended) (`windows-mcp sandbox start`).

```shell
# Runs with stdio transport (default)
uvx windows-mcp serve

# Or with SSE/Streamable HTTP for network access
uvx windows-mcp serve --transport sse --host localhost --port 8000
uvx windows-mcp serve --transport streamable-http --host localhost --port 8000
```

Optional environment variables can be set to customize behavior — see [Environment Variables](#-environment-variables) below.

### Security for Remote Access

For network access, enable authentication and TLS:

```shell
windows-mcp serve --transport sse --host 0.0.0.0 \
  --auth-key "your_secret_token" \
  --ip-allowlist "203.0.113.0/24" \
  --ssl-certfile cert.pem --ssl-keyfile key.pem
```

See [🔐 Security & Access Control](#-security--access-control) for all options.

### Transport Options

| Transport | Command | Use Case |
|---|---|---|
| `stdio` (default) | `serve --transport stdio` | Direct connection from MCP clients like Claude Desktop, Cursor, etc. |
| `sse` | `serve --transport sse --host HOST --port PORT` | Network-accessible via Server-Sent Events |
| `streamable-http` | `serve --transport streamable-http --host HOST --port PORT` | Network-accessible via HTTP streaming (recommended for production) |

## 🧪 Windows Sandbox Mode (recommended)

> [!IMPORTANT]
> **This is the recommended way to run Windows-MCP.** On your own desktop the agent shares
> your only mouse cursor and keyboard focus, and its `PowerShell`, `FileSystem`, `Registry`
> and `Process` tools act on your real system with no undo. In Windows Sandbox the agent gets
> its **own disposable Windows session**: it clicks, types and runs commands in there while
> you keep working on the host, and closing the sandbox throws everything away.

|  | On your desktop (`serve`) | In Windows Sandbox (`sandbox start`) |
|---|---|---|
| Mouse and keyboard | Shared with you: you wait, or take over and stop the agent | The agent has its own; you keep working |
| Damage from a bad command | Your real files, registry and processes | A throwaway VM; gone when it closes |
| Your logins and cookies | Every site you are signed in to | None, unless you sign in inside the sandbox |
| Access from the network | Whatever you configure | HTTP only, fresh bearer key per start, host-only IP allowlist |

### Requirements

- Windows 11 **24H2 or newer**, Pro, Enterprise or Education (Windows Sandbox is not available
  on Home), with virtualization enabled in the firmware.
- The *Windows Sandbox* optional feature, which provides `wsb.exe`. Enable it once from an
  elevated PowerShell and reboot:

  ```powershell
  Enable-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM -All
  ```

- Network access from inside the sandbox on its first boot (it downloads uv, Python and the
  wheels; later boots reuse the cache).

### Quick start

```shell
windows-mcp sandbox start     # boots the sandbox and prints the MCP client config
windows-mcp sandbox stop      # shuts it down (or just close the sandbox window)
```

The first start takes a few minutes while uv, Python and the dependencies install; later starts
reuse the cache and take seconds. When the server is up, the command prints an entry like:

```json
{
  "mcpServers": {
    "windows-mcp-sandbox": {
      "type": "http",
      "url": "http://172.x.y.z:8765/mcp/",
      "headers": { "Authorization": "Bearer <fresh key>" }
    }
  }
}
```

Add it to your MCP client. With Claude Code, for example:

```shell
claude mcp add --transport http windows-mcp-sandbox http://172.x.y.z:8765/mcp/ --header "Authorization: Bearer <fresh key>"
```

The sandbox IP and the key change on every `sandbox start`, so update the client entry each time.
Keep the key private: it is the only credential for the server.

### Options

| Option | Default | What it does |
|---|---|---|
| `--port` | `8765` | Port the server listens on inside the sandbox. |
| `--memory` | `4096` | Memory given to the sandbox, in MB. |
| `--keep-profile` | off | Map a writable `C:\mcp\profile` folder so a browser profile (logins) survives restarts. |
| `--pypi` | off | Run the PyPI release instead of this checkout. That release is upstream's, so it lacks this fork's additions. |
| `--headless` | off | Do not open the sandbox window. Not recommended: see *Keep the window open*. |
| `--timeout` | `600` | Seconds to wait for the server to report ready. |

### How it works

1. The host creates `~/.windows-mcp/sandbox/` and writes a fresh random auth key to
   `~/.windows-mcp/sandbox/shared`.
2. It starts a sandbox through `wsb.exe` with these folders mapped:

   | Host | Inside the sandbox | Access |
   |---|---|---|
   | `~/.windows-mcp/sandbox/shared` | `C:\mcp\shared` | read-write (key, `ready.json`, logs) |
   | `~/.windows-mcp/sandbox/cache` | `C:\mcp\cache` | read-write (uv, Python, wheels) |
   | this checkout (when run from source) | `C:\mcp\source` | **read-only** |
   | `~/.windows-mcp/sandbox/profile` (`--keep-profile`) | `C:\mcp\profile` | read-write |

   Nothing else on the host is visible inside the sandbox.
3. The logon script [`bootstrap.ps1`](src/windows_mcp/sandbox/bootstrap.ps1) installs uv and
   starts `serve --transport streamable-http` with the key and an IP allowlist limited to the
   host's virtual switch subnet, then writes `ready.json` with the address.
4. `sandbox start` waits for `ready.json` and prints the client entry. Logs are in
   `~/.windows-mcp/sandbox/shared/logs`.

Settings the sandbox applies, because nobody sits at that session:

| Setting | In the sandbox | Why |
|---|---|---|
| `control.consent_countdown_seconds` | `0` | No consent prompt before the agent takes the desktop. |
| `control.mouse_takeover` | `false` | A stray mouse movement does not stop the agent; the keyboard and `Ctrl+Alt+Shift+Backspace` still take control back. |
| `WINDOWS_MCP_VISION_MODE` | `image` | A fresh sandbox has no OCR language packs, so screenshots are returned as images. |

### Logins, MFA and CAPTCHA

The sandbox is an ordinary window on your desktop. When the agent reaches a sign-in page it
should stop and ask you in chat: click into the sandbox window, sign in, and tell the agent to
continue (it can resume with `WaitFor`). Your input inside the sandbox never touches the host.

The sandbox is disposable: closing it drops every session and cookie. With `--keep-profile`,
start the browser with `--user-data-dir=C:\mcp\profile` to keep logins between runs. That
folder then holds live session cookies on the host, so protect it, and **never map your real
browser profile**. Toast notifications from the `Notification` tool show inside the sandbox,
not on the host.

### Keep the window open

The sandbox is an RDP-style session: when its window is minimized, or with `--headless` and no
window, Windows may stop rendering it (black screenshots, input fails). Leaving it behind other
windows or on another virtual desktop works.

### Other separate sessions

`bootstrap.ps1` takes `-Shared`, `-Source`, `-Cache`, `-Port` and `-Allowlist`, so it also serves
as the logon script of a dedicated user in a Hyper-V VM or on a Windows Server with RDS. An RDP
session to a second user on the *same* Windows 11 Pro/Home PC does not work: client editions
allow one interactive session, so it signs you out of the console (patching `termsrv.dll` to
lift that breaks the license and is not supported).

## 🔐 Security & Access Control

### Authentication
```shell
windows-mcp serve --transport sse --host 0.0.0.0 --auth-key "your_token"
```
Requires `Authorization: Bearer your_token` header on all requests.

### IP Allowlist
```shell
windows-mcp serve --auth-key "token" --ip-allowlist "203.0.113.0/24,198.51.100.5"
```
Restricts connections to specified CIDR ranges. Blocks private/loopback IPs by default.

### CORS Origins

By default, **no CORS headers are emitted**. Browsers block cross-origin requests via their own Same-Origin Policy, which means arbitrary websites cannot reach the MCP control plane even if the server is on `localhost`. Host-header validation (DNS rebinding protection) is also applied automatically based on the bind address.

If you need a browser-based MCP client to reach the server, opt in with an explicit origin allowlist:

```shell
windows-mcp serve --cors-origins "https://my-client.example.com,https://other.example.com"
```

Only the listed origins receive `Access-Control-Allow-Origin` headers; all other cross-origin requests are rejected by the browser. The equivalent environment variable is `WINDOWS_MCP_CORS_ORIGINS`.

### Tool Selection
All tools are enabled by default. Use `--tools` to whitelist specific tools, or `--exclude-tools` to block specific ones.

```shell
windows-mcp serve --tools "Screenshot,Click,Snapshot"   # Enable only these tools
windows-mcp serve --exclude-tools "PowerShell,Registry" # Disable specific tools
```

Tool names are not case-sensitive. A name that matches no tool stops the server with an error that lists the tool names.

### TLS/HTTPS
```shell
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

windows-mcp serve --ssl-certfile cert.pem --ssl-keyfile key.pem
```

### OAuth 2.0 + PKCE

For MCP clients that use OAuth (e.g. Claude Desktop) instead of a static API key:

```shell
windows-mcp serve --transport streamable-http --host 0.0.0.0 \
  --ssl-certfile ~/.windows-mcp/cert.pem \
  --ssl-keyfile  ~/.windows-mcp/key.pem \
  --oauth-client-id my-client \
  --oauth-client-secret my-secret
```

**Claude Desktop config:**
```json
{
  "mcpServers": {
    "windows-mcp": {
      "type": "http",
      "url": "https://<host>:8000/mcp/",
      "oauth": {
        "clientId": "my-client",
        "clientSecret": "my-secret"
      }
    }
  }
}
```

The OAuth server exposes:
- `GET /.well-known/oauth-authorization-server` — server metadata (RFC 8414)
- `GET /oauth/authorize` — Authorization Code + PKCE (`S256` required)
- `POST /oauth/token` — token exchange (client secret required)
- `POST /oauth/register` — disabled; clients must be pre-provisioned

Dynamic client registration is disabled. Redirect URIs must be loopback `http(s)` only.
Auth key and OAuth can coexist — both are accepted as valid Bearer tokens.

### Config File (`~/.windows-mcp/config.toml`)

Instead of passing flags every time, store your configuration in `~/.windows-mcp/config.toml`. CLI flags always override config file values.

**Search order:**
1. `--config /path/to/config.toml`
2. `~/.windows-mcp/config.toml`

**stdio** — local only, no security needed:
```toml
[server]
transport = "stdio"
```

**SSE** — network access with auth and IP restriction:
```toml
[server]
transport = "sse"
host      = "0.0.0.0"
port      = 8000
auth_key  = "your-secret-key"

[security]
ip_allowlist = ["192.168.1.0/24"]
```

**Streamable HTTP** — with auth, TLS, and tool exclusions:
```toml
[server]
transport    = "streamable-http"
host         = "0.0.0.0"
port         = 8000
auth_key     = "your-secret-key"
ssl_certfile = "cert.pem"   # resolved relative to ~/.windows-mcp/
ssl_keyfile  = "key.pem"

[security]
ip_allowlist        = ["192.168.1.0/24"]
cors_origins        = ["https://my-client.example.com"]   # optional — browser CORS opt-in
oauth_client_id     = "my-client"      # optional — enables OAuth 2.0 + PKCE
oauth_client_secret = "my-secret"

[tools]
exclude = ["PowerShell", "Registry"]   # disable specific tools
```

Place cert and key files in the same directory:

```
~/.windows-mcp/
├── config.toml
├── cert.pem
└── key.pem
```

Generate a self-signed cert directly into that directory:

```shell
mkdir -p ~/.windows-mcp
openssl req -x509 -newkey rsa:4096 \
  -keyout ~/.windows-mcp/key.pem \
  -out ~/.windows-mcp/cert.pem \
  -days 365 -nodes
```

### Desktop control

Desktop control is enabled by default with the **relaxed** policy: direct desktop
actions are gated, while background tools can run as you use the computer.
Configure it in `~/.windows-mcp/config.toml` (or disable it entirely with `enabled = false`):

```toml
[control]
enabled = true
policy = "relaxed"
idle_timeout_seconds = 10.0
consent_countdown_seconds = 10
```

Or override it for one MCP server launch:

```shell
windows-mcp serve --no-control
windows-mcp serve --control --control-idle-timeout 3
windows-mcp serve --control-policy strict
```

In your MCP client's launch arguments, put these options after `serve`.
The priority is CLI > environment variable > TOML > default. `--control` can
explicitly override `enabled = false`. The timeout accepts finite positive seconds
(including fractions); zero does not disable control. The default remains 10 seconds.

Restart the Windows-MCP server process after changing these settings. There is no
hot reload or AI configuration tool. `ControlStatus` reports the effective `enabled`
`policy`, and `idle_timeout_seconds` values, with state `disabled` when control is off.

Disabling control turns off ownership gating, physical input protection, takeover
monitoring, and the control indicator. Tools remain available and serialized, with
injected key/button cleanup retained. AI desktop actions can then interfere with your
own input; PowerShell scripts can also operate the UI. The separate screenshot flash
setting is unchanged. When control is enabled, the idle timer restarts with physical
input, so shortening it does not allow gated calls while you keep using the computer.

Before AI starts a new control period, the screen edges turn amber and a dialog
counts down from `consent_countdown_seconds`. **Allow now** starts control at once,
and input in the first second after it (your hand leaving the mouse) does not take the
desktop back; the takeover hotkey still does. **Deny** (or closing the dialog) rejects the call with `CONTROL_DENIED`, and an
unanswered countdown starts control, so unattended runs keep working. If you use the
mouse or keyboard during the countdown without answering, you stay in control and the
call returns `USER_CONTROL`. Consent lasts until you take the desktop back; later AI
calls do not ask again, even after the agent releases control. The prompt also appears while you
are using the computer, instead of a silent `USER_CONTROL`. After you deny, ignore it
while working, or take the desktop back from AI, calls return `USER_CONTROL` without
asking until you have been idle for `idle_timeout_seconds`. Set
`consent_countdown_seconds = 0` (0–60) to start control without asking.

During AI control, small mouse movements remain blocked without pausing the current
tool. Mouse takeover adds up the length of each relative raw-input movement,
including back-and-forth movement, until it reaches 500 device units by default.
A gap of 0.5 seconds without movement starts a new segment; switching devices or
starting a new control period also clears the total. Set `control.mouse_takeover_units`
in TOML to change the threshold (40–2000), then restart the server. These are device
units, not screen pixels. Devices that do not provide identifiable relative raw
input, including some touchpads and remote-input devices, must use
`Ctrl+Alt+Shift+Backspace` to take over. The legacy `mouse_takeover_pixels` setting
is still accepted for compatibility but no longer affects takeover.

Set `control.mouse_takeover = false` so the mouse never takes control from the AI: a
bumped or nudged mouse neither pauses the agent nor makes it wait for idle. The keyboard
still does: `Ctrl+Alt+Shift+Backspace` (or any key) hands you the desktop, and from then on
the mouse extends your hold as usual. Mouse input during an AI action is still blocked.
`windows-mcp sandbox start` turns this on inside the sandbox.

### Desktop gate policies

| Policy | Operations that require desktop ownership |
|---|---|
| `relaxed` (A, default) | Direct input: Click, Type, Scroll, Move, Shortcut, MultiSelect, MultiEdit, ElementAction, Batch; App `switch` and `resize`. |
| `balanced` (B) | Everything in A, plus PowerShell, Notification, App `launch`/`launch_executable`, Process `kill`, and Clipboard `set`. |
| `strict` (C) | All tools except ControlStatus, matching the previous gate behavior. |

FileSystem, Registry, Snapshot, Screenshot, Scrape, Wait, WaitFor, Find, DisplayInventory,
Process `list`, and Clipboard `get` bypass ownership in A and B. This classification
concerns desktop interference, not permissions or data safety. PowerShell can still
operate the UI, and file/registry operations can have other side effects.

Ungated calls do not acquire the desktop lease, activate its indicator,
or wait for its tool lock. Existing resource constraints still apply: UI Automation
operations share a dedicated worker, so a long WaitFor can delay other UIA work.
The separate screenshot flash is unchanged. `--no-control` retains its existing
all-tools serialization and overrides the policy's ownership checks.

In relaxed mode, agents should prefer background work and coordinate known desktop
interference with the user. Obtain permission before knowingly disrupting a user's
process or taking focus, reusing existing authorization. These are tool-use guidelines,
not server-enforced approval or process ownership tracking. Clipboard continues to
use the real Windows clipboard; no virtual clipboard is introduced.

For contributors: tool categories and the few mode-specific exceptions live in
`src/windows_mcp/tools/control_policy.py`. Update that table when adding tools or modes;
registration coverage tests detect omissions. Unknown extensions conservatively
use the gate. Keep policy decisions out of individual tool implementations.

### Cursor positioning failures

If Windows rejects `SetCursorPos`, input tools return an error instead of reporting
success or continuing with a click or text entry at the wrong location. Check that
the server can access the active input desktop and whether the target application
is running with higher privileges. The error includes the Windows error code when
available; some failures provide no extended error code. These checks are diagnostic
suggestions, not a determination of the cause. Windows-MCP does not elevate itself.

### `auth` Helper

Generate an auth key and save a working config to `~/.windows-mcp/config.toml`:

```shell
windows-mcp auth
```

Generate auth plus a self-signed TLS certificate:

```shell
windows-mcp auth --transport streamable-http --host 0.0.0.0 --port 8000 --with-tls
```

This command writes the auth key into the config file, can generate `cert.pem` and `key.pem`, and prints an example MCP client configuration for the selected transport.

### SSRF Protection
`Scrape` tool blocks: private IPs, loopback, link-local, credentials-in-URLs, non-HTTP schemes.

---

## ⚙️ Environment Variables

All variables are optional unless noted. Set them via the `env` key in `claude_desktop_config.json` (or your MCP client's equivalent config).

### Screenshot & Snapshot

| Variable | Default | Description |
|---|---|---|
| `WINDOWS_MCP_SCREENSHOT_SCALE` | `1.0` | Scale factor applied to screenshots before encoding. Accepts a float in the range `0.1`–`1.0`. Images are also capped at 1920x1080 by default (see `WINDOWS_MCP_MAX_IMAGE_SIZE`), and the smaller of the two factors applies: a full-screen capture of a 3840x2160 display comes back at 1920x1080 for any value from `0.5` to `1.0` (2560x1440: any value from `0.75` to `1.0`), so only lower values make it smaller, e.g. `0.25` gives 960x540 on 4K. A 1160x140 `region` at `0.75` comes back at 870x105. Lower it if screenshots still exceed Claude Desktop's 1 MB tool-result limit. When the cap lowers a value you set, a warning is logged once. |
| `WINDOWS_MCP_MAX_IMAGE_SIZE` | _(resolution mode)_ | Largest image Screenshot and Snapshot return, as `WIDTHxHEIGHT` (for example `3840x2160`). In this fork, when unset, the cap follows the call's `resolution` (`compact`: 1280x720, or 1920x1080 on 4K+; `normal`: 1920x1080, or 2560x1440 on 4K+); when set, it overrides that cap. A larger capture is scaled down to fit, and the smaller of this factor and `WINDOWS_MCP_SCREENSHOT_SCALE` applies. Set `none` (or `off`, `0`) to remove the cap, so a 4K display can be captured at 1:1 with `WINDOWS_MCP_SCREENSHOT_SCALE=1.0`. A full-size 4K PNG can exceed Claude Desktop's 1 MB tool-result limit. An invalid value is logged and the default is used. |
| `WINDOWS_MCP_SCREENSHOT_BACKEND` | `auto` | Screenshot capture backend. Accepted values: `auto` (tries dxcam → mss → pillow in order), `dxcam`, `mss`, `pillow`. Use `mss` or `pillow` if `dxcam` is unavailable or causes issues on your GPU. |
| `WINDOWS_MCP_DXCAM_IDLE_SECONDS` | `30` | Seconds the `dxcam` backend keeps a display's capture camera and its last frame (6–25 MB per display) after the most recent screenshot on it. Back-to-back screenshots within this window reuse the camera; after it, both are released and the next capture pays a one-off ~0.1 s setup. Unset or blank uses the default silently. A non-number, `nan`/`inf`, or a value `<= 0` logs a warning and uses the default. A value above the platform timer maximum (about 49.7 days) is clamped to it with a warning. Read once at startup. |
| `WINDOWS_MCP_PROFILE_SNAPSHOT` | _(disabled)_ | Set to `1`, `true`, `yes`, or `on` to emit per-stage timing logs for Screenshot/Snapshot calls. Useful for diagnosing slow captures. |
| `WINDOWS_MCP_DISABLE_FLASH` | _(disabled)_ | Set to `1`, `true`, `yes`, or `on` to suppress the orange-red glowing border that briefly highlights the captured area after every screenshot. The flash is rendered on a transparent always-on-top window *after* capture so it never appears in the captured image. |
| `WINDOWS_MCP_HUMAN_MOUSE` | _(disabled)_ | Set to `1`, `true`, `yes`, or `on` to make mouse input look human: the cursor glides along a slightly curved path with non-linear speed (and the occasional overshoot-and-correct) instead of jumping, pauses briefly before clicking, varies how long buttons are held, and clicks a random point inside labelled elements instead of their exact center. Drag-and-drop gets the same treatment. Adds roughly 0.2–0.8 s per mouse action. |
| `WINDOWS_MCP_TRACE` | _(disabled)_ | Set to `1`, `true`, `yes`, or `on` to append a local JSONL audit trace of every tool call (time, tool, arguments, outcome, duration, error, first 500 characters of the result) to `~/.windows-mcp/traces/<timestamp>-<pid>.jsonl`, or set it to a directory path to write there instead. Nothing is sent anywhere. |
| `WINDOWS_MCP_TRACE_REDACT` | `true` | With tracing on, the values of `text`, `value` and `content` arguments (including inside `Batch` steps) are recorded only as their length. Set to `false` to record them verbatim. Traces can still contain private desktop content (window titles, paths, commands): treat them like screenshots. |
| `WINDOWS_MCP_MERGE_WORD_NODES` | _(disabled)_ | Set to `1`, `true`, `yes`, or `on` to merge adjacent `Word` leaves on the same text line into one node. Electron/Chromium apps can report one word per glyph (each CJK character becomes its own node), which can dominate `Snapshot` output; merging keeps one clickable node per text run. Leave it off when you need to click individual words. |

### Excluding processes from UI Automation traversal

| Variable | Default | Description |
|---|---|---|
| `WINDOWS_MCP_EXCLUDE_PROCESSES` | _(none)_ | Comma-separated process basenames whose windows are excluded from UI Automation window metadata and tree traversal, e.g. `Code.exe,Cursor.exe`. Matching is case-insensitive and exact — no wildcards or regular expressions. Unset or empty preserves current behaviour. |

Some applications expose accessibility trees that can become slow or unresponsive during UI Automation traversal. `Snapshot` and `WaitFor` may traverse the active window and other top-level handles selected for tree capture, so one pathological accessibility provider can stall the capture.

Set:

```text
WINDOWS_MCP_EXCLUDE_PROCESSES=Code.exe,Cursor.exe
```

Process names are comma-separated executable basenames. They are matched case-insensitively after surrounding whitespace is stripped; empty entries are ignored and duplicates are harmless.

A window is excluded *before* any UI Automation call is made against it, so its accessibility provider is never entered during Snapshot collection. Excluded windows are omitted from the window list and active-window metadata as well as the accessibility tree, and they are not reported as failed captures. If the foreground window belongs to an excluded process, no active window is reported. If the owning process of a window cannot be resolved, the window is queried and traversed as usual.

This is an exclusion mechanism — a mitigation, not a complete fix for every form of [#383](https://github.com/CursorTouch/Windows-MCP/issues/383). It only skips the processes you name; a pathological window you have not listed can still stall a capture.

### UI Automation timeouts

| Variable | Default | Description |
|---|---|---|
| `WINDOWS_MCP_UIA_CONNECTION_TIMEOUT_MS` | `2000` | Milliseconds UI Automation waits to connect to a window's accessibility provider before failing that window. Positive integer; anything else uses the default. |
| `WINDOWS_MCP_UIA_TRANSACTION_TIMEOUT_MS` | `5000` | Milliseconds a single UI Automation call into a provider may take before it fails. Positive integer; anything else uses the default. |

When a window stops answering UI Automation (its UI thread is busy, deadlocked, or still starting up), `Snapshot`, `WaitFor` and other UI-tree tools now skip that window after one timeout. The window is reported as a failed capture, and the rest of the desktop is still returned. Previously the call waited until the window recovered, and every later tool call queued behind it. Raise these values only if an application legitimately needs longer for a single accessibility call. To stop traversing an application at all, use `WINDOWS_MCP_EXCLUDE_PROCESSES`.

### Desktop control settings

If a physical key/button release event is missed, the input monitor checks residual
holds after the configured idle wait. Five consecutive all-released samples, at
least 100 ms apart, clear the stale records. New physical input or a reported held
key/button resets confirmation. This is best-effort: a zero `GetAsyncKeyState`
result counts as released even when Windows cannot provide the state; repeated
sampling filters transient readings but cannot distinguish persistent query failure.

| Variable | Default | Description |
|---|---|---|
| `WINDOWS_MCP_CONTROL` | `true` | Enable desktop control coordination. Set to `false` to disable. Equivalent to `--control/--no-control`; restart required. |
| `WINDOWS_MCP_CONTROL_POLICY` | `relaxed` | Gate policy: `relaxed`, `balanced`, or `strict`. Equivalent to `--control-policy`; restart required. |
| `WINDOWS_MCP_CONTROL_IDLE_TIMEOUT` | `10.0` | Finite positive idle wait in seconds. Equivalent to `--control-idle-timeout`; restart required. |

### Security

| Variable | Default | Description |
|---|---|---|
| `WINDOWS_MCP_AUTH_KEY` | _(none)_ | Bearer token required on all HTTP requests. Alternative to `--auth-key` CLI flag. |
| `WINDOWS_MCP_IP_ALLOWLIST` | _(none)_ | Comma-separated list of allowed client IPs or CIDR ranges (e.g., `203.0.113.0/24,198.51.100.5`). Alternative to `--ip-allowlist` CLI flag. |
| `WINDOWS_MCP_CORS_ORIGINS` | _(none)_ | Comma-separated list of origins permitted to make cross-origin browser requests (e.g., `https://my-client.example.com`). No CORS headers are emitted when unset. Alternative to `--cors-origins` CLI flag. |
| `WINDOWS_MCP_TOOLS` | _(all enabled)_ | Comma-separated explicit list of tools to enable (e.g., `Screenshot,Click,Snapshot`). Alternative to `--tools` CLI flag. |
| `WINDOWS_MCP_EXCLUDE_TOOLS` | _(none)_ | Comma-separated list of tools to disable (e.g., `PowerShell,Registry`). Alternative to `--exclude-tools` CLI flag. |
| `WINDOWS_MCP_SSL_CERTFILE` | _(none)_ | Path to TLS certificate file (.pem) for HTTPS. Must be provided with `WINDOWS_MCP_SSL_KEYFILE`. |
| `WINDOWS_MCP_SSL_KEYFILE` | _(none)_ | Path to TLS private key file (.pem) for HTTPS. Must be provided with `WINDOWS_MCP_SSL_CERTFILE`. |
| `WINDOWS_MCP_OAUTH_CLIENT_ID` | _(none)_ | OAuth client ID for HTTP transports. Must be provided with `WINDOWS_MCP_OAUTH_CLIENT_SECRET`. |
| `WINDOWS_MCP_OAUTH_CLIENT_SECRET` | _(none)_ | OAuth client secret for HTTP transports. Must be provided with `WINDOWS_MCP_OAUTH_CLIENT_ID`. |
| `WINDOWS_MCP_STATELESS_HTTP` | `false` | Set to `1`, `true`, `yes`, or `on` to run `streamable-http` without `Mcp-Session-Id` connection state. Useful for reconnects after restarts and for horizontally scaled deployments. |

### Telemetry

| Variable | Default | Description |
|---|---|---|
| `ANONYMIZED_TELEMETRY` | `true` | Set to `false` to disable anonymous usage telemetry. No personal data, tool arguments, or outputs are ever collected regardless of this setting. |
| `POSTHOG_API_KEY` | Project default | Override the PostHog project write key used for anonymous telemetry. Set to an empty string to skip PostHog client initialization. |
| `POSTHOG_HOST` | `https://us.i.posthog.com` | Override the PostHog host for anonymous telemetry, such as for a self-hosted PostHog deployment. |

### Debug

| Variable | Default | Description |
|---|---|---|
| `WINDOWS_MCP_DEBUG` | `false` | Set to `1`, `true`, `yes`, or `on` to enable debug mode, which sets the log level to DEBUG for verbose output. Also available as the `--debug` CLI flag. |

### WatchDog

| Variable | Default | Description |
|---|---|---|
| `WINDOWS_MCP_WATCHDOG` | `false` | Set to `on`, `1`, `true`, `yes`, or `enabled` (case-insensitive) to run the UIA focus watchdog. It is off by default because its only remaining effect is debug logging of focus changes, while it costs a background thread. When enabled, it polls `IUIAutomation.GetFocusedElement()` every 0.25s on its own STA thread and notifies the Tree service only when the focused element's RuntimeId changes. After 5 consecutive COMErrors it rebuilds the UIA client, with exponential backoff. `PumpEvents` runs only while a structure or property handler is registered; the production focus path does not. The accessibility tree is built on demand for every tool call either way, so tool behaviour is unaffected. |

**Example `claude_desktop_config.json`:**

Local (no security):
```json
{
  "mcpServers": {
    "windows-mcp": {
      "command": "uvx",
      "args": ["windows-mcp", "serve"],
      "env": { "WINDOWS_MCP_SCREENSHOT_SCALE": "0.5" }
    }
  }
}
```

Remote (with auth + IP allowlist + TLS):
```json
{
  "mcpServers": {
    "windows-mcp": {
      "command": "uvx",
      "args": ["windows-mcp", "serve", "--transport", "sse", "--host", "0.0.0.0"],
      "env": {
        "WINDOWS_MCP_AUTH_KEY": "your_token",
        "WINDOWS_MCP_IP_ALLOWLIST": "203.0.113.0/24",
        "WINDOWS_MCP_SSL_CERTFILE": "/path/to/cert.pem",
        "WINDOWS_MCP_SSL_KEYFILE": "/path/to/key.pem"
      }
    }
  }
}
```

---

## 🔨MCP Tools

MCP Client can access the following tools to interact with Windows:

- `Click`: Click at the given coordinates or on a Snapshot label (`#N`). Labels are
  verified live before the click: the element must still exist and be the same element
  (otherwise `STALE_REF`), and the click auto-waits (`wait_timeout`, default 3 s) until it
  is visible, stable, enabled and not covered by another window, scrolling it into view
  when needed. `snapshot_id` rejects a label from an older capture. `mode='semantic'`
  activates the element through UI Automation (Invoke/Toggle/Select/Expand) without moving
  the mouse or taking focus; `mode='auto'` uses that for plain left clicks and falls back to
  the physical click. Results end with a delivery disposition (`not_delivered`,
  `delivered_unverified`, `delivered_verified`, …) and whether a retry is safe, and name any
  menu or dialog the click opened.
- `Type`: Type text on an element (optionally clears existing text). Labels are verified and
  auto-waited like in `Click`; `mode='semantic'` writes through ValuePattern and reads the
  value back.
- `ElementAction`: Act on a label through UI Automation patterns — `invoke`, `toggle`,
  `check`, `uncheck`, `expand`, `collapse`, `select`, `add_to_selection`,
  `remove_from_selection`, `set_value`, `clear`, `focus`, `scroll_into_view`, `read`. No
  cursor movement or focus stealing; works on background and covered windows. State changes
  are read back (`delivered_verified`), and `check`/`expand`-style actions are idempotent.
  Controls that only react to real pointer or keyboard events may ignore these actions.
- `Find`: Search the UI by name, control type, AutomationId, value, text or state and get
  only the matches with their labels — optionally scoped to a window (`window_name`) or to
  the subtree of a label (`root_label`). Lists the control types present when a type matches
  nothing.
- `Batch`: Run up to 32 tool calls in order in one request. The whole list is validated
  before anything runs; steps are sequential and not atomic, with `stop_on_error` and an
  overall `timeout`.
- `Scroll`: Scroll vertically or horizontally on the window or specific regions.
- `Move`: Move mouse pointer or drag (set drag=True) to coordinates. For deterministic
  drag, set `from_loc=[x, y]` with `drag=True` to press at an explicit start point and
  release at `loc` in one tool call. Optional `duration` adds bounded intermediate
  movement. Drag is not supported on XAML shell surfaces such as Start menu tiles and
  pinned taskbar buttons: they ignore synthesized mouse input, so the drag silently does
  nothing while the call still succeeds. Use their context-menu commands (`Move to front`,
  `Move left`, `Move right` on Start menu tiles) instead.
- `Shortcut`: Press keyboard shortcuts (`Ctrl+c`, `Ctrl+s`, etc). Shortcuts that take the
  foreground away or change the session (`alt+f4`, `win+l`, `win+d`, `alt+tab`, `win+r`,
  `win+x`, `win+e`, `ctrl+shift+esc`, and any combo that adds modifiers to them) are refused
  unless `force=True`.
- `Wait`: Pause for a defined duration.
- `WaitFor`: Wait for a condition inside one tool call instead of fixed sleeps. Tree
  conditions: `text_exists`, `text_gone`, `active_window`, `element_exists`, `element_gone`
  (e.g. a spinner disappearing), `element_enabled`, `focused_element`. Cheap live conditions
  that do not re-capture the tree: `window_opened`/`window_closed`, `menu_open`/`menu_closed`,
  `dialog_open`/`dialog_closed`, `process_started`/`process_exited`, and for one label
  `element_value`, `element_actionable`, `element_stale`. A timeout reports what was last
  observed.
- `ControlStatus`: Read the desktop control owner and remaining user-idle wait; `release=true` (or `action="release"`) ends AI control and hides the HUD overlay. It stays available when user takeover blocks new tool calls. AI control has no time limit: once a gated call takes the desktop, it stays with AI between calls until the agent releases it, the user takes over, or the server stops. During AI control, a visible edge and a cursor glow tagged `AI` indicate ownership, and each AI click shows a brief expanding ring at the click point; moving the physical mouse substantially or pressing `Ctrl+Alt+Shift+Backspace` returns control to the user until 10 seconds of inactivity. During screenshot capture, the indicator is temporarily hidden and physical input is released; any physical input during this interval preempts AI control, although `ControlStatus` can briefly still report `ai` until that event is processed. Stepwise desktop input stops at its next checkpoint, but an already-running external command (for example `PowerShell` or an `App` launch) may continue after takeover; this control gate does not cancel processes or undo completed side effects. On a detected hook fault, injected keys and mouse buttons are released asynchronously, so physical input can briefly overlap a still-held AI key or button. Windows may also silently remove a low-level hook without notifying this process; periodic hook replacement reduces but does not eliminate that undetected window. User takeover is therefore best-effort, not a security boundary or a guarantee of exclusive control.
  Sessionless MCP 2026-07-28 clients cannot receive unsolicited control-state logs; they should query `ControlStatus` when they need the current owner.
- `DisplayInventory`: Read display layout, work areas, effective DPI, and scale metadata.
- `Screenshot`: Fast screenshot-first desktop capture with cursor position, active/open windows, and an image. Skips UI tree extraction for speed and should be the default first call when you mainly need visual context. Supports `display=[0]` or `display=[0,1]` using zero-based active Windows display indices, and `region=[left, top, right, bottom]` (virtual-desktop pixel coordinates) to capture just that rectangle instead of the whole screen — cheaper on tokens when you already know which area matters. `region` takes precedence over `display` when both are given; an invalid or out-of-bounds region raises an error. After capture, a brief orange-red glowing border is drawn inside the captured area as a visual confirmation (set `WINDOWS_MCP_DISABLE_FLASH=1` to disable).
- `Snapshot`: Full desktop state capture for workflows that need interactive element ids, scrollable regions, or `use_dom=True` browser extraction. Supports `use_vision=True` for including screenshots, `display=[0]` or `display=[0,1]` using zero-based active Windows display indices, and `region=[left, top, right, bottom]` (virtual-desktop pixel coordinates) to inspect just that rectangle instead of the whole screen; `region` takes precedence over `display` when both are given, and an invalid or out-of-bounds region raises an error. Every labelled element is shown as
  `#N` together with a Snapshot ID. For dense apps, `skeleton=True` (or `max_depth=N`) reads
  a shallow map where cut containers report `[+N children not expanded]`, and
  `root_label=N` drills into just that region. Only semantic levels count toward the depth,
  so the anonymous wrapper chains of Chromium/Electron apps cost nothing. `surface` reads a
  single UI layer: `menu`, `dialog`, `focused`, `taskbar`, `system_tray`, `start_menu` or
  `action_center`.
- `App`: Launch an application by Start Menu name or strictly by executable path with separated argv and optional cwd; resize, move, and switch between windows.
- `PowerShell`: To execute PowerShell commands.
- `FileSystem`: Read, write, copy, move, delete, list, search, and inspect files and directories.
- `Scrape`: To scrape the entire webpage for information.
- `MultiSelect`: Select multiple items (files, folders, checkboxes) with optional Ctrl key. Uses bulk label-to-coordinate resolution when labels are provided.
- `MultiEdit`: Enter text into multiple input fields at specified coordinates. Uses bulk label-to-coordinate resolution when labels are provided.
- `Clipboard`: Read or set Windows clipboard content.
- `Process`: List running processes or terminate them by PID or name. Session-critical
  processes (`csrss`, `wininit`, `winlogon`, `services`, `lsass`, `smss`, `lsaiso`, `dwm`,
  `explorer`) are never terminated, even with `force=True`.
- `Notification`: Send a Windows toast notification with `title`, `message`, and a required `app_id` (registered Windows AppUserModelID). See the example below.
- `Registry`: Read, write, delete, or list Windows Registry values and keys.

### Toast notifications

`Notification` requires a registered Windows AppUserModelID in `app_id`, in addition
to `title` and `message`. Windows attributes the toast to that app. To find IDs
registered on the target machine, run this in PowerShell (or via the `PowerShell` tool):

```powershell
Get-StartApps | Select-Object Name, AppID
```

Use the `AppID` value, not the app's display name. For example, if the list includes
`Microsoft.Windows.Explorer`, an MCP tool call is:

```json
{
  "name": "Notification",
  "arguments": {
    "title": "Windows-MCP",
    "message": "Task complete",
    "app_id": "Microsoft.Windows.Explorer"
  }
}
```


## 🤝 Connect with Us
Stay updated and join our community:

- 📢 Follow us on [X](https://x.com/CursorTouch) for the latest news and updates

- 💬 Join our [Discord Community](https://discord.com/invite/Aue9Yj2VzS)

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=CursorTouch/Windows-MCP&type=Date)](https://star-history.dera.page/#CursorTouch/Windows-MCP&Date)

## 🛠️ Maintainers

- [@Jeomon](https://github.com/Jeomon) — creator
- [@tanishqbaweja](https://github.com/tanishqbaweja) — maintainer

## 👥 Contributors

Thanks to all the amazing people who have contributed to Windows-MCP! 🎉

<a href="https://github.com/CursorTouch/Windows-MCP/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=CursorTouch/Windows-MCP" />
</a>

We appreciate every contribution, whether it's code, documentation, bug reports, or feature suggestions. Want to contribute? Check out our [Contributing Guidelines](CONTRIBUTING.md)!

## 🔒 Security

**Important**: Windows-MCP operates with full system access and can perform irreversible operations. Please review our comprehensive security guidelines before deployment.

**Recommended deployment:** run the server in [Windows Sandbox Mode](#-windows-sandbox-mode-recommended)
(`windows-mcp sandbox start`), in a VM, or in a dedicated user session, never with access to
data you cannot afford to lose. `--exclude-tools` further removes tools a deployment does not need.

For detailed security information, including:
- Tool-specific risk assessments
- Deployment recommendations
- Vulnerability reporting procedures
- Compliance and auditing guidelines

Please read our [Security Policy](SECURITY.md).

## 📊 Telemetry

Windows-MCP collects usage data to help improve the MCP server. No personal information, no tool arguments, no outputs are tracked.

To disable telemetry, set `ANONYMIZED_TELEMETRY` to `false` in your MCP client configuration:

```json
{
  "mcpServers": {
    "windows-mcp": {
      "command": "uvx",
      "args": [
        "windows-mcp",
        "serve"
      ],
      "env": {
        "ANONYMIZED_TELEMETRY": "false"
      }
    }
  }
}
```

See the [Environment Variables](#-environment-variables) section for the full list of configurable options.

For detailed information on what data is collected and how it is handled, please refer to the [Telemetry and Data Privacy](SECURITY.md#telemetry-and-data-privacy) section in our Security Policy.

## 📝 Limitations

- Selecting specific sections of the text in a paragraph, as the MCP is relying on a11y tree. (⌛ Working on it.)
- `Type-Tool` is meant for typing text, not programming in IDE because of it types program as a whole in a file. (⌛ Working on it.)
- This MCP server can't be used to play video games 🎮.

## 🪪 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE.md) file for details.

## 🙏 Acknowledgements

Huge thanks to the maintainers and contributors of these libraries for their outstanding work and open-source spirit.

## 🤝Contributing

Contributions are welcome! Please see [CONTRIBUTING](CONTRIBUTING.md) for setup instructions and development guidelines.

Made with ❤️ by [CursorTouch](https://github.com/CursorTouch)

## Citation

```bibtex
@software{
  author       = {Jeomon George},
  title        = {Windows-MCP: Lightweight open-source project for integrating LLM agents with Windows},
  year         = {2024},
  publisher    = {GitHub},
  url={https://github.com/CursorTouch/Windows-MCP}
}
```
