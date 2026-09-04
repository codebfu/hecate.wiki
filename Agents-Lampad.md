# Agents (Lampad)

**Lampad** is the multi-OS agent (`hecate-lampad`) that runs on each managed host. It **pulls** work from Hecate — it does not expose an AI-facing listen port.

Source: [hecate-lampad](https://github.com/codebfu/hecate-lampad) · shared logic: [hecate-lampad-core](https://github.com/codebfu/hecate-lampad-core)

## Enroll

1. In the Operator UI, create an enrollment token for a new machine (`enr_…`).
2. Install the agent package for the OS (prefer the signed [feature repository](Ecosystem)).
3. Configure `server_url` to Hecate or [Propylaea](Propylaea).
4. Run enroll; confirm the machine shows as online with expected tags.

### Re-enroll

If keys are lost or must rotate:

1. Open **Machines → agent detail → Create re-enrollment token** (bound one-shot `enr_…`).
2. Run enroll again on the host; restart the agent service so in-memory keys refresh.

## Updates and helpers

- **Agent update** and **helper install** are commanded through Hecate (often approval-gated).
- Packages are verified against the configured Ed25519 release public key.
- Helpers:
  - [Desktop](https://github.com/codebfu/hecate-lampad-desktop) — GUI / computer-use on the host session  
  - [Proxmox](https://github.com/codebfu/hecate-lampad-proxmox) — VM console via VNC  
  - IPC protocol: [helper-base](https://github.com/codebfu/hecate-lampad-helper-base)

## Feature repository

| Setting | Value |
|---|---|
| URL | `https://repo.hecate-mcp.com` |
| Ed25519 public key (base64) | `kHWEtm3yvH9wV2PPb2FMB9XJ0oM68CvUXTUxzAWeGTo=` |

Set the same value as `RELEASE_SIGNING_PUBLIC_KEY_B64` on the server.

## Ops notes

- Treat agent hosts as **high trust**: authorization for AI is enforced by Hecate, but a rooted host can still abuse local elevation design.
- Prefer tag sources you trust for authz (`auto` / `operator`; be careful with `agent_custom`).
- When moving agents behind Propylaea, only `server_url` changes for already enrolled agents.

See also: [Why safer than SSH](Why-Hecate-is-safer-than-SSH) · [Security & ops](Security-and-ops)
