# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :---: |
| `7.0.x` | :white_check_mark: |

## Verifying Release Integrity

Always verify downloaded release binaries against the official `SHA256SUMS.txt` published alongside each [GitHub Release](https://github.com/Shoren-Syi/omniforge-studio/releases) before executing them:

```sh
sha256sum -c SHA256SUMS.txt
```

```powershell
Get-FileHash .\OmniForge.exe -Algorithm SHA256
```

## Safe Deployment of HTTP Mode

When running the Linux headless runtime in HTTP/REST mode (`npm start` / `node omniforge.mjs --http`):

- The server binds to `127.0.0.1:47890` by default and is intended strictly for **local inter-process communication**.
- Do **not** expose this port directly to untrusted networks. If remote clients must connect, place it behind an authenticated TLS reverse proxy or SSH tunnel.
- Isolate concurrent jobs by assigning each process its own dedicated `OMNIFORGE_WORKSPACE` directory.

## Reporting a Vulnerability

If you discover a security issue in OmniForge Studio or its release packaging:

1. **Do not** open a public issue with exploit details.
2. Report it privately using GitHub Security Advisories (if enabled on the repository) or contact the maintainer directly via GitHub (`@Shoren-Syi`).
3. Include the build (`OmniForge.exe` or `OmniForge-Headless-7.0.zip`), OS/Node version, reproduction steps, and potential impact.
