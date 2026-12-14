# Security Policy

## Supported Versions

Only the latest release / `HEAD` of the default branch is supported with security updates. Older snapshots may not receive fixes — please upgrade before reporting.

## Reporting a Vulnerability

Please **do not** open a public issue for security vulnerabilities.

Report privately via GitHub: **Security → Report a vulnerability** (Private Vulnerability Reporting) on this repository. Include:

- Affected version / commit
- Steps to reproduce or proof-of-concept
- Impact assessment (confidentiality / integrity / availability)

You can expect an initial acknowledgement within 7 days. Confirmed issues will be patched on a priority basis and credited in the release notes (unless you prefer anonymity).

## Scope Notes

- Never commit secrets (`.env`, API keys, certificates, or production encryption keys). If a secret was committed, rotate it immediately — removing it from history alone is not sufficient.
- **LWNS Wireless Encryption**: `software/eCard/Drivers/BLE/lwns_config.h` ships with `LWNS_ENCRYPT_ENABLE` set to `0`, and `software/eCard/Drivers/BLE/lwns_sec.c` contains a sample 16-byte default key (`lwns_sec_key`). Before deploying in an untrusted environment, enable `LWNS_ENCRYPT_ENABLE` (`1`) and provision a unique secret key per deployment.
- **External Flash Update Tool**: `tools/flash板载串口更新工具/W25Qxx串口下载助手.exe` is a prebuilt Windows utility bundled from upstream WCH. Only run it in a trusted environment or use an open-source serial flasher if required by your security policy.
- Dependencies and GitHub Actions workflows are monitored via Dependabot; see [`.github/dependabot.yml`](.github/dependabot.yml).
