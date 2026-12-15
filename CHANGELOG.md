# Changelog

All notable releases of **OmniForge Studio** are documented in this file.

## [7.0.0] - 2026-12-14

### Highlights

- **Windows Desktop Build (`OmniForge.exe`)**: Full interactive 2D/3D studio desktop application with built-in `--mcp` stdio server entry point.
- **Linux Headless Runtime (`OmniForge-Headless-7.0.zip`)**: Standalone Node.js 22+ & Playwright Chromium runtime with FFmpeg H.264/AAC MP4 export, HTTP `/mcp`, and REST `/api/*` endpoints.
- **Unified MCP Surface (`2024-11-05`)**: Full parity across Windows and Linux with **80 deterministic MCP tools** and **2 live MCP resources** (`omniforge://guide` and `omniforge://state/summary`).
- **End-to-End Verification**: Smoke-tested on Ubuntu x86-64 (WSL 2) across MCP stdio, HTTP MCP, REST API, project save/load, atomic `batch_execute` rollback, and **PNG**, **GLB**, **WAV**, and **H.264/AAC MP4** exports.

### Release Assets

- `OmniForge.exe` (2.19 MB)
- `OmniForge-Headless-7.0.zip` (396 KB)
- `SHA256SUMS.txt` (SHA-256 verification checksums)

[7.0.0]: https://github.com/Shoren-Syi/omniforge-studio/releases/tag/v7.0.0
