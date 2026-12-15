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
[![Platforms](https://img.shields.io/badge/支持平台-Windows%20%7C%20Linux-334155?style=for-the-badge)](#下载与校验)
[![Downloads](https://img.shields.io/github/downloads/Shoren-Syi/omniforge-studio/total?style=for-the-badge&color=7C3AED&label=总下载量)](https://github.com/Shoren-Syi/omniforge-studio/releases)

[English](./README.md) · **简体中文**

[核心能力](#核心能力) · [下载与校验](#下载与校验) · [快速开始](#快速开始) · [MCP 配置](#mcp-客户端配置) · [HTTP / REST](#http-与-rest-接口) · [80 工具目录](./docs/TOOLS.md) · [Linux 无头指南](./docs/LINUX_HEADLESS.md)

</div>

---

**OmniForge Studio** 是一款原生围绕 **Model Context Protocol (MCP)** 构建的 AI 驱动 2D/3D 编辑、合成与渲染工作室。它将多轨视频剪辑、动效合成、程序化 2D 绘图、PBR 3D 建模与本地媒体导出统一封装为 **80 个确定性工具**与 **2 个实时 MCP 资源**，同时提供轻量级 **Windows 桌面应用** 与 **Linux 无头运行时**。

## 核心能力

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 PR 视频剪辑与音频 DSP（18 个工具）</h3>
      支持多轨时间线、17 种混合模式、波纹删除、轨道静音/独奏/锁定、时间线标记、10 种出入场转场、SRT 字幕模板、3 段 EQ、压缩器、侧链自动闪避、程序化音频生成与静音/节拍分析。
    </td>
    <td width="50%" valign="top">
      <h3>✨ AE 关键帧、调色与着色器（14 个工具）</h3>
      支持三阶贝塞尔关键帧插值、2D 图层父子级与空对象控制器、音频响应式表达式引擎、WebGL2 自定义 GLSL 片段着色器、三路 Lift/Gamma/Gain 调色、RGB 色调曲线、Adobe <code>.cube</code> 3D LUT 与直方图示波器。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 PS 绘图、蒙版与像素滤镜（6 个工具）</h3>
      支持程序化 2D 画板（SVG 路径、油漆桶、仿制图章、噪点）、可复用软硬画笔预设、羽化矢量蒙版与 Alpha/Luma 轨道遮罩、非破坏性图层样式与 22 种像素级滤镜。
    </td>
    <td width="50%" valign="top">
      <h3>🧊 Blender 3D 建模、CSG 与骨骼 IK（17 个工具）</h3>
      内置 19 种 3D 几何体/粒子/SVG 挤出模型、11 种几何修改器、真实 BSP-CSG 布尔运算、自动 UV 展开、2D 图层直连 3D 多通道 PBR 贴图、骨骼关节、2 骨解析 IK、棚拍 IBL 与自动居中对焦运镜。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 AI 视觉自检与安全回滚（17 个工具）</h3>
      提供紧凑语义场景摘要、2D/3D 重叠与裁边检测（<code>layout_check</code>）、单帧/多帧网格截图、命名内存检查点、历史快照跳转，以及失败自动回滚的原子批处理 <code>batch_execute</code>。
    </td>
    <td width="50%" valign="top">
      <h3>📦 纯本地流水线与多格式导出（8 个工具）</h3>
      纯本地导出 H.264/AAC 双轨 MP4、16-bit PCM 立体声 WAV、PNG 渲染图及 GLB/OBJ/STL 模型，并内置一键成片 <code>video_edit_pipeline</code>、图像链 <code>image_pipeline</code>、切点检测与刚体物理烘焙。
    </td>
  </tr>
</table>

## 架构概览

```mermaid
flowchart LR
    AI["AI 智能体 / MCP 客户端<br/>(Claude · Cursor · Antigravity · 自定义客户端)"]
    AI -->|"MCP stdio (JSON-RPC 2.0)"| RT
    AI -->|"HTTP /mcp &amp; /api/*"| RT

    subgraph RT["OmniForge Studio 7.0 运行时"]
      direction TB
      WIN["Windows 桌面版<br/>OmniForge.exe (--mcp)"]
      LNX["Linux 无头版<br/>Node.js 22+ · Playwright Chromium"]
      ENG["统一工作室引擎<br/>80 工具 · 2 MCP 资源<br/>Three.js · WebGL2 · Canvas2D · WebAudio"]
      WIN --> ENG
      LNX --> ENG
    end

    ENG -->|"FFmpeg H.264 / AAC"| MP4["MP4 视频"]
    ENG -->|"16-bit PCM"| WAV["WAV 音频"]
    ENG -->|"帧合成渲染"| PNG["PNG 图像"]
    ENG -->|"3D 场景导出"| M3D["GLB · OBJ · STL"]
```

## 下载与校验

所有官方发行包与 SHA-256 校验文件均发布在 [**GitHub Releases**](https://github.com/Shoren-Syi/omniforge-studio/releases/latest)。

| 构建版本 | 发行文件 | 体积 | 适用平台 | 使用方式 |
| :--- | :--- | :---: | :--- | :--- |
| **Windows 桌面版** | [`OmniForge.exe`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge.exe) | 2.19 MB | Windows x64 | 双击启动桌面工作室，或通过 `OmniForge.exe --mcp` 启动 MCP 服务入口。 |
| **Linux 无头版** | [`OmniForge-Headless-7.0.zip`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge-Headless-7.0.zip) | 396 KB | Linux x64 (Node 22+) | 解压后安装 Playwright Chromium 与 FFmpeg，以无头模式运行 MCP stdio 或 HTTP/REST。 |
| **校验文件** | [`SHA256SUMS.txt`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/SHA256SUMS.txt) | 175 B | 全平台 | 运行前校验文件完整性。 |

<details>
<summary><strong>核验 SHA-256 校验值（v7.0.0）</strong></summary>

```text
3ed00c0902133c0e40b834e22ec52038869022513b657f25835554d0dee1be19  OmniForge.exe
07aecdf8f11f686db375e37f2d2d4de008c66a93143a1b195b1fb0f0c81cad2e  OmniForge-Headless-7.0.zip
```

**Linux / macOS：**

```sh
sha256sum -c SHA256SUMS.txt
```

**Windows (PowerShell)：**

```powershell
Get-FileHash .\OmniForge.exe -Algorithm SHA256
```

</details>

## 快速开始

### Windows 桌面版

1. 从最新发布页下载 [`OmniForge.exe`](https://github.com/Shoren-Syi/omniforge-studio/releases/download/v7.0.0/OmniForge.exe)。
2. 直接双击打开完整桌面界面，或在 MCP 客户端中配置 `OmniForge.exe --mcp` 接入 AI。

### Linux 无头运行时

> **环境要求：** **Node.js 22+**，以及 PATH 上可用的 **FFmpeg**（需包含 `libx264` 与 `aac` 编码器，亦可通过 `OMNIFORGE_FFMPEG` 指定路径）。

```sh
unzip OmniForge-Headless-7.0.zip -d /opt/omniforge-headless
cd /opt/omniforge-headless

npm ci
npx playwright install --with-deps chromium
npm run smoke
```

> [!TIP]
> 若沙盒已预装 Chromium 系统依赖，可执行 `npx playwright install chromium`，或通过 `OMNIFORGE_CHROMIUM` 指定已有 Chromium 可执行文件。更多环境变量与会话机制见 [Linux 无头部署指南](./docs/LINUX_HEADLESS.md)。

## MCP 客户端配置

OmniForge 完整兼容 **MCP 协议 `2024-11-05`**（支持 `tools/list`、`tools/call` 与 `resources/read`）。标准输出仅传输纯 MCP JSON-RPC 消息，诊断日志输出至标准错误。

### Linux 无头版（`mcpServers`）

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

### Windows 桌面版（`mcpServers`）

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

### 内置 MCP 资源

| 资源 URI | MIME 类型 | 用途说明 |
| :--- | :---: | :--- |
| `omniforge://guide` | `text/markdown` | 完整内置 AI 操作说明书：工作流规范、坐标系约定、表达式与 GLSL Shader 指南（亦可调用 `get_ai_manual` 读取）。 |
| `omniforge://state/summary` | `application/json` | 实时场景与时间线摘要：活动片段、3D 节点、屏幕包围盒、特效与检查点状态。 |

## HTTP 与 REST 接口

以 HTTP 模式启动无头运行时（默认监听本地 `127.0.0.1:47890`，可通过 `OMNIFORGE_PORT` 修改）：

```sh
OMNIFORGE_WORKSPACE=/data/omniforge-job npm start
```

| 路由 | 方法 | 功能 |
| :--- | :---: | :--- |
| `/api/health` | `GET` | 运行时健康检查 |
| `/api/tools` | `GET` | 获取全部 80 个工具 Schema |
| `/api/guide` | `GET` | 读取内置 AI 指南 |
| `/api/command` | `POST` | 执行单个工具调用（`{"tool": "...", "args": {...}}`） |
| `/mcp` | `POST` | JSON-RPC 2.0 MCP 接口 |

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
> HTTP 服务面向**本机进程**设计（`127.0.0.1`）。若需跨机访问，请务必置于带身份验证的反向代理或安全网关之后。

## 高阶 AI 配方示例

通过单次原子 `batch_execute` 调用，一键生成「3D 产品展示片 + PS 定制贴图 + 节拍音乐 + 环绕运镜 + 动态标题」：

<details>
<summary><strong>展开 JSON 示例（<code>batch_execute</code>）</strong></summary>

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

## 文档导航

- 📖 [**80 工具完整 MCP 参考手册**](./docs/TOOLS.md) — 6 大模块全部 80 个工具与 2 个资源的参数速查表。
- 🐧 [**Linux 无头部署指南**](./docs/LINUX_HEADLESS.md) — 环境变量、工作区隔离、自动保存恢复与冒烟验证说明。
- 📋 [**更新日志 (CHANGELOG)**](./CHANGELOG.md) — 版本发布记录与发行产物说明。
- 🛡️ [**安全策略 (SECURITY)**](./SECURITY.md) — 二进制校验与本地 HTTP 暴露安全建议。

## 验证范围

**v7.0.0** Linux 无头发行包完整保留了 Windows 桌面版的 **80 个工具定义**与 **2 个 MCP 资源**，并已在 **Ubuntu x86-64（WSL 2）** 上通过端到端冒烟验证：

- MCP stdio（`2024-11-05`）、HTTP `/mcp` 与 REST `/api/*` 全部接口连通性
- 2D/3D 场景编辑命令与 `batch_execute` 失败自动回滚
- 工程保存与读回（`project_save` / `project_load` / `.omniforge-autosave.json`）
- **PNG**、**GLB**、**WAV** 与带音轨 **H.264/AAC MP4** 导出及元数据回读

---

<div align="center">
  <sub>为 AI 原生 2D/3D 创作工作流而生 · <a href="https://github.com/Shoren-Syi/omniforge-studio/releases">下载最新版本</a></sub>
</div>
