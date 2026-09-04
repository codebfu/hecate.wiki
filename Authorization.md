# Authorization

Hecate authorization is **granular and reusable**. Build permissions from four entity types, then assign them to AI identities.

## Entity types

| Entity | Role |
|---|---|
| **Fleet Scope** | Which machines a grant covers: explicit machine IDs + tag rules (`any` or `all` match mode) |
| **Capability Profile** | Which commands are allowed, plus shell / elevation / cwd / env limits |
| **Access Grant** | A named pair: one Fleet Scope + one Capability Profile |
| **Grant Assignment** | Attaches an Access Grant to an AI identity, with per-assignment auto-approve flags |

## How evaluation works

- Multiple assignments on one identity combine by **union** for “may I enqueue this?” — if any assignment allows the machine + command, enqueue can proceed.
- **Auto-approval** for `shell.run` and elevated execution is controlled **per assignment** (`requires_approval_for_shell`, `requires_approval_for_elevated`), not globally on the identity.
- At dispatch, the server signs the **Capability Profile of the matched grant** (most restrictive among matching grants), not the union of all profiles.
- A frozen **execution policy snapshot** is taken at enqueue and re-authorized at dispatch (TOCTOU-resistant design).

## Approvals

When a command lands in `pending_approval`:

1. An operator approves (or rejects) in the [Operator UI](Operator-UI), or a carefully limited admin identity approves **another** identity’s request.
2. An identity **cannot** approve its own permission or queue requests (`block_self_for_ai`).
3. After approval, the command proceeds through the normal queue.

Prefer human approval for production fleets. See [Why safer than SSH](Why-Hecate-is-safer-than-SSH).

## Permission requests

Standard identities request **additive** changes via permission requests (`reason` + requested changes). Admins review in the UI. This is how least privilege expands without handing out SSH.

## Operator tips

- Combine `machine_ids` with tags for sensitive identities; keep `agent_custom` tags out of authz unless you intentionally trust them.
- Grant approval-capable admin rights to at most one AI identity, or accept cross-approval risk and monitor audit events.
- Treat `approve_command` as an operator duty: any operator with write access can approve queued commands.

## MCP discovery resources

AI clients should read (via MCP resources):

- `hecate://context/permissions` — current assignments and limits  
- `hecate://context/effective-rights` — effective rights for **self**  
- `hecate://context/authz-catalog` — filtered catalog for self-service assignment discovery  

Authorization is enforced **only on the Rust API**. Never assume access beyond what those contexts describe.
