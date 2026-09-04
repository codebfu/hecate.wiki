# Propylaea

**Propylaea** is the Internet-facing **agent proxy**. It sits in front of Hecate so Lampads on untrusted networks never need a direct path to the control plane’s full API surface.

Source: [hecate-propylaea](https://github.com/codebfu/hecate-propylaea)

## Role

```text
Lampad --HTTPS agent API--> Propylaea --validate then forward--> Hecate API
```

- Accepts **only** `/api/v1/agent/*` (UI, admin, MCP, `/internal/*` → 404)
- Verifies signed agent requests early (Ed25519, skew, nonce) against a synced key cache
- Prechecks enrollment token HMACs; the one-shot claim remains on Hecate
- **Fail closed** if the proxy is revoked or sync returns 403
- Hecate **always re-validates** — Propylaea is an early filter, not a replacement trust boundary

## Deploy (summary)

Full steps: [propylaea docs/install.md](https://github.com/codebfu/hecate-propylaea/blob/master/docs/install.md)

1. Run Propylaea + TLS (often port **18443**) with `UPSTREAM_HECATE_URL` and the same `API_KEY_PEPPER` as Hecate.
2. Create a proxy enrollment token (`penr_…`) in the Hecate UI.
3. Start with `PROXY_ENROLLMENT_TOKEN`; clear it after successful enroll.
4. Point Lampad `server_url` at Propylaea.

### Forget / re-enroll

- `hecate-propylaea forget` (or compose equivalent) wipes local proxy identity until a new enroll.
- Re-enroll: UI → **Proxies → Create re-enrollment token** → set token → restart.

## Threat model (short)

Propylaea is exposed; Hecate may stay private. Architecture and security details:

- [architecture.md](https://github.com/codebfu/hecate-propylaea/blob/master/docs/architecture.md)
- [security.md](https://github.com/codebfu/hecate-propylaea/blob/master/docs/security.md)

## Related

- [Agents (Lampad)](Agents-Lampad)
- [Install](Install)
- [Ecosystem](Ecosystem)
