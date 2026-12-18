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
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux-334155?style=for-the-badge)](#-downloads--quick-start)
[![Downloads](https://img.shields.io/github/downloads/Shoren-Syi/omniforge-studio/total?style=for-the-badge&color=7C3AED&label=Downloads)](https://github.com/Shoren-Syi/omniforge-studio/releases)
[![License](https://img.shields.io/badge/License-Proprietary%20Binary-64748B?style=for-the-badge)](./LICENSE)

**English** · [简体中文](./README.zh-CN.md)

[Showcase](#-rendered-demo-showcase) · [Highlights](#-highlights) · [Architecture](#-architecture) · [Downloads](#-downloads--quick-start) · [80 Tools](./docs/TOOLS.md) · [Full Guide](./docs/GUIDE_EN.md)

</div>

---

**OmniForge Studio** is an AI-driven 2D/3D creative editing, compositing, and rendering studio built natively around the **Model Context Protocol (MCP)**. It unifies timeline video editing, motion graphics, 2D painting, PBR 3D modeling, and local rendering behind **80 deterministic tools** and **2 live MCP resources**.

> **Binary Distribution:** Closed-source releases are licensed under the [OmniForge Studio Binary License](./LICENSE). Always verify `SHA256SUMS.txt` before execution.

## 🎬 Rendered Demo Showcase

End-to-end local render produced by OmniForge Studio (`aurelia_showcase` — PBR 3D scene, custom shaders, camera orbit, and audio mix):

[![OmniForge Studio Rendered Contact Sheet](./assets/aurelia_contact_sheet.png)](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/aurelia_showcase.mp4)

👉 [**Watch / Download Full Demo Video (`aurelia_showcase.mp4`, 3.81 MB, H.264/AAC)**](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/aurelia_showcase.mp4)

## ✨ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 Video Editing &amp; Audio DSP (18 tools)</h3>
      Multi-track timeline, 17 blend modes, ripple delete, 10 transitions, styled SRT subtitles, 3-band EQ, sidechain auto-ducking, and beat/silence detection.
    </td>
    <td width="50%" valign="top">
      <h3>✨ Motion, Grading &amp; Shaders (14 tools)</h3>
      Cubic-bezier keyframes, audio-reactive expressions, real-time WebGL2 GLSL shaders, 3-way color grading, Adobe <code>.cube</code> 3D LUTs, and histogram scopes.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 2D Painting, Masks &amp; Filters (6 tools)</h3>
      Procedural 2D paint canvas, brush presets, feathered vector masks &amp; track mattes, non-destructive layer styles, and 22 pixel filters.
    </td>
    <td width="50%" valign="top">
      <h3>🧊 3D Modeling, CSG &amp; IK (17 tools)</h3>
      19 primitives/SVG extrusions, 11 modifiers, BSP-CSG booleans, 2D-to-3D PBR texture binding, skeletal joints, 2-bone IK, studio IBL, and auto framing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 AI Self-Inspection &amp; Safety (17 tools)</h3>
      Semantic scene summaries, 2D/3D overlap checks (<code>layout_check</code>), viewport contact sheets, checkpoints, and atomic <code>batch_execute</code> rollback.
    </td>
    <td width="50%" valign="top">
      <h3>📦 Local Pipelines &amp; Export (8 tools)</h3>
      Pure-local H.264/AAC MP4, 16-bit Stereo WAV, PNG, and GLB/OBJ/STL export, plus built-in <code>video_edit_pipeline</code> and <code>physics_bake</code>.
    </td>
  </tr>
</table>

## 🧠 Architecture

```mermaid
flowchart LR
    AI["AI Agent / MCP Client<br/>(Claude · Cursor · Antigravity)"]
    AI -->|"MCP stdio / HTTP /api/*"| RT

    subgraph RT["OmniForge Studio 7.0 Runtime"]
      WIN["Windows: OmniForge.exe (--mcp)"]
      LNX["Linux: Node.js 22+ · Playwright"]
      ENG["Unified Studio Engine (80 Tools · Three.js · WebGL2 · WebAudio)"]
      WIN --> ENG
      LNX --> ENG
    end

    ENG --> MP4["MP4 · WAV · PNG · GLB"]
```

## 📦 Downloads & Quick Start

Published on [**GitHub Releases (`v7.0.0`)**](https://github.com/Shoren-Syi/omniforge-studio/releases/latest) with [`SHA256SUMS.txt`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/SHA256SUMS.txt):

| Build | Asset | Size | Usage |
| :--- | :--- | :---: | :--- |
| **Windows Desktop** | [`OmniForge.exe`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge.exe) | 2.19 MB | Desktop UI or `OmniForge.exe --mcp` stdio entry |
| **Linux Headless** | [`OmniForge-Headless-7.0.zip`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge-Headless-7.0.zip) | 396 KB | Unpack, `npm ci`, `npx playwright install --with-deps chromium` |

```json
{ "mcpServers": { "omniforge": { "command": "C:\\Path\\To\\OmniForge.exe", "args": ["--mcp"] } } }
```

## 📖 Documentation (`docs/`)

- **[Full Setup, REST API & `batch_execute` Recipe](./docs/GUIDE_EN.md)** · **[完整中文接口指南](./docs/GUIDE_ZH.md)**
- **[Complete 80-Tool MCP Reference](./docs/TOOLS.md)** · **[Linux Headless Guide](./docs/LINUX_HEADLESS.md)**
- **[Changelog](./CHANGELOG.md)** · **[Security Policy](./SECURITY.md)** · **[License](./LICENSE)**
