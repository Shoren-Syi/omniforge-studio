# Linux Headless Deployment Guide

> Detailed setup, environment variables, workspace isolation, and verification guide for **`OmniForge-Headless-7.0.zip`**.
>
> Back to [README](../README.md) · [简体中文](../README.zh-CN.md)

---

## How It Works

The Linux headless distribution runs OmniForge's native Web engine inside headless **Chromium** (via Playwright), while **Node.js 22+** manages MCP stdio, HTTP/REST endpoints, and workspace file I/O. **FFmpeg** encodes compositor video frames and mixed audio into H.264/AAC MP4 files.

It preserves the exact **80 tool definitions**, **2 MCP resources**, parameter schemas, and **MCP `2024-11-05`** framing from the Windows desktop build.

---

## Requirements

- **Linux x86-64** (verified on Ubuntu x86-64 / WSL 2)
- **Node.js `>= 22`**
- **Chromium** (installed via Playwright or an existing system binary)
- **FFmpeg** on `PATH` with `libx264` and `aac` encoders (required for MP4 export)

---

## Installation & Smoke Test

```sh
unzip OmniForge-Headless-7.0.zip -d /opt/omniforge-headless
cd /opt/omniforge-headless

# Install Node dependencies
npm ci

# Install Chromium + OS dependencies
npx playwright install --with-deps chromium

# Run the built-in end-to-end smoke test
npm run smoke
```

> [!NOTE]
> In container or sandbox environments where Chromium OS dependencies are already present, run `npx playwright install chromium`, or point `OMNIFORGE_CHROMIUM` directly to an installed Chromium binary. See [Playwright Browsers](https://playwright.dev/docs/browsers) for advanced flags.

---

## Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `OMNIFORGE_WORKSPACE` | `./workspace` | Root directory for all input media, project files, autosaves, and rendered exports. All relative paths resolve against this directory. |
| `OMNIFORGE_PORT` | `47890` | Local TCP port used when starting HTTP mode (`node omniforge.mjs --http` or `npm start`). |
| `OMNIFORGE_FFMPEG` | `ffmpeg` (on `PATH`) | Explicit path to the `ffmpeg` executable used for H.264/AAC MP4 encoding. |
| `OMNIFORGE_CHROMIUM` | Playwright Chromium | Explicit path to a system Chromium executable to avoid downloading a bundled browser. |

---

## Running Modes

### 1. MCP Stdio Mode (Recommended for Local Agents)

Configure your MCP client to spawn `omniforge.mjs --mcp` directly inside the same Linux environment or sandbox:

```json
{
  "mcpServers": {
    "omniforge": {
      "command": "node",
      "args": ["/opt/omniforge-headless/omniforge.mjs", "--mcp"],
      "env": {
        "OMNIFORGE_WORKSPACE": "/data/omniforge-job"
      }
    }
  }
}
```

- `stdout` emits **strictly MCP JSON-RPC 2.0** messages (`tools/list`, `tools/call`, `resources/read`).
- Diagnostic logs are emitted on `stderr`.

### 2. HTTP & REST Mode

```sh
OMNIFORGE_WORKSPACE=/data/omniforge-job OMNIFORGE_PORT=47890 npm start
```

Verify with `curl`:

```sh
# Health check
curl -fsS http://127.0.0.1:47890/api/health

# Execute a tool via REST
curl -fsS -X POST http://127.0.0.1:47890/api/command \
  -H 'Content-Type: application/json' \
  -d '{"tool":"project_new","args":{"name":"Cloud render","width":640,"height":360}}'

# Call MCP over HTTP JSON-RPC
curl -fsS -X POST http://127.0.0.1:47890/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

> [!CAUTION]
> HTTP mode binds to `127.0.0.1` for local inter-process calls and does not enforce built-in authentication. Always place an authenticated gateway or SSH tunnel in front of it if remote clients need access.

---

## Workspace, Media & Session Model

- **Local Workspace Assets**: All media inputs and rendered outputs live under `OMNIFORGE_WORKSPACE`. External URLs should be downloaded into the workspace first before referencing them in clips.
- **One Scene per Process**: Each runtime process manages a single active scene and executes tool calls sequentially. For parallel rendering jobs, launch separate processes with isolated `OMNIFORGE_WORKSPACE` directories.
- **Persistence & Autosave**: Save explicitly with `project_save` and restore with `project_load`. Periodic autosaves are written to `.omniforge-autosave.json` inside the workspace and can be loaded via `project_load`.
