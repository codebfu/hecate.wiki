# Security and ops

Operational guidance for running Hecate safely. Deep residual-risk notes:

→ **[docs/SECURITY_NOTES.md](https://github.com/codebfu/hecate/blob/master/docs/SECURITY_NOTES.md)**

## Network posture

- Publish API/MCP on **loopback** or private networks by default; terminate TLS at the edge.
- Prefer exposing **Propylaea** (agent API only) to the Internet rather than the full Hecate stack.
- Keep **MCP** private or behind mTLS / IP allowlists. Do not rely only on Host-header checks behind reverse proxies.

## Identity and secrets

- Use strong, unique secrets; production refuses placeholders and weak values.
- Protect `API_KEY_PEPPER`, session secrets, task-signing material, and backup passwords.
- Store AI API keys (`hecate_…`) like passwords — env vars or a secret store, never in git.

## Authorization hygiene

- Start with **narrow** Fleet Scopes and Capability Profiles; expand via permission requests.
- Keep shell and elevation **approval-required** for production AI identities.
- Limit how many identities can approve queue / permission changes (cross-approval risk).
- Prefer human approval in the Operator UI for sensitive fleets.
- Be deliberate about which **tag sources** count for AI authz.

## Agents and helpers

- Treat Lampad hosts as high-trust endpoints.
- Desktop / Proxmox helpers use IPC tokens and local policy re-validation — keep runtime directories and ACLs intact after OS hardening.
- Verify feature-repo signatures; pin `RELEASE_SIGNING_PUBLIC_KEY_B64` explicitly in production.

## Audit and response

- Monitor audit events for permission approvals, especially when the actor is an AI identity.
- Revoke API keys and strip grant assignments when an identity is compromised — faster than rotating OS SSH keys fleet-wide.
- Test backup restore on staging before production imports ([backup-migration.md](https://github.com/codebfu/hecate/blob/master/docs/backup-migration.md)).

## Related reading

- [Why safer than SSH](Why-Hecate-is-safer-than-SSH)
- [Authorization](Authorization)
- [SECURITY.md](https://github.com/codebfu/hecate/blob/master/SECURITY.md)
