# Features

Product capabilities grouped by operator and user value — not an API dump.

## Fleet management

- Enroll multi-OS **Lampad** agents (Linux, macOS, Windows)
- Machine inventory, status, and **tags** (auto / operator / agent-reported sources)
- Re-enroll with one-shot tokens when credentials must rotate
- Optional **Propylaea** edge proxy for Internet-facing agent traffic

## Async command queue

- Enqueue work (`system.info`, `shell.run`, file helpers, updates, reboot, …)
- Agents **pull** tasks; results and **artifacts** return through the control plane
- Timeouts, cancel, and operator visibility over pending / running / history

## Granular AI authorization

- **Fleet Scope** — which machines (IDs + tag rules)
- **Capability Profile** — which commands and shell/elevation/cwd/env limits
- **Access Grant** — named link of one scope + one profile
- **Grant Assignment** — attach grants to an AI identity, with per-assignment auto-approve flags
- **Permission requests** — identities request additive changes; admins approve
- See [Authorization](Authorization) and [Why safer than SSH](Why-Hecate-is-safer-than-SSH)

## Operator UI

- Password + **WebAuthn** login
- Fleet, proxies, AI identities, API keys
- Queue approvals and permission-request review
- See [Operator UI](Operator-UI)

## MCP bridge

- Streamable HTTP MCP for Cursor, Claude Code, Hermes, and similar clients
- Tools map to the Rust API; **authorization is enforced only on the API**
- Skills/rules resources onboard AI sessions safely
- See [MCP clients](MCP-Clients)

## Desktop and Proxmox helpers

- **Desktop helper** — GUI / computer-use style control of the enrolled host session
- **Proxmox helper** — guest VM console (VNC) for boot, install, or recovery
- Shared helper IPC protocol (`hecate-lampad-helper-base`)

## Signed feature repository

- Official packages at `https://repo.hecate-mcp.com` (Ed25519-signed index and artifacts)
- Agent and helper install/update through verified releases
- CLI: [hecate-repo](https://github.com/codebfu/hecate-repo)

## Backup, audit, and ops

- Encrypted / versioned fleet backup export-import
- Server-side audit of security-relevant actions
- Docker / Compose deployment with optional HTTPS front door
- Details: [backup-migration.md](https://github.com/codebfu/hecate/blob/master/docs/backup-migration.md), [Security & ops](Security-and-ops)
