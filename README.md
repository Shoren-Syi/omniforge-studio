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
[![License](https://img.shields.io/badge/License-Proprietary%20Binary-64748B?style=for-the-badge)](./LICENSE)

**English** · [简体中文](./README.zh-CN.md) · [Full Setup Guide](./docs/GUIDE_EN.md) · [80 Tools](./docs/TOOLS.md) · [Linux Guide](./docs/LINUX_HEADLESS.md)

</div>

---

**OmniForge Studio** is an AI-driven 2D/3D creative editing, compositing, and rendering studio built around the **Model Context Protocol (MCP)**. It exposes **80 deterministic tools** and **2 live MCP resources** across timeline video editing, motion graphics, 2D painting, PBR 3D modeling, and local H.264/MP4, WAV, PNG, and GLB export.

> **Distribution Notice:** Prebuilt closed-source binaries are distributed under the [OmniForge Studio Binary License](./LICENSE). Verify `SHA256SUMS.txt` before running.

## Rendered Demo Showcase

Rendered locally end-to-end by OmniForge Studio (`aurelia_showcase` — 3D PBR scene, shaders, camera motion, and audio mix):

[![OmniForge Studio Rendered Contact Sheet](./assets/aurelia_contact_sheet.png)](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/aurelia_showcase.mp4)

👉 [**Watch / Download Full Demo Video (`aurelia_showcase.mp4`, 3.81 MB, H.264/AAC)**](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/aurelia_showcase.mp4)

## Core Capabilities (80 MCP Tools)

- **Video & Audio DSP (18)** — Multi-track timeline, 17 blend modes, transitions, SRT subtitles, 3-band EQ, sidechain ducking.
- **Motion, Grading & Shaders (14)** — Bezier keyframes, audio-reactive expressions, custom GLSL shaders, `.cube` 3D LUTs.
- **2D Paint & Filters (6)** — Procedural canvas, brush presets, vector masks, non-destructive layer styles, 22 filters.
- **3D Modeling, CSG & IK (17)** — 19 primitives, 11 modifiers, BSP-CSG booleans, PBR texture binding, skeletal IK, studio IBL.
- **AI Self-Inspection & Pipelines (25)** — `layout_check`, contact sheets, atomic `batch_execute` rollback, local MP4/WAV/GLB export.

## Downloads & Quickstart

Published on [**GitHub Releases (`v7.0.0`)**](https://github.com/Shoren-Syi/omniforge-studio/releases/latest) with [`SHA256SUMS.txt`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/SHA256SUMS.txt):

| Build | Asset | Size | Usage |
| :--- | :--- | :---: | :--- |
| **Windows Desktop** | [`OmniForge.exe`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge.exe) | 2.19 MB | Desktop UI or `OmniForge.exe --mcp` stdio server |
| **Linux Headless** | [`OmniForge-Headless-7.0.zip`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge-Headless-7.0.zip) | 396 KB | Node 22+ + Playwright Chromium + FFmpeg MCP/REST |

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

## Documentation (`docs/`)

- **[Full Setup, REST API & `batch_execute` Recipe](./docs/GUIDE_EN.md)** · **[完整中文使用与接口指南](./docs/GUIDE_ZH.md)**
- **[80-Tool MCP Reference](./docs/TOOLS.md)** · **[Linux Headless Deployment](./docs/LINUX_HEADLESS.md)**
- **[Changelog](./CHANGELOG.md)** · **[Security Policy](./SECURITY.md)** · **[License](./LICENSE)**
