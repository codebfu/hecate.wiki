# Ecosystem

Public GitHub repositories under [`codebfu`](https://github.com/codebfu):

| Repository | Role |
|---|---|
| [hecate](https://github.com/codebfu/hecate) | Server API, UI, MCP, protocol crate |
| [hecate-propylaea](https://github.com/codebfu/hecate-propylaea) | Internet-facing agent proxy |
| [hecate-lampad-helper-base](https://github.com/codebfu/hecate-lampad-helper-base) | Shared helper IPC wire protocol |
| [hecate-lampad-core](https://github.com/codebfu/hecate-lampad-core) | Agent-side shared logic |
| [hecate-lampad](https://github.com/codebfu/hecate-lampad) | Multi-OS Lampad agent |
| [hecate-lampad-desktop](https://github.com/codebfu/hecate-lampad-desktop) | Desktop GUI helper |
| [hecate-lampad-proxmox](https://github.com/codebfu/hecate-lampad-proxmox) | Proxmox VM console helper |
| [hecate-repo](https://github.com/codebfu/hecate-repo) | Signed feature repository CLI |

## Official feature repository

| Setting | Value |
|---|---|
| URL | `https://repo.hecate-mcp.com` |
| Ed25519 public key (base64) | `kHWEtm3yvH9wV2PPb2FMB9XJ0oM68CvUXTUxzAWeGTo=` |

## Product documentation

This wiki is the ops/user product hub: [Home](Home).

Versioned technical docs ship in the [hecate `docs/`](https://github.com/codebfu/hecate/tree/master/docs) tree (and Propylaea’s `docs/`).

## Private deploy mapping

The public split is exported from a private umbrella layout. Ansible roles, private GitLab CI, and operator runbooks are **intentionally excluded** from GitHub.
