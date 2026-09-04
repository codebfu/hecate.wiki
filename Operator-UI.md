# Operator UI

The operator UI ships with the API image and is the primary human control surface for the fleet.

## Access

- Local compose: `http://127.0.0.1:8080` (or `API_PORT`)
- Production: `https://<fqdn>:<https-port>/` behind TLS

Authentication: password plus **WebAuthn**. Prefer `https://` WebAuthn origins in production so session cookies remain `Secure`.

## What operators do here

| Area | Typical tasks |
|---|---|
| **Machines** | Inventory, detail, enrollment / re-enrollment tokens, tags |
| **Proxies** | Propylaea enroll, revoke, re-enroll tokens |
| **AI identities** | Create identities, API keys, grant assignments |
| **Authz admin** | Fleet Scopes, Capability Profiles, Access Grants |
| **Queue** | Watch commands, approve `pending_approval`, cancel when needed |
| **Permission requests** | Review additive AI permission asks |
| **Backup** | Export / import fleet backup sections (high privilege) |

## Approvals

When AI clients enqueue shell, elevated, or other high-risk commands under a grant that requires approval:

1. The command stays `pending_approval`
2. An operator with write access approves or rejects in the UI
3. The AI polls `get_command` — it should not re-enqueue duplicates

Self-approval is blocked for AI identities. Keeping approval in the UI is the recommended pattern for sensitive environments ([Security & ops](Security-and-ops)).

## Day-2 habits

- Create narrow grants before issuing MCP keys
- Rotate or revoke API keys when people or automations leave
- Use re-enroll tokens instead of copying private keys between hosts
- Review audit events after unusual approval or authz changes

## Related

- [Getting started](Getting-Started)
- [Authorization](Authorization)
- [MCP clients](MCP-Clients)
- [Features](Features)
