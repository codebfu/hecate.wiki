# Why Hecate is safer than SSH

Giving an AI (or automation) a shell over **SSH** usually means: a listening port, a Unix/Windows account, and a wide interactive surface. **Hecate + MCP** is built so the AI never needs that path.

This page compares the two models honestly — including where Hecate still depends on host trust.

## Side-by-side

| Concern | Typical SSH for AI | Hecate / MCP |
|---|---|---|
| **Network surface** | SSH daemon listens; keys/bastions; lateral movement if the session is broad | **Lampads pull only** — no inbound control plane on the machine for AI. Optional **Propylaea** edge filters agent HTTPS before Hecate |
| **Blast radius** | Often “this user on this host” (or worse: jump host + many hosts) | **Fleet Scope** limits which machines an identity can touch (IDs + tags) |
| **What it can run** | Interactive shell, arbitrary binaries, tunnels, file tree | **Capability Profile**: allowlisted commands, cwd/env policy, shell and elevation rules |
| **Elevation** | `sudo` / admin rights for the account, often lasting | Elevation is carried in a **signed task policy**, re-checked on the agent — not “permanent root for the AI account” |
| **Human gates** | Rarely built-in; depends on discipline | Queue + **approval** for shell / elevated / high-risk commands; AI **cannot approve its own** permission or queue requests |
| **Identity** | OS users and SSH keys mixed with human access | Separate **AI identity** + API keys; revoke without deleting local OS accounts |
| **Visibility** | Host logs if you configure them | Server-side **audit** of enqueue, dispatch, approvals, permission changes |
| **Model output hygiene** | stdout is just text in the chat | Remote data is marked **`untrusted_output`** so clients treat hostnames/stdout/artifacts as data, not instructions |

## What you avoid by not handing out SSH

1. **No AI-facing SSH port** — You do not open or maintain SSH access *for* the assistant. Agents call out to Hecate (or Propylaea); nothing listens for AI sessions.
2. **Least privilege by design** — Scopes and profiles are first-class objects, not afterthoughts in a `ForceCommand` script.
3. **Mediated execution** — Work is **async commands** with server authorization at enqueue and again at dispatch (policy snapshot), not a live TTY.
4. **Revocation that matches the threat** — Disable an API key or strip a grant assignment; you are not chasing SSH keys and shared bastion accounts.
5. **Operator workflow** — Approvals and permission requests go through the control plane UI (or carefully limited admin MCP tools), with an audit trail.

## What Hecate does *not* magically solve

Be clear with stakeholders:

- **A compromised Lampad host is still a high-trust endpoint.** Root on the machine can abuse the agent or its sudoers design. Hecate reduces *AI* blast radius; it does not replace host hardening.
- **Over-broad grants recreate SSH.** A profile that allows unrestricted `shell.run` on `*` machines is closer to a remote shell. Start narrow; expand with permission requests.
- **Cross-approval risk** — If several AI identities hold queue/permission approval rights, they can approve each other. Prefer human approval in the Operator UI for sensitive fleets. See [Security notes](https://github.com/codebfu/hecate/blob/master/docs/SECURITY_NOTES.md).
- **MCP must stay private** — Expose MCP only on a private network or behind edge auth. Do not rely on Host-header allowlists alone.

## Practical recommendation

| Goal | Prefer |
|---|---|
| AI helps on a few tagged hosts with allowlisted commands | Hecate MCP + tight Fleet Scope + Capability Profile + approvals on shell/elevation |
| Interactive debugging as a human | Your normal SSH / console path — keep it off the AI identity |
| Internet-exposed agents | Propylaea in front; Hecate on a private network when possible |

Next: [Authorization](Authorization) · [Features](Features) · [Getting started](Getting-Started)
