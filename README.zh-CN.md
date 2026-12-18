<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="OmniForge Studio — AI 驱动的 2D/3D 剪辑、合成与渲染工作室" src="./assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Release](https://img.shields.io/github/v/release/Shoren-Syi/omniforge-studio?style=for-the-badge&color=1A73E8&label=版本)](https://github.com/Shoren-Syi/omniforge-studio/releases/latest)
[![MCP Protocol](https://img.shields.io/badge/MCP-2024--11--05-E04F16?style=for-the-badge)](https://modelcontextprotocol.io/)
[![MCP Tools](https://img.shields.io/badge/工具集-80%20个%20MCP%20工具-15803D?style=for-the-badge)](./docs/TOOLS.md)
[![Platforms](https://img.shields.io/badge/支持平台-Windows%20%7C%20Linux-334155?style=for-the-badge)](#-下载与快速开始)
[![Downloads](https://img.shields.io/github/downloads/Shoren-Syi/omniforge-studio/total?style=for-the-badge&color=7C3AED&label=总下载量)](https://github.com/Shoren-Syi/omniforge-studio/releases)
[![License](https://img.shields.io/badge/许可-闭源二进制分发-64748B?style=for-the-badge)](./LICENSE)

[English](./README.md) · **简体中文**

[实机演示](#-实机渲染演示) · [核心能力](#-核心能力) · [架构概览](#-架构概览) · [下载与校验](#-下载与快速开始) · [80 工具目录](./docs/TOOLS.md) · [完整指南](./docs/GUIDE_ZH.md)

</div>

---

**OmniForge Studio** 是一款原生围绕 **Model Context Protocol (MCP)** 构建的 AI 驱动 2D/3D 编辑、合成与渲染工作室，将多轨视频剪辑、动效合成、程序化 2D 绘图、PBR 3D 建模与本地导出封装为 **80 个确定性工具**与 **2 个实时 MCP 资源**。

> **分发说明：** 本仓库提供闭源预编译发行版，适用 [OmniForge Studio 许可协议](./LICENSE)。运行二进制前请核验 `SHA256SUMS.txt`。

## 🎬 实机渲染演示

以下样片由 OmniForge Studio 纯本地端到端渲染输出（3D PBR 场景、自定义着色器、运镜与音轨混音）：

[![OmniForge Studio 实机渲染多帧接触表](./assets/aurelia_contact_sheet.png)](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/aurelia_showcase.mp4)

👉 [**观看 / 下载完整实机渲染样片（`aurelia_showcase.mp4`，3.81 MB，H.264/AAC）**](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/aurelia_showcase.mp4)

## ✨ 核心能力

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 PR 视频剪辑与音频 DSP（18 个工具）</h3>
      多轨时间线、17 种混合模式、波纹删除、10 种转场、SRT 字幕、3 段 EQ、侧链闪避与节拍/静音检测。
    </td>
    <td width="50%" valign="top">
      <h3>✨ AE 关键帧、调色与着色器（14 个工具）</h3>
      三阶贝塞尔关键帧、音频响应式表达式、WebGL2 自定义 GLSL 着色器、三路调色、Adobe <code>.cube</code> 3D LUT 与示波器。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 PS 绘图、蒙版与像素滤镜（6 个工具）</h3>
      程序化 2D 画板、可复用画笔预设、羽化矢量蒙版与轨道遮罩、非破坏性图层样式与 22 种像素级滤镜。
    </td>
    <td width="50%" valign="top">
      <h3>🧊 Blender 3D 建模、CSG 与骨骼 IK（17 个工具）</h3>
      19 种几何体/SVG 挤出、11 种修改器、BSP-CSG 布尔运算、2D 直连 3D 多通道 PBR 贴图、骨骼 IK 与棚拍 IBL。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 AI 视觉自检与安全回滚（17 个工具）</h3>
      紧凑语义场景摘要、2D/3D 重叠裁边检测（<code>layout_check</code>）、多帧接触表、检查点与原子 <code>batch_execute</code> 回滚。
    </td>
    <td width="50%" valign="top">
      <h3>📦 纯本地流水线与多格式导出（8 个工具）</h3>
      纯本地导出 H.264/AAC MP4、16-bit PCM 立体声 WAV、PNG 与 GLB/OBJ/STL，内置 <code>video_edit_pipeline</code> 与刚体烘焙。
    </td>
  </tr>
</table>

## 🧠 架构概览

```mermaid
flowchart LR
    AI["AI 智能体 / MCP 客户端<br/>(Claude · Cursor · Antigravity)"]
    AI -->|"MCP stdio / HTTP /api/*"| RT

    subgraph RT["OmniForge Studio 7.0 运行时"]
      WIN["Windows: OmniForge.exe (--mcp)"]
      LNX["Linux: Node.js 22+ · Playwright"]
      ENG["统一工作室引擎 (80 工具 · Three.js · WebGL2 · WebAudio)"]
      WIN --> ENG
      LNX --> ENG
    end

    ENG --> MP4["MP4 · WAV · PNG · GLB"]
```

## 📦 下载与快速开始

官方发行包与 [`SHA256SUMS.txt`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/SHA256SUMS.txt) 均发布于 [**GitHub Releases (`v7.0.0`)**](https://github.com/Shoren-Syi/omniforge-studio/releases/latest)：

| 构建版本 | 发行文件 | 体积 | 使用方式 |
| :--- | :--- | :---: | :--- |
| **Windows 桌面版** | [`OmniForge.exe`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge.exe) | 2.19 MB | 双击桌面工作室或 `OmniForge.exe --mcp` 接入 MCP |
| **Linux 无头版** | [`OmniForge-Headless-7.0.zip`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge-Headless-7.0.zip) | 396 KB | 解压后运行 `npm ci` 与 `npx playwright install --with-deps chromium` |

```json
{ "mcpServers": { "omniforge": { "command": "C:\\Path\\To\\OmniForge.exe", "args": ["--mcp"] } } }
```

## 📖 文档导航（`docs/`）

- **[完整安装、HTTP/REST 接口与批处理配方](./docs/GUIDE_ZH.md)** · **[English Setup Guide](./docs/GUIDE_EN.md)**
- **[80 工具完整 MCP 参考手册](./docs/TOOLS.md)** · **[Linux 无头部署指南](./docs/LINUX_HEADLESS.md)**
- **[更新日志](./CHANGELOG.md)** · **[安全策略](./SECURITY.md)** · **[软件许可](./LICENSE)**
