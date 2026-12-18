<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="OmniForge Studio — AI-Driven 2D/3D Editing, Compositing & Rendering via MCP" src="./assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Release](https://img.shields.io/github/v/release/Shoren-Syi/omniforge-studio?style=for-the-badge&color=1A73E8&label=Release)](https://github.com/Shoren-Syi/omniforge-studio/releases/latest)
[![MCP Protocol](https://img.shields.io/badge/MCP-2024--11--05-E04F16?style=for-the-badge)](https://modelcontextprotocol.io/)
[![MCP Tools](https://img.shields.io/badge/Tools-80%20MCP%20Tools-15803D?style=for-the-badge)](./docs/TOOLS.md)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux-334155?style=for-the-badge)](#downloads)
[![Downloads](https://img.shields.io/github/downloads/Shoren-Syi/omniforge-studio/total?style=for-the-badge&color=7C3AED&label=Downloads)](https://github.com/Shoren-Syi/omniforge-studio/releases)

**English** · [简体中文](./README.zh-CN.md)

[Features](#highlights) · [Downloads](#downloads) · [Quick Start](#quick-start) · [MCP Setup](#mcp-configuration) · [REST API](#http--rest-api) · [80 Tools](./docs/TOOLS.md) · [Linux Guide](./docs/LINUX_HEADLESS.md)

</div>

---

**OmniForge Studio** is an AI-driven 2D/3D creative editing, compositing, and rendering studio built natively around the **Model Context Protocol (MCP)**. It unifies timeline video editing, motion graphics, procedural 2D painting, PBR 3D modeling, and local media rendering behind **80 deterministic tools** and **2 live MCP resources** — shipping as both a lightweight **Windows desktop app** and a **Linux headless runtime**.

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 Video Editing &amp; Audio DSP (18 tools)</h3>
      Multi-track timeline with 17 blend modes, ripple delete, track mute/solo/lock, markers, 10 transitions, styled SRT subtitles, 3-band EQ, compressor, sidechain auto-ducking, procedural audio synthesis, and beat/silence detection.
    </td>
    <td width="50%" valign="top">
      <h3>✨ Motion, Grading &amp; Shaders (14 tools)</h3>
      Cubic-bezier keyframes, 2D parenting &amp; null controllers, AE-style audio-reactive expressions, real-time WebGL2 custom GLSL shaders, 3-way Lift/Gamma/Gain, RGB tone curves, Adobe <code>.cube</code> 3D LUTs, and histogram scopes.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 2D Painting, Masks &amp; Filters (6 tools)</h3>
      Programmatic 2D paint canvas (SVG paths, flood fill, clone stamp, noise), reusable brush presets, feathered vector masks &amp; alpha/luma track mattes, non-destructive layer styles, and 22 pixel filters.
    </td>
    <td width="50%" valign="top">
      <h3>🧊 3D Modeling, CSG, Rigging &amp; IK (17 tools)</h3>
      19 3D primitives/particles/SVG extrusions, 11 mesh modifiers, BSP-CSG booleans, UV projection, live 2D-to-3D multi-channel PBR texture binding, skeletal joints, 2-bone analytical IK, studio IBL, and automated camera framing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 AI Self-Inspection &amp; Safety (17 tools)</h3>
      Semantic scene summaries, 2D/3D overlap &amp; clipping detection (<code>layout_check</code>), multi-frame viewport contact sheets, named memory checkpoints, full undo history jump, and atomic <code>batch_execute</code> with automatic rollback.
    </td>
    <td width="50%" valign="top">
      <h3>📦 Local Pipelines &amp; Media Export (8 tools)</h3>
      Pure-local H.264/AAC MP4 export, 16-bit PCM Stereo WAV mixdown, PNG renders, GLB/OBJ/STL 3D export, plus built-in <code>video_edit_pipeline</code>, <code>image_pipeline</code>, <code>scene_detect</code>, and rigid-body <code>physics_bake</code>.
    </td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    AI["AI Agent / MCP Client<br/>(Claude · Cursor · Antigravity · Custom)"]
    AI -->|"MCP stdio (JSON-RPC 2.0)"| RT
    AI -->|"HTTP /mcp &amp; /api/*"| RT

    subgraph RT["OmniForge Studio 7.0 Runtime"]
      direction TB
      WIN["Windows Desktop<br/>OmniForge.exe (--mcp)"]
      LNX["Linux Headless<br/>Node.js 22+ · Playwright Chromium"]
      ENG["Unified Studio Engine<br/>80 Tools · 2 MCP Resources<br/>Three.js · WebGL2 · Canvas2D · WebAudio"]
      WIN --> ENG
      LNX --> ENG
    end

    ENG -->|"FFmpeg H.264 / AAC"| MP4["MP4 Video"]
    ENG -->|"16-bit PCM"| WAV["WAV Audio"]
    ENG -->|"Composite Frame"| PNG["PNG Image"]
    ENG -->|"3D Scene"| M3D["GLB · OBJ · STL"]
```

## Downloads

All official builds and verification checksums are published on [**GitHub Releases**](https://github.com/Shoren-Syi/omniforge-studio/releases/latest).

| Build | Asset | Size | Platform | Usage |
| :--- | :--- | :---: | :--- | :--- |
| **Windows Desktop** | [`OmniForge.exe`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge.exe) | 2.19 MB | Windows x64 | Launch the desktop studio UI, or start its MCP stdio server via `OmniForge.exe --mcp`. |
| **Linux Headless** | [`OmniForge-Headless-7.0.zip`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge-Headless-7.0.zip) | 396 KB | Linux x64 (Node 22+) | Unpack and install Playwright Chromium + FFmpeg to run headless MCP stdio or HTTP/REST. |
| **Checksums** | [`SHA256SUMS.txt`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/SHA256SUMS.txt) | 175 B | All | Verify binary integrity before running. |

<details>
<summary><strong>Verify SHA-256 Checksums (v7.0.0)</strong></summary>

```text
3ed00c0902133c0e40b834e22ec52038869022513b657f25835554d0dee1be19  OmniForge.exe
07aecdf8f11f686db375e37f2d2d4de008c66a93143a1b195b1fb0f0c81cad2e  OmniForge-Headless-7.0.zip
```

**Linux / macOS:**

```sh
sha256sum -c SHA256SUMS.txt
```

**Windows (PowerShell):**

```powershell
Get-FileHash .\OmniForge.exe -Algorithm SHA256
```

</details>

## Quick Start

### Windows Desktop

1. Download [`OmniForge.exe`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge.exe) from the latest release.
2. Double-click `OmniForge.exe` to open the desktop workspace, or invoke `OmniForge.exe --mcp` directly from an MCP client.

### Linux Headless Runtime

> **Prerequisites:** **Node.js 22+** and **FFmpeg** (with `libx264` and `aac` encoders available on `PATH`, or pointed to via `OMNIFORGE_FFMPEG`).

```sh
unzip OmniForge-Headless-7.0.zip -d /opt/omniforge-headless
cd /opt/omniforge-headless

npm ci
npx playwright install --with-deps chromium
npm run smoke
```

> [!TIP]
> If your sandbox already has Chromium system libraries installed, run `npx playwright install chromium` or point `OMNIFORGE_CHROMIUM` to an existing Chromium executable. See the full [Linux Headless Guide](./docs/LINUX_HEADLESS.md) for environment variables and session rules.

## MCP Configuration

OmniForge implements **MCP protocol `2024-11-05`** (`tools/list`, `tools/call`, and `resources/read`). Stdout carries pure MCP JSON-RPC traffic; diagnostics are written to stderr.

### Linux Headless (`mcpServers`)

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

### Windows Desktop (`mcpServers`)

```json
{
  "mcpServers": {
    "omniforge": {
      "command": "C:\\Path\\To\\OmniForge.exe",
      "args": ["--mcp"]
    }
  }
}
```

### Built-in MCP Resources

| Resource URI | Format | Purpose |
| :--- | :---: | :--- |
| `omniforge://guide` | `text/markdown` | Embedded AI agent manual covering best-practice workflows, coordinate conventions, expressions, and GLSL shaders (also accessible via `get_ai_manual`). |
| `omniforge://state/summary` | `application/json` | Live semantic summary of active clips, 3D objects, projected screen bounding boxes, effects, and checkpoints. |

## HTTP & REST API

Start the headless runtime in HTTP mode (binds locally to `127.0.0.1:47890` by default; override with `OMNIFORGE_PORT`):

```sh
OMNIFORGE_WORKSPACE=/data/omniforge-job npm start
```

| Endpoint | Method | Description |
| :--- | :---: | :--- |
| `/api/health` | `GET` | Runtime health check |
| `/api/tools` | `GET` | List all 80 tool schemas |
| `/api/guide` | `GET` | Fetch embedded AI manual |
| `/api/command` | `POST` | Execute a single tool (`{"tool": "...", "args": {...}}`) |
| `/mcp` | `POST` | JSON-RPC 2.0 MCP endpoint |

```sh
curl -fsS http://127.0.0.1:47890/api/health

curl -fsS -X POST http://127.0.0.1:47890/api/command \
  -H 'Content-Type: application/json' \
  -d '{"tool":"project_new","args":{"name":"Cloud render","width":640,"height":360}}'

curl -fsS -X POST http://127.0.0.1:47890/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

> [!WARNING]
> The HTTP server is designed for **local processes** (`127.0.0.1`). If accessed from another host, place it behind an authenticated reverse proxy or gateway.

## Example AI Recipe

Create a 3D product showcase with a custom painted PBR texture, orbiting camera, procedural beat track, and animated title in a single atomic `batch_execute` call:

<details>
<summary><strong>View JSON payload (<code>batch_execute</code>)</strong></summary>

```json
{
  "tool": "batch_execute",
  "args": {
    "commands": [
      { "tool": "project_new", "args": { "name": "Product Demo", "width": 1280, "height": 720, "fps": 30, "duration": 4, "background": "#F0F2F6" } },
      { "tool": "paint_ops", "args": { "clipId": "brand_tex", "ops": [
        { "op": "gradient", "colors": ["#1A73E8", "#0F172A"] },
        { "op": "text", "x": 0.5, "y": 0.5, "text": "OMNI", "color": "#FFFFFF", "fontSize": 140 }
      ]}},
      { "tool": "mesh_create", "args": { "id": "prod", "kind": "cylinder", "pos": [0, 0.2, 0] } },
      { "tool": "mesh_bind_texture", "args": { "meshId": "prod", "clipId": "brand_tex" } },
      { "tool": "camera_animate", "args": { "style": "orbit", "start": 0, "duration": 4, "amount": 3.14 } },
      { "tool": "audio_generate", "args": { "kind": "beat", "bpm": 120, "start": 0, "duration": 4 } },
      { "tool": "clip_add", "args": { "id": "title", "type": "text", "text": "OMNIFORGE STUDIO", "start": 0.2, "duration": 3.6, "y": 0.85, "color": "#111318" } },
      { "tool": "text_animate", "args": { "clipId": "title", "style": "pop_in" } }
    ]
  }
}
```

</details>

## Documentation

- 📖 [**Complete 80-Tool MCP Reference**](./docs/TOOLS.md) — Every tool grouped across all 6 modules with parameters and descriptions.
- 🐧 [**Linux Headless Deployment Guide**](./docs/LINUX_HEADLESS.md) — Environment variables, workspace isolation, autosave recovery, and smoke testing.
- 📋 [**Changelog**](./CHANGELOG.md) — Release history and asset details.
- 🛡️ [**Security Policy**](./SECURITY.md) — Checksum verification and local HTTP exposure guidance.

## Verification Scope

The **v7.0.0** Linux headless package retains all **80 tool definitions** and **2 MCP resources** from the Windows desktop build and passed end-to-end smoke tests on **Ubuntu x86-64 (WSL 2)** covering:

- MCP stdio (`2024-11-05`), HTTP `/mcp`, and REST `/api/*` endpoints
- 2D/3D scene operations and atomic `batch_execute` rollback
- Project persistence (`project_save` / `project_load` / `.omniforge-autosave.json`)
- Export & readback verification for **PNG**, **GLB**, **WAV**, and **H.264/AAC MP4**

---

<div align="center">
  <sub>Built for AI-native 2D/3D production workflows · <a href="https://github.com/Shoren-Syi/omniforge-studio/releases">Download Latest Release</a></sub>
</div>
