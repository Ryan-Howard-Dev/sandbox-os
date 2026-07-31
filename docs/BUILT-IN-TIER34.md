# BUILT-IN-TIER34.md — The tier34 Platform Foundation Specification

## Document Metadata

| Field | Value |
|-------|-------|
| **Type** | Platform Foundation |
| **Status** | **Active** |
| **Version** | **1.0.0** |
| **Last updated** | 2026-07-24 |
| **Applies to** | tier34 — household Sandbox Server Platform Foundation |
| **Related ADRs** | [D-047](./DECISIONS.md#d-047--tier34-platform-foundation-v100-active), [D-003](./DECISIONS.md#d-003--one-tier34-per-household), [D-020](./DECISIONS.md#d-020--vault-constitutional-spec-built-in-vaultmd), [D-029](./DECISIONS.md#d-029--tier34-platform-foundation-constitutional-spec) |
| **Engineering layer** | [engineering/tier34/](./engineering/tier34/) |
| **Navigation hub** | [TIER34-INDEX.md](./TIER34-INDEX.md) |

## Scope & Conformance

This document defines the constitutional responsibilities, boundaries, and invariants for **tier34** — the household Sandbox Server Platform Foundation of Sandbox OS. Implementation details belong in linked Engineering Specifications, cross-repo server docs, and Architecture Decision Records (ADRs).

The key words SHALL, SHALL NOT, SHOULD, SHOULD NOT, and MAY are to be interpreted as described in RFC 2119.

Statements using these terms are normative. All other text is informative unless marked otherwise.

## Constitutional Inheritance

This document SHALL be interpreted in conjunction with [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) (Platform Constitution — highest architectural authority). Where conflicts exist between documents at different levels, resolution SHALL follow this hierarchy:

1. **Platform Constitution** ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md))
2. **Station / Service Constitutions** (this document and peer `BUILT-IN-*.md` specs)
3. **Architecture Decision Records** ([DECISIONS.md](./DECISIONS.md))
4. **Engineering Specifications** ([engineering/](./engineering/))
5. **Reference Implementations**

Lower-level documents SHALL conform to higher-level documents. This component specification yields to the Platform Constitution unless the Platform Constitution explicitly delegates authority to this component.

> **Template migration:** This document uses the 11-section [COMPONENT-CONSTITUTION-TEMPLATE.md](./COMPONENT-CONSTITUTION-TEMPLATE.md) structure (D-026, **D-047**). Supersedes BUILT-IN-TIER34.md v0.1.0; amends D-029.

---

## 1. Purpose & Vision

> **tier34 is the sovereign household Sandbox Server of Sandbox OS.** External cloud sync vendors, social platforms, and surveillance warehouses MAY offer convenience but SHALL NEVER define tier34's trust model, data ownership, or household topology. One tier34 per household (D-003) — optional, local-first, and never a decrypting intermediary for Vault secrets.

tier34 provides **sync transport**, **platform APIs** (outbox, marketplace, device coordination), and **locker manifest/blob coordination** for household devices. It is **not** a surveillance warehouse, not the canonical store for user documents, and not required for offline operation.

Implementation currently lives in `sovereign-music-console/tier34-server/` until extraction to a shared `sandbox-server` package ([TIER34-EXTRACTION.md](../sandbox-os-core/docs/TIER34-EXTRACTION.md)).

---

## 2. Constitutional Responsibilities

tier34 exclusively owns **household platform transport and coordination** at the constitutional level:

* **Opaque blob transport:** Relay end-to-end encrypted (E2EE) sync payloads between household devices without decrypt capability — especially Vault ciphertext blobs (D-020).
* **Platform outbox and social APIs:** Household-scoped publish/list semantics for posts, shares, and social primitives — one outbox pattern for all stations (see [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md)).
* **Marketplace coordination:** Local household listings and locker-backed media references — not a global app store ledger.
* **Locker manifest and blob coordination:** Content-addressed blob storage and manifest replication for stations that share the household locker (Music today; Docs, Marketplace, Builder as clients).
* **Household device discovery anchor:** Stable household backend URL (`sandbox_tier34_backend_url`) for health probes, device secrets sync, and peer session relay.
* **Optional future modules:** Mail server module (v1+), overlay/network config relay for Ghost — documented in station specs; not required for tier34 v0 conformance.

---

## 3. Core Invariants

### Definitions

* **Household:** The set of devices sharing one tier34 backend URL and household keys — one tier34 instance per household (D-003).
* **Local-first:** Stations remain authoritative on-device; tier34 augments sync when reachable — not a mandatory online gate.
* **Opaque blob:** Ciphertext or content-addressed bytes tier34 stores and relays without interpreting plaintext semantics.
* **Explicit user configuration:** Federation, cloud relay, and remote tier34 hosting require deliberate user setup — no default planet-scale exposure.

1. **One-household invariant:** At most one tier34 instance SHALL be the configured household anchor per home — not multiple competing hub URLs without user-visible migration.
2. **Zero-knowledge Vault invariant:** tier34 SHALL NOT gain decrypt capability for Vault payloads (D-020).
3. **Local-first invariant:** Station operation SHALL continue when tier34 is offline; sync features degrade gracefully.
4. **Derived-state invariant:** Index and other semantic-layer artifacts SHALL remain reconstructible from canonical station storage — tier34 locker is transport/coordination, not the sole source of truth for searchable user data.
5. **Failure-isolation invariant:** tier34 outage SHALL NOT corrupt canonical data on devices or prevent unrelated stations from operating locally.
6. **Explicit-federation invariant:** Server-to-server friend pull and global federation SHALL require explicit user configuration — not enabled by default in v0.
7. **No-body-logging invariant:** tier34 SHALL NOT persist document bodies or vault plaintext in logs or debug dumps.
8. **Replaceability invariant:** `sandbox-server` extraction SHALL preserve capability contracts so stations bind to behavior, not Music-repo internals (D-003, TIER34-EXTRACTION).

An implementation conforms to this specification only if all Core Invariants above are satisfied.

---

## 4. Capability Contracts

Behavioral contracts only. Wire formats, HTTP paths, and WebSocket framing belong in [engineering/tier34/](./engineering/tier34/) and [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md). Stations discover tier34 capabilities via the [Capability Registry](./BUILT-IN-CAPABILITY-REGISTRY.md) mesh when shipped (D-043 v0 gap: ad-hoc URLs today).

### SyncTransport

* **Input:** Opaque ciphertext blob + version metadata + device identity from an authorized station client.
* **Output:** Stored blob retrievable by other household devices; conflict metadata surfaced to owning station — tier34 does not merge plaintext.
* **Consent:** Sync MUST be opt-in per household; no silent upload of station-local data.
* **Side effects:** Blob storage on household server disk; no content inspection.

### OutboxPublisher

* **Input:** Signed or authenticated publish request from a station (post, share, listing, message envelope per platform model).
* **Output:** Durable outbox entry addressable by household clients; list/filter by type and author key id.
* **Consent:** Publishing requires station-level user action; visibility flags honored at API layer (E2E payload encryption is station responsibility).
* **Side effects:** Household-local social/marketplace state — not global federation in v0.

### LockerCoordinator

* **Input:** Manifest updates and content-addressed blob PUT/GET from authorized clients.
* **Output:** Consistent manifest view per household; blob availability by hash.
* **Consent:** Locker participation is explicit per station; Music/Docs/Marketplace each define merge rules.
* **Side effects:** Disk usage on tier34 host; stations own conflict resolution — tier34 stores bytes and manifest pointers.

### HealthProbe

* **Input:** Probe request from shell, Spread post-install wizard, or station client.
* **Output:** Reachability and minimal server identity (version, optional capability flags) — no user data.
* **Side effects:** None beyond response; stations soft-fail when unreachable.

### DeviceSecretsBroker

* **Input:** Encrypted or structured device-secret updates from household clients (API keys, prefs — distinct from Vault credential blob in v0).
* **Output:** Per-device secret document retrievable on peer devices.
* **Consent:** Device pairing and secret sync require household trust establishment.
* **Side effects:** `device-secrets` store on server — MUST NOT conflate with Vault E2EE blob without ADR.

---

## 5. Ownership & Boundaries

### Ownership Matrix

| Component | Owns | Consumes | Exposes |
|-----------|------|----------|---------|
| **tier34** | Household sync transport, platform outbox/social/marketplace APIs, locker manifest/blob relay, device-secrets blob store, peer-sync relay, health endpoint | Ghost (optional overlay reach), station-signed payloads | SyncTransport, OutboxPublisher, LockerCoordinator, HealthProbe, DeviceSecretsBroker |
| **Vault** | Cryptographic identities, E2EE sealed credentials | tier34 (optional opaque blob transport) | `SignPayload`, `VerifySignature`, `DeriveSessionKey` — **never** tier34 decryption |
| **Docs (Drive)** | Canonical user documents, locker file bytes | tier34 (optional sync), Vault | File access, conflict-copy semantics |
| **Index** | Derived full-text search, query engine | Drive, Harvest exports, Archive bundles — **not** tier34 as source of truth | `QueryIndex` ([INDEX-SPEC.md](./INDEX-SPEC.md)) |
| **Ghost** | WireGuard overlay, network policy | tier34 (optional config relay) | Overlay reach — tier34 does not own VPN tunnels |
| **Stations** | Domain data and UX | tier34 (optional sync/APIs), Vault, Drive | Station-specific views over shared platform APIs |

### Constitutional Boundaries

* tier34 SHALL NOT decrypt Vault blobs or derive vault master keys — zero-knowledge transport only (D-020).
* tier34 SHALL NOT become the canonical store for user documents — **Docs (Drive)** owns document bytes and conflict resolution policy.
* tier34 SHALL NOT log document bodies, message plaintext (long-term), or vault ciphertext contents in operational logs.
* tier34 SHALL NOT require cloud connectivity — household devices MUST continue local-first operation when tier34 is offline or unconfigured.
* tier34 SHALL NOT implement friend-to-friend federation pull as a v0 requirement — `POST /api/social/inbox/pull` returning 501 is acceptable until explicit user configuration and ADR-gated federation ships.
* tier34 SHALL NOT duplicate station domain logic (music extraction, browser rendering, mail composition UI) — stations remain clients.
* tier34 SHALL NOT become a central surveillance install or usage ledger — aligned with Platform Constitution non-goals.
* tier34 is not an identity provider — keys and signatures live in stations/Vault.
* tier34 SHOULD default to LAN binding; exposure beyond household requires explicit port-forward, VPS, or Ghost overlay configuration.

### Failure & Recovery (Boundary Semantics)

* **Offline household:** Devices continue local-first; sync queues locally or skips — no loss of canonical on-device state.
* **Health probe failure:** Shell and stations soft-fail; do not block local Vault unlock, Tide browsing, or Drive edits.
* **Locker conflicts:** Resolved per owning station rules; tier34 stores competing blobs/manifest versions as directed by clients.
* **Recovery:** Re-pointing `sandbox_tier34_backend_url`; locker manifest resync from canonical device exports; Index rebuild from Drive — not from tier34 alone.

---

## 6. Relationship to Peer Components

```text
                    ┌─────────────────────────────────┐
                    │  Stations (clients)            │
                    │  Music · Mail · Docs · Vault ·   │
                    │  Ghost · Conduit · Shell · Tide │
                    └───────────────┬─────────────────┘
                                    │ capability contracts
                    ┌───────────────▼─────────────────┐
                    │  tier34 (household server)         │
                    │  sync · outbox · locker · health   │
                    └───────────────┬─────────────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
         Spread (post-install)   Ghost (overlay)    optional LAN/VPS
         optional household URL   reach to tier34    hosting
```

* **All stations are clients** — tier34 exposes platform capabilities; no station embeds the server as an irreplaceable monolith (Replaceability Principle).
* **Spread** ([BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) v1.0.0) — optional post-install household URL configuration only; Spread owns deployment lifecycle, not tier34 internals.
* **Ghost** ([GHOST-SPEC.md](./GHOST-SPEC.md) v1.0.0) — optional overlay path for remote household reach; tier34 does not own WireGuard; optional encrypted network profile relay.
* **Vault** ([BUILT-IN-VAULT.md](./BUILT-IN-VAULT.md) v1.0.0) — consumes SyncTransport for E2EE blobs only; encryption boundaries stay in Vault.
* **Index** ([INDEX-SPEC.md](./INDEX-SPEC.md) v1.0.0 Active, D-041) — rebuilds from Drive/Archive/Harvest canonical sources; tier34 locker is not the search index of record.
* **Tide** ([BUILT-IN-TIDE.md](./BUILT-IN-TIDE.md) v1.0.0) — optional bookmark sync when user-configured.
* **Capability Registry** ([BUILT-IN-CAPABILITY-REGISTRY.md](./BUILT-IN-CAPABILITY-REGISTRY.md) v1.0.0) — target discovery for tier34 capability contracts (D-043).

### Related documentation

| Doc | Role |
|-----|------|
| [TIER34-INDEX.md](./TIER34-INDEX.md) | Cross-repo navigation hub |
| [TIER34-FOUNDER-BRIEF.md](./TIER34-FOUNDER-BRIEF.md) | Founder executive summary |
| [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md) | Platform API surface |
| [TIER34-EXTRACTION.md](../sandbox-os-core/docs/TIER34-EXTRACTION.md) | Extraction plan to sandbox-server |
| [engineering/vault/sync-blob-format.md](./engineering/vault/sync-blob-format.md) | E2EE opaque blob structure |
| [engineering/tier34/](./engineering/tier34/) | tier34 engineering specs (stub) |

---

## 7. Non-Goals

tier34 is not intended to:

* Decrypt Vault blobs or act as a password/credential store (Vault owns E2EE; DeviceSecretsBroker is distinct convenience storage).
* Become the canonical document store or search index (Drive and Index own those layers).
* Require always-on cloud connectivity or mandatory account creation with a vendor.
* Operate as a global surveillance warehouse, usage ledger, or behavioral analytics backend.
* Terminate Ghost VPN tunnels or own WireGuard policy (Ghost Platform Foundation).
* Implement station domain logic (browser rendering, mail UI, music extraction).
* Enable planet-scale federation or friend pull by default without explicit user configuration.
* Persist message plaintext or document bodies in long-term operational logs.

---

## Appendix A — v0 Implementation Gaps

| Area | Constitutional target | v0 status | Gap |
|------|----------------------|-----------|-----|
| **Constitutional spec** | BUILT-IN-TIER34.md v1.0.0 Active | **This document** | — |
| **Reference server** | tier34-server household anchor | **Music repo** `tier34-server/` on :3001 | Extraction to `sandbox-server` TBD |
| **Platform routes** | Outbox, marketplace, device secrets | Partial — Music-scoped | [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md) |
| **Vault opaque blob sync** | SyncTransport for E2EE blobs | Route planned | [engineering/vault/sync-blob-format.md](./engineering/vault/sync-blob-format.md) |
| **Shell health client** | HealthProbe consumer | Stub in `sandbox-os-core/server/` | v0.5 target |
| **Federation pull** | Explicit-federation invariant | `POST /api/social/inbox/pull` → 501 | Acceptable v0 |
| **Ghost network profile relay** | Encrypted peer blob relay | **Not implemented** | Future tier34 module |
| **Mail server module** | v1+ optional | Not shipped | [BUILT-IN-MAIL.md](./BUILT-IN-MAIL.md) |
| **DM E2E in outbox** | Ciphertext envelopes | v0 plaintext on disk (legacy seam) | ADR-governed convergence |
| **Capability Registry mesh** | Registry-mediated tier34 discovery | Ad-hoc `sandbox_tier34_backend_url` | D-043 |
| **sandbox-server extraction** | Replaceability invariant | Criteria not met (one station). Module boundary is documented; package is not extracted — these are distinct states and no `sandbox-server` package exists. | [TIER34-EXTRACTION.md](../sandbox-os-core/docs/TIER34-EXTRACTION.md) |

### Phased Evolution (Informative)

| Milestone | Target |
|-----------|--------|
| **v0 (current)** | `tier34-server/` in Music repo; platform routes; locker sync; health :3001; Music UI :3002 |
| **v0.5** | Household social outbox stable; Vault opaque blob sync route; shell health client |
| **v1** | Optional mail module; federation pull behind explicit consent; Ghost overlay config relay |
| **Extraction** | Platform core → `sandbox-server` npm package when two or more stations depend on shared server code |

Changes to Core Invariants or Purpose require ADR approval (D-047 amends D-029).

---

## Revision History

| Version | Date | Summary |
| --- | --- | --- |
| 1.0.0 | 2026-07-24 | **Active v1.0.0** — 11-section component template completion (D-047). Preserves eight binding invariants including zero-knowledge Vault transport; five capability contracts; INDEX-SPEC authority for search layer. Supersedes v0.1.0; amends D-029. |
| 0.1.0 | 2026-07-23 | Initial Platform Foundation constitutional spec (D-029). |
