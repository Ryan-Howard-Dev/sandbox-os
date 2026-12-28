# tier34 Documentation Index

**Last updated:** 2026-07-23  
**Constitutional authority:** [BUILT-IN-TIER34.md](./BUILT-IN-TIER34.md)  
**Status:** Navigation hub — implementation spans four repos

Use this index to find tier34 (Sandbox Server) documentation across **sandbox-os**, **sandbox-os-core**, **sovereign-music-console**, and **sandbox-conduit** (the Builder station client, §7 below). For immutable architecture choices, see [DECISIONS.md](./DECISIONS.md) (D-003, D-020, D-029).

---

## 1. What is tier34?

**tier34** is the **household Sandbox Server** — a Platform Foundation that provides sync transport, platform APIs (outbox, marketplace, device secrets), and locker coordination. It is **not** a music-only backend, not a surveillance warehouse, and **not** required for offline use.

| Name | Meaning |
|------|---------|
| **tier34** | Internal/platform name — "Tier 3 & 4" extraction node heritage from Music repo |
| **Sandbox Server** | User-facing / OS name for the same process |
| **sandbox-server** | Future extracted npm package ([TIER34-EXTRACTION.md](../sandbox-os-core/docs/TIER34-EXTRACTION.md)) |
| **Household hub** | One instance per home (D-003) — shared `sandbox_tier34_backend_url` |

### Port naming map (3001 vs 3002)

| Port | Process | Repo path | Notes |
|------|---------|-----------|-------|
| **3001** | **tier34-server** (Sandbox Server API) | `sovereign-music-console/tier34-server/` | Health, locker, platform APIs, peer-sync, music extraction backends |
| **3002** | **Music UI** (Vite dev server) or **Station Launcher** | Music: Vite; OS: `sandbox-os-core/shell/launcher` (`SANDBOX_LAUNCHER_PORT`) | Client UI — **not** tier34; probes tier34 at configured URL |

**Rule of thumb:** configure stations and shell with **tier34 = :3001** (or LAN IP equivalent). `:3002` is a **client** port — do not confuse with the server.

```text
  Station / Shell (:3002 or native)          tier34-server (:3001)
  ───────────────────────────────          ──────────────────────
  Music UI · Launcher · Conduit      HTTP   locker · outbox · health
```

**Executive summary:** [TIER34-FOUNDER-BRIEF.md](./TIER34-FOUNDER-BRIEF.md) — founder's state-of-the-foundation brief (implementation matrix, debt, gaps).

---

## 2. Reading order

| Step | Audience | Start here |
|------|----------|------------|
| 0 | Founders / executives | [TIER34-FOUNDER-BRIEF.md](./TIER34-FOUNDER-BRIEF.md) — executive summary: status, debt, platform relationships |
| 1 | Everyone | [BUILT-IN-TIER34.md](./BUILT-IN-TIER34.md) — constitutional role, boundaries, invariants |
| 2 | Architects | [DECISIONS.md](./DECISIONS.md) — D-003 (one hub), D-020 (Vault zero-knowledge), D-029 (this spec) |
| 3 | Platform API designers | [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md) — outbox, messages, marketplace model |
| 4 | Operators | [Sandbox Audio / TIER34.md](https://github.com/Ryan-Howard-Dev/sandbox-audio/blob/main/TIER34.md) — run server, endpoints |
| 5 | Implementers | [TIER34-EXTRACTION.md](../sandbox-os-core/docs/TIER34-EXTRACTION.md) — what extracts vs stays in Music |
| 6 | Dev bench (Windows) | [WSL-DEV-SETUP.md](./WSL-DEV-SETUP.md) — systemd tier34 on :3001 |
| 7 | Cross-repo map | [MUSIC-CONSOLE-LINK.md](./MUSIC-CONSOLE-LINK.md) — shipped vs not shipped APIs |

---

## 3. sandbox-os (constitutional & decisions)

| Doc | Role |
|-----|------|
| [TIER34-FOUNDER-BRIEF.md](./TIER34-FOUNDER-BRIEF.md) | **Executive summary** — founder brief: status, execution matrix, debt, gaps |
| [BUILT-IN-TIER34.md](./BUILT-IN-TIER34.md) | **Constitutional authority** — Platform Foundation spec v1.0.0, Status Active (D-047, which amends D-029 and supersedes the v0.1.0 partial draft) |
| [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) | Platform Constitution §4 — tier34 among Platform Foundations |
| [BUILT-IN-VAULT.md](./BUILT-IN-VAULT.md) | Vault — tier34 as optional opaque sync transport |
| [BUILT-IN-DOCS.md](./BUILT-IN-DOCS.md) | Drive — canonical docs; tier34 household sync |
| [BUILT-IN-MAIL.md](./BUILT-IN-MAIL.md) | Mail — optional tier34 mail module (v1+) |
| [BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) | Spread — optional post-install tier34 pairing |
| [GHOST-SPEC.md](./GHOST-SPEC.md) | Ghost — overlay reach to household tier34 (Platform Foundation); product UX: [BUILT-IN-VPN.md](./BUILT-IN-VPN.md) |
| [VAULT-PASSWORDS.md](./VAULT-PASSWORDS.md) | Vault blob sync via tier34 — phased checklist |
| [MUSIC-CONSOLE-LINK.md](./MUSIC-CONSOLE-LINK.md) | Music ↔ OS station mapping; API shipped matrix |
| [MARKETPLACE.md](./MARKETPLACE.md) | Marketplace concept — locker-native listings |
| [DECISIONS.md](./DECISIONS.md) | D-003, D-007, D-020, D-029 |
| [CHRONICLE.md](./CHRONICLE.md) | Design session notes — tier34 hub, gaps |
| [GETTING-STARTED.md](./GETTING-STARTED.md) | Phase 0 — tier34 connected deliverable |
| [WSL-DEV-SETUP.md](./WSL-DEV-SETUP.md) | Windows/WSL tier34 operator guide |
| [FIRE-TABLET.md](./FIRE-TABLET.md) | Fire tablet as tier34 client wedge |

---

## 4. sandbox-os-core (shell & platform API)

| Doc | Role |
|-----|------|
| [ARCHITECTURE.md](../sandbox-os-core/docs/ARCHITECTURE.md) | Shell vs server two-halves diagram |
| [STATIONS-ARCHITECTURE.md](../sandbox-os-core/docs/STATIONS-ARCHITECTURE.md) | Station topology — tier34 as household node |
| [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md) | Unified outbox, messages, marketplace API surface |
| [TIER34-EXTRACTION.md](../sandbox-os-core/docs/TIER34-EXTRACTION.md) | Platform vs music module split; extraction triggers |
| `sandbox-os-core/server/health-check.mjs` | Shell/installer tier34 probe |
| `sandbox-os-core/server/config.json` | Default `http://localhost:3001` |
| `sandbox-os-core/shell/launcher/` | Station launcher daemon (:3002) — tier34 health env |

---

## 5. sovereign-music-console (reference implementation)

| Doc | Path | Role |
|-----|------|------|
| Operator guide | [Sandbox Audio / TIER34.md](https://github.com/Ryan-Howard-Dev/sandbox-audio/blob/main/TIER34.md) | Quick start, port 3001 endpoints, env |
| Locker sync | [Sandbox Audio / LOCKER_SYNC.md](https://github.com/Ryan-Howard-Dev/sandbox-audio/blob/main/LOCKER_SYNC.md) | Manifest/blob replication protocol |
| Self-host | [Sandbox Audio / SELF_HOST.md](https://github.com/Ryan-Howard-Dev/sandbox-audio/blob/main/SELF_HOST.md) | Deployment on Pi/VPS/LAN |
| Architecture | [Sandbox Audio / sandbox-architecture.md](https://github.com/Ryan-Howard-Dev/sandbox-audio/blob/main/docs/sandbox-architecture.md) | Music station ↔ tier34 relationship |
| Overlay network | [Sandbox Audio / overlay-network.md](https://github.com/Ryan-Howard-Dev/sandbox-audio/blob/main/docs/overlay-network.md) | Network overlay sketches |
| Validation | [Sandbox Audio / tier34-validation.md](https://github.com/Ryan-Howard-Dev/sandbox-audio/blob/main/docs/tier34-validation.md) | Server validation suite |
| ADR bundled tier34 | [Sandbox Audio / ADR 003](https://github.com/Ryan-Howard-Dev/sandbox-audio/blob/main/adr/003-bundled-tier34-tauri-desktop.md) | Desktop bundles local tier34 |
| Audits | [Sandbox Audio / audit documents](https://github.com/Ryan-Howard-Dev/sandbox-audio/tree/main/docs/audit) | Deployment, launcher, library invariants |

### Code locations (Music repo)

| Path | Role |
|------|------|
| `sovereign-music-console/tier34-server/` | **Server root** — `index.ts`, routes, workers |
| `tier34-server/routes/platform.ts` | Social outbox, marketplace stubs |
| `tier34-server/lib/lockerStorage.ts` | Locker manifest + blobs |
| `tier34-server/lib/deviceSecrets.ts` | Device secrets broker |
| `src/tier34ServerProbe.ts` | Client health probe |
| `src/deviceSecretSync.ts` | Client → `/api/device/secrets` |
| `npm run start:tier34` | Start server on :3001 |
| `npm run dev:all` | UI :3002 + tier34 :3001 |

---

## 6. Engineering specifications

| Doc | Role |
|-----|------|
| [engineering/tier34/README.md](./engineering/tier34/README.md) | tier34 engineering layer index (**stub** — future transport specs) |
| [engineering/vault/sync-blob-format.md](./engineering/vault/sync-blob-format.md) | E2EE Vault opaque blob — tier34 transport format |
| [engineering/vault/database-schema.md](./engineering/vault/database-schema.md) | Separation from tier34 `device-secrets.json` |
| [engineering/tide/privacy-subsystem.md](./engineering/tide/privacy-subsystem.md) | `tier34-mirror` bookmark update policy |
| [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md) | API paths and OutboxEntry model (engineering-adjacent) |

**Planned** under `engineering/tier34/`: locker wire protocol, health probe schema, peer-sync session contract, federation pull protocol.

---

## 7. Implementation paths

| Concern | Canonical location | Consumer |
|---------|-------------------|----------|
| Server process | `sovereign-music-console/tier34-server/` | All stations via HTTP/WS |
| Default URL config | `sandbox-os-core/server/config.json` | Shell, installer |
| Health probe | `sandbox-os-core/server/health-check.mjs` | Launcher, Spread |
| Music client probe | `sovereign-music-console/src/tier34ServerProbe.ts` | Music settings |
| Device secrets sync | `sovereign-music-console/src/deviceSecretSync.ts` | Music addons |
| WSL operator scripts | [scripts/wsl/](../scripts/wsl/) | `tier34-status.ps1`, `start-tier34-and-wait.ps1` |
| Conduit tier34 client | `sandbox-conduit (1)/docs/tier34-connection.md` | Builder station (health today) |
| Future package | `sandbox-server` (not created) | Per TIER34-EXTRACTION.md |

---

## 8. Gaps & not built

| Gap | Status | Notes |
|-----|--------|-------|
| `BUILT-IN-TIER34.md` | **Filled** (2026-07-23) | Was constitutional gap — now D-029 |
| Federation pull `POST /api/social/inbox/pull` | **501 / not implemented** | Explicit user config required before v1 |
| E2E message crypto | **Not shipped** | v0 DMs plaintext on disk — aspirational E2E in outbox payloads |
| Follows sync to tier34 | **Not built** | D-007 — device-local until social sync ships |
| Conduit Feed/locker UI | **Health probe only** | D-003 — wiring TBD |
| `sandbox-server` npm package | **Not extracted** — module boundary documented, package not created | Blocked on second station hard dependency. Extraction has not started; the two states are distinct. Matches [BUILT-IN-TIER34.md](./BUILT-IN-TIER34.md) Appendix A. |
| `engineering/tier34/*` detailed specs | **Stub only** | Index at [engineering/tier34/README.md](./engineering/tier34/README.md) |
| Signature verification on outbox | **Not implemented** | Not partial: `routes/platform.ts` accepts `authorKeyId` and `signature` as opaque strings and never verifies them; no asymmetric-crypto dependency exists in the repo. P0 before federation ([PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md)) |
| tier34 mail module | **Future v1+** | [BUILT-IN-MAIL.md](./BUILT-IN-MAIL.md) |

---

## 9. Related decisions (quick reference)

| ID | Summary |
|----|---------|
| **D-003** | One tier34 per household; lives in Music repo today |
| **D-007** | Follows device-local until `/api/social/*` sync |
| **D-020** | tier34 SHALL NOT decrypt Vault blobs |
| **D-029** | BUILT-IN-TIER34 constitutional spec ratified |

---

## Revision history

| Date | Summary |
|------|---------|
| 2026-07-23 | Initial index — cross-repo navigation hub for tier34 / Sandbox Server |
