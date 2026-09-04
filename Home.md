# Hecate

**Hecate** is a fleet management platform where agents (**Lampads**) **pull** work from the server — they never accept inbound connections. Operators run the control plane (API + UI); AI clients connect through an **MCP** bridge with granular authorization instead of broad machine access.

In Greek mythology, Hecate is attended by the Lampads who carry her light outward. **Propylaea** is the hardened gateway in front of the sanctuary: the Internet-facing proxy that validates agent traffic before it reaches Hecate.

## Start here

| Audience | Go to |
|---|---|
| **Why not just give the AI SSH?** | [Why Hecate is safer than SSH](Why-Hecate-is-safer-than-SSH) |
| **What can the product do?** | [Features](Features) |
| **First working setup** | [Getting started](Getting-Started) |
| **MCP / AI clients** | [MCP clients](MCP-Clients) |
| **Operators (UI)** | [Operator UI](Operator-UI) |

## Core ideas

- **Pull-only agents** — no open SSH (or any listen port) for AI control
- **Scoped capabilities** — Fleet Scope + Capability Profile + Access Grant
- **Human approval** — shell, elevation, and sensitive actions can require operator approval
- **Audit** — commands, permission changes, and approvals are logged server-side
- **Signed updates** — agent/helper packages from a verified feature repository

## Deep technical docs (in the repo)

Long install runbooks and release-tied notes stay versioned with the code:

- [Install](https://github.com/codebfu/hecate/blob/master/docs/install.md)
- [Architecture](https://github.com/codebfu/hecate/blob/master/docs/architecture.md)
- [MCP client setup](https://github.com/codebfu/hecate/blob/master/docs/mcp-clients.md)
- [Backup & migration](https://github.com/codebfu/hecate/blob/master/docs/backup-migration.md)
- [Security notes](https://github.com/codebfu/hecate/blob/master/docs/SECURITY_NOTES.md)

## License

GPL-3.0-or-later — Copyright (C) 2026 Gaultier HUBERT.
