# Getting started

Minimal path from zero to a useful MCP session.

## 1. Deploy Hecate

**Local / smoke test** (from the [hecate](https://github.com/codebfu/hecate) repo):

```bash
make prerequisites
make test
make docker-up
```

- Operator UI: `http://127.0.0.1:8080`
- MCP (loopback): `http://127.0.0.1:3100`

**Production** (GHCR images + HTTPS): see [Install](Install) and the full [docs/install.md](https://github.com/codebfu/hecate/blob/master/docs/install.md).

Configure strong secrets, WebAuthn origin, and `RELEASE_SIGNING_PUBLIC_KEY_B64` for the official feature repo.

## 2. Create an operator and sign in

1. Complete first-run / bootstrap for the admin operator (see install guide).
2. Register a **WebAuthn** credential.
3. Open the Operator UI and confirm you can see **Machines**, **AI identities**, and **Authz** admin areas.

## 3. Enroll a Lampad

1. In the UI, create an enrollment token for a new machine.
2. Install `hecate-lampad` for the OS (from the signed feature repository or your release channel).
3. Point `server_url` at Hecate (or at [Propylaea](Propylaea) if agents are on the Internet).
4. Run enroll; confirm the machine appears online.

Details: [Agents (Lampad)](Agents-Lampad).

## 4. (Optional) Put Propylaea in front

If agents cannot reach Hecate privately, deploy Propylaea on the edge, enroll it with a `penr_…` token, and point Lampads at the proxy URL. See [Propylaea](Propylaea).

## 5. Define authorization for AI

1. Create a **Fleet Scope** (start with one machine or a tight tag set).
2. Create a **Capability Profile** (start without broad `shell.run`, or require approval).
3. Create an **Access Grant** linking them.
4. Create an **AI identity** and **Grant Assignment** (keep shell/elevation approval on for production).

See [Authorization](Authorization).

## 6. Issue an MCP API key and connect a client

1. **Admin → AI identities → API keys** — create a key (`hecate_…`, shown once).
2. Configure Cursor / Claude / Hermes per [MCP clients](MCP-Clients).
3. Prefer env-var injection for the Bearer token; never commit secrets.
4. In a new chat, have the client read overview / permissions skills, then `list_machines`.

## 7. Run a safe first command

Prefer a low-risk command such as `system.info` on a single in-scope machine. Confirm status via `get_command` or the Operator UI queue.

If the result is `pending_approval`, approve it in the UI — that is expected when approvals are enabled.

## Checklist

- [ ] Hecate up; UI reachable over HTTPS in production  
- [ ] At least one Lampad online  
- [ ] Scope + profile + grant + assignment created  
- [ ] MCP key stored securely; client returns tools after init  
- [ ] First command audited in the UI  

Next: [Why safer than SSH](Why-Hecate-is-safer-than-SSH) · [Security & ops](Security-and-ops)
