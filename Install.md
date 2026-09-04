# Install

This page is a **summary**. The authoritative production runbook lives with the code:

→ **[docs/install.md](https://github.com/codebfu/hecate/blob/master/docs/install.md)**

## What you deploy

| Component | Role |
|---|---|
| PostgreSQL | State (operators, agents, commands, audit, authz) |
| API (+ embedded UI) | Control plane |
| MCP | Streamable HTTP bridge for AI clients |
| Caddy (typical prod) | TLS reverse proxy (often high port, e.g. `18443`) |

Public URLs (example):

- UI / API: `https://<fqdn>:18443/`
- MCP: `https://<fqdn>:18443/mcp`
- Agents: `server_url = "https://<fqdn>:18443"` (or Propylaea)

## Quick path with published images

From the hecate repository:

```bash
cp docker/.env.example docker/.env
# Set strong secrets, public host, WebAuthn values, signing public key
docker compose -f docker/docker-compose.prod.yml --env-file docker/.env pull
docker compose -f docker/docker-compose.prod.yml --env-file docker/.env up -d
```

Default images (override via env):

| Service | Image |
|---|---|
| API + UI | `ghcr.io/codebfu/hecate:1.0.0` |
| MCP | `ghcr.io/codebfu/hecate-mcp:1.0.0` |

## Production checklist (high level)

1. DNS for your FQDN; firewall only the HTTPS port  
2. Strong secrets — refuse placeholder / `change-me` values  
3. WebAuthn origin uses `https://` so cookies stay `Secure`  
4. Set `RELEASE_SIGNING_PUBLIC_KEY_B64` to the official feature-repo public key  
5. Keep MCP off the public Internet or behind edge auth  
6. Optional: Propylaea for agent edge; Ansible roles remain in the private deploy path  

## Feature repository key

Official repo: `https://repo.hecate-mcp.com`

```text
kHWEtm3yvH9wV2PPb2FMB9XJ0oM68CvUXTUxzAWeGTo=
```

## Related

- [Getting started](Getting-Started)
- [Backup & migration](https://github.com/codebfu/hecate/blob/master/docs/backup-migration.md)
- [Architecture](https://github.com/codebfu/hecate/blob/master/docs/architecture.md)
- [Propylaea install (repo)](https://github.com/codebfu/hecate-propylaea/blob/master/docs/install.md)
