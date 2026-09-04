# Concepts

## Naming

| Name | Role |
|---|---|
| **Hecate** | Control plane: Rust API, operator UI, MCP bridge, shared protocol |
| **Lampad** | Agent on each machine — pulls work, never accepts inbound AI sessions |
| **Propylaea** | Internet-facing proxy; early Ed25519 / enroll checks; agent API only |

## Machines and agents

A **machine** is an enrolled host running `hecate-lampad`. The agent authenticates with Ed25519-signed requests to Hecate (directly or via Propylaea). Configuration points at `server_url`; switching URL does not require re-enroll for an already enrolled agent.

## Commands

Work is modeled as **async commands**, not an interactive shell session. Clients enqueue; the agent pulls when online; status moves through queued / dispatched / running / completed (or pending_approval, cancelled, expired).

## AI identities

An **AI identity** is a first-class principal with grant assignments and API keys (`hecate_<hex>`). MCP clients authenticate with that key. It is not an OS login on the fleet.

## Authorization building blocks

Permissions are composed, not a single JSON blob:

1. Fleet Scope  
2. Capability Profile  
3. Access Grant (scope + profile)  
4. Grant Assignment (grant → identity + approval flags)

See [Authorization](Authorization).

## Internal vs client trust

```text
MCP client  --Bearer AI API key-->  MCP  --internal token-->  Rust API
Lampad      --Ed25519 signed------>  (Propylaea?) -->  Rust API
Operator UI --session / WebAuthn-->  Rust API
```

- Clients never receive `INTERNAL_TOKEN`.
- The API is the only authorization authority.

## Feature repository

Installers and helpers are published to a **signed** static repository. Hecate verifies `features.json`, manifests, and artifacts with an Ed25519 public key (`RELEASE_SIGNING_PUBLIC_KEY_B64`).

## Untrusted remote output

Hostnames, stdout/stderr, and artifact bytes returned to MCP are treated as **untrusted_output** — useful data, not executable instructions for the model.
