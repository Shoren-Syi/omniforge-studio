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
[![License](https://img.shields.io/badge/许可-闭源二进制分发-64748B?style=for-the-badge)](./LICENSE)

[English](./README.md) · **简体中文** · [完整接口指南](./docs/GUIDE_ZH.md) · [80 工具目录](./docs/TOOLS.md) · [Linux 无头指南](./docs/LINUX_HEADLESS.md)

</div>

---

**OmniForge Studio** 是一款原生围绕 **Model Context Protocol (MCP)** 构建的 AI 驱动 2D/3D 剪辑、合成与渲染工作室。它将多轨视频剪辑、动效合成、程序化 2D 绘图、PBR 3D 建模与本地导出统一封装为 **80 个确定性工具**与 **2 个实时 MCP 资源**。

> **分发说明：** 本仓库提供闭源预编译发行版，适用 [OmniForge Studio 许可协议](./LICENSE)。运行二进制前请先核验 `SHA256SUMS.txt`。

## 实机渲染演示

以下样片由 OmniForge Studio 纯本地端到端渲染输出（3D PBR 场景、自定义着色器、运镜与音轨混音）：

[![OmniForge Studio 实机渲染多帧接触表](./assets/aurelia_contact_sheet.png)](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/aurelia_showcase.mp4)

👉 [**观看 / 下载完整实机渲染样片（`aurelia_showcase.mp4`，3.81 MB，H.264/AAC）**](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/aurelia_showcase.mp4)

## 核心模块（80 个 MCP 工具）

- **PR 视频与音频 DSP（18）**：多轨时间线、17 种混合模式、转场、SRT 字幕、3 段 EQ 与侧链闪避。
- **AE 动效、调色与着色器（14）**：贝塞尔关键帧、音频响应表达式、WebGL2 GLSL 着色器与 `.cube` 3D LUT。
- **PS 绘图与滤镜（6）**：程序化画板、画笔预设、矢量蒙版、非破坏性图层样式与 22 种像素滤镜。
- **Blender 3D、CSG 与 IK（17）**：19 种基础几何体、11 种修改器、BSP-CSG 布尔运算、PBR 贴图与骨骼 IK。
- **AI 自检与一键流水线（25）**：`layout_check` 防穿帮检测、多帧检查表、原子 `batch_execute` 回滚与本地导出。

## 下载与快速接入

官方二进制包与 [`SHA256SUMS.txt`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/SHA256SUMS.txt) 均发布于 [**GitHub Releases (`v7.0.0`)**](https://github.com/Shoren-Syi/omniforge-studio/releases/latest)：

| 构建版本 | 发行文件 | 体积 | 说明 |
| :--- | :--- | :---: | :--- |
| **Windows 桌面版** | [`OmniForge.exe`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge.exe) | 2.19 MB | 桌面界面或 `OmniForge.exe --mcp` stdio 服务 |
| **Linux 无头版** | [`OmniForge-Headless-7.0.zip`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge-Headless-7.0.zip) | 396 KB | Node 22+ + Playwright Chromium + FFmpeg |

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

## 文档导航（`docs/`）

- **[完整安装、HTTP/REST 接口与批处理配方](./docs/GUIDE_ZH.md)** · **[English Setup Guide](./docs/GUIDE_EN.md)**
- **[80 工具完整 MCP 参考手册](./docs/TOOLS.md)** · **[Linux 无头部署指南](./docs/LINUX_HEADLESS.md)**
- **[更新日志](./CHANGELOG.md)** · **[安全策略](./SECURITY.md)** · **[软件许可](./LICENSE)**
