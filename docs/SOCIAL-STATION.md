# SOCIAL-STATION.md — The Decentralized Social & Feed Architecture

## Document Metadata

| Field | Value |
|-------|-------|
| **Type** | Architectural Specification |
| **Status** | Active |
| **Version** | 1.0.1 |
| **Last updated** | 2026-07-23 |
| **Applies to** | Sandbox Social station (`social` / `sandbox-social`) — feed, threads, household outbox client |
| **Station constitution** | **BUILT-IN-SOCIAL** — does not exist yet; future station constitution after founder ratification |
| **Related ADRs** | [D-033](./DECISIONS.md#d-033--social-station-architectural-spec-v100-active) (this spec); [D-035](./DECISIONS.md#d-035--social-and-video-remain-separate-station-architectural-specs) (station separation); [D-007](./DECISIONS.md#d-007--follows-are-device-local-until-server-sync-ships), [D-011](./DECISIONS.md#d-011--federation-over-central-social-graph) (federation path) |
| **Engineering layer** | [engineering/social/](./engineering/social/) (stub — outbox schema, feed sync, thread rendering) |

## Constitutional Inheritance

This document SHALL be interpreted in conjunction with [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) (Platform Constitution — highest architectural authority). Where conflicts exist between documents at different levels, resolution SHALL follow the governance hierarchy:

1. **Platform Constitution** ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md))
2. **Station / Service Constitutions** (peer `BUILT-IN-*.md` specs — `BUILT-IN-SOCIAL` future)
3. **Architecture Decision Records** ([DECISIONS.md](./DECISIONS.md))
4. **Engineering Specifications** ([engineering/](./engineering/))
5. **Reference Implementations**

Lower-level documents SHALL conform to higher-level documents. This architectural specification yields to the Platform Constitution and, when ratified, to a future `BUILT-IN-SOCIAL.md` station constitution unless the Platform Constitution explicitly delegates authority to this document.

## Scope & Conformance

This document defines the architectural boundaries, synchronization models, and outbox contracts for the native Social station of Sandbox OS. The key words SHALL, SHALL NOT, SHOULD, SHOULD NOT, and MAY are to be interpreted as described in RFC 2119.

---

## 1. Purpose & Vision

Traditional social networks and link-sharing platforms require users to surrender their data, identity, and attention to centralized corporate servers governed by advertising algorithms and engagement incentives.

The Sandbox Social station provides a sovereign microblogging, discussion, and link-sharing interface powered entirely by the household `tier34` server infrastructure. Users connect, share, and discuss peer-to-peer without telemetry, tracking, or gatekeepers.

---

## 2. The Outbox Capability Model

Social entries (posts, replies, threads, listings) are treated as universal platform objects managed through `tier34`'s abstract outbox capability.

* **Durable Outbox Entry:** Every post is serialized as a standardized `OutboxEntry` JSON schema containing content, timestamp, author signature, and cryptographic references.
* **Local-First Authoritativeness:** Posts authored offline are committed to local canonical storage and automatically queued in the local `tier34` outbox for mesh propagation upon reconnection.
* **Zero Body Logging on Relay:** Household `tier34` servers act as relay transport hubs; they process route delivery and local caching but SHALL NOT perform behavioral analytics, view tracking, or ad targeting.

### OutboxEntry (platform model)

Per [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md), every published object is an `OutboxEntry`:

| Field | Role |
|-------|------|
| `id` | Stable entry identifier |
| `type` | `'message' \| 'post' \| 'listing' \| 'share'` |
| `authorKeyId` | Intended as an Ed25519 public identity id; stored as an opaque string today |
| `createdAt`, `updatedAt` | Unix timestamps |
| `visibility` | `'public' \| 'friends' \| 'direct' \| 'unlisted'` |
| `payload` | Post body, DM ciphertext, or listing fields |
| `mediaRefs` | Locker blob hashes (images, attachments) |
| `toKeyId?`, `threadId?` | Direct message routing |
| `signature?` | Field for an author signature over the entry — **tier34 does not verify it today** |

**Signature status (v0):** `authorKeyId` and `signature` are accepted and stored as opaque strings by `tier34-server/routes/platform.ts`. No signature verification exists, and the repo carries no asymmetric-crypto dependency. Social station therefore MUST NOT present `authorKeyId` as an authenticated identity in UI. Verification is a P0 blocker before federation — an unverified `authorKeyId` on a server-to-server pull would let any peer publish under any identity.

Social station primarily publishes `type: post` and consumes `post`, `share`, and subscribed peer entries. Marketplace listings use `type: listing` — see §6.

---

## 3. Core Architectural Invariants

1. **Chronological Purity:** The UI SHALL render feeds in strict reverse-chronological order. Algorithmic sorting, engagement-weighted promotion, and programmatic timeline manipulation are structurally forbidden.
2. **Cryptographic Identity Binding:** All social posts SHALL be signed by the author's cryptographic key managed by `Vault`, ensuring immutable authorship verification across the federated mesh.
3. **Explicit Federation:** Direct peer-to-peer fetching from external nodes SHALL require explicit user subscription or household node policy. Automatic scraping or uninvited data harvesting is blocked at the network layer by `Ghost`.
4. **Transient Caching:** Timeline caches stored on client stations SHALL be treated as derived state, fully erasable and rebuildable from the underlying `tier34` storage sync.

---

## 4. Capability Contracts

The Social station exposes capabilities to the Capability Mesh:

* `PublishPost()`: Commits a signed `OutboxEntry` to the local `tier34` node.
* `SyncFeed()`: Fetches differential updates from local and trusted peer outboxes.
* `RenderThread()`: Maps hierarchical discussion payloads into a clean reading interface.

---

## 5. Ownership Matrix

| Concern | Owner | Notes |
|---------|-------|-------|
| **Feed UX, thread rendering, compose UI** | **Social station** | Chronological presentation; no engagement algorithms |
| **Outbox transport & household list APIs** | **tier34** | `OutboxPublisher`; stores entries; does not verify signatures in v0 |
| **Signing keys & signature operations** | **Vault** | `Signature Provider` — Social requests sign; Vault never owns post content |
| **Unwanted federation fetch / scrape blocking** | **Ghost** | Network policy; explicit peer reach only |
| **Marketplace listing semantics** | **Marketplace station** (future) | `OutboxEntry` type `listing`; Social MAY link but does not own price/media schema |
| **Locker media blobs** | **Locker / tier34** | `mediaRefs` content-addressed; Social references hashes |
| **Video transcoding, manifests, P2P playback** | **Video station** | Social references via `mediaRefs` only — see §7; [D-035](./DECISIONS.md#d-035--social-and-video-remain-separate-station-architectural-specs) |
| **Full-text search over posts** | **Index** (if added) | Derived only — rebuildable from outbox; not canonical (D-025) |
| **Follow graph (v0)** | **Device prefs** | D-007 — household sync before friend federation |

**Federation path:** [D-007](./DECISIONS.md#d-007--follows-are-device-local-until-server-sync-ships) (device-local follows until household sync) and [D-011](./DECISIONS.md#d-011--federation-over-central-social-graph) (outbox federation, not central graph) remain binding. Social station SHALL NOT introduce a Sandbox Inc. social database.

---

## 6. Relationship to Marketplace

Marketplace listings are **not a separate database** — they are `OutboxEntry` records with `type: listing` on the seller's household node, per [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md).

| Aspect | Social | Marketplace |
|--------|--------|-------------|
| **Primary type** | `post`, `share` | `listing` |
| **Discovery** | Followed keys, household feed | Trusted-circle / federated catalog |
| **Media** | `mediaRefs` → locker | Same — product photos in locker |
| **Signing** | Vault-signed author | Vault-signed seller (`authorKeyId`) |

Cross-reference: [MARKETPLACE.md](./MARKETPLACE.md) — locker-native listings, federated discovery, no central warehouse. Social feed MAY surface `listing` entries from followed sellers; Marketplace station owns listing-specific UX (price, contact seller, escrow later in Vault).

**API overlap (v0):** `GET/POST /api/marketplace/listings` and `GET /api/social/outbox?type=listing` expose the same underlying outbox data in the reference implementation.

---

## 7. Station Separation & Video Interop

Social and Video are **distinct station specifications** — they SHALL NOT be merged into a single station, specification document, or implementation codebase ([D-035](./DECISIONS.md#d-035--social-and-video-remain-separate-station-architectural-specs)).

### What Social owns

* JSON/text threads, replies, and discussion payloads
* `OutboxEntry` posts (`type: post`, `share`, `message`)
* Chronological feed UX (`SyncFeed`, `RenderThread`)
* Thread trees and microblogging compose/presentation

### What Social does NOT own

* Video transcoding (FFmpeg or equivalent)
* Video byte storage beyond `mediaRefs` hash pointers
* P2P streaming, block swarms, or mesh playback transport
* Locker ingest of raw or transcoded video blocks
* CSAM hash matching or video-payload safety pipelines

### Capability Mesh interop

When a post includes video:

1. **Author publishes media** — Video station `PublishVideo()` commits a signed manifest and content-addressed blocks to the household locker.
2. **Social references only** — Social `PublishPost()` MAY attach `mediaRefs` (locker hashes) or universal content addresses from the Video manifest; Social stores text and thread metadata only.
3. **Feed rendering** — Social calls `RenderThread()` for discussion layout; embedded video tiles are **references**, not inline transcode or stream pipelines.
4. **Playback** — User-initiated playback invokes Video station `StreamPeer()` via the Capability Mesh. Social SHALL NOT implement P2P block transmission.

Cross-reference: [VIDEO-STATION.md](./VIDEO-STATION.md) §7 — mirrored separation boundary; shared chronological/anti-algorithm principles only.

### Founder rationale

* **Lightweight vs heavy compute** — Outbox relays and feed clients handle small signed JSON; transcoding and mesh streaming are CPU- and bandwidth-intensive and belong under Video station lifecycle.
* **Single domain per station** — [Composition Principle](./BUILT-IN-PLATFORM.md#1-the-binding-platform-principles) (BUILT-IN-PLATFORM §1.7): capabilities compose through mesh contracts, not a monolithic social+video mega-station.
* **Explicit ownership** — Forcing Social to own FFmpeg, locker video blocks, or P2P swarms violates Single Responsibility and ruins tier34 outbox relay efficiency.

---

## 8. Binding Invariants (engineering)

These extend §3 for implementation and engineering specs. They SHALL NOT be weakened without ADR.

| Invariant | Requirement |
|-----------|-------------|
| **Chronological purity** | Feed sort key is `createdAt` (or stable tie-breaker); no engagement score, no "For You" lane |
| **Cryptographic identity binding** | `PublishPost` SHALL obtain signatures from Vault `Signature Provider`; tier34 stores `signature` opaque — verification is client/station responsibility |
| **Explicit federation** | `SyncFeed` from non-household URLs requires user-configured peer list; Ghost policy MUST gate outbound fetch |
| **Transient caching** | Local feed cache is **derived state** — safe to delete; rebuild via `SyncFeed` from tier34 |
| **No engagement algorithms** | No likes-weighted ranking, no recommendation engine, no A/B timeline experiments |
| **No view tracking** | Stations and tier34 SHALL NOT record impression counts, read receipts (unless explicit per-thread E2E feature with user opt-in), or dwell time for ads |
| **Zero body logging on relay** | tier34 SHALL NOT persist post/DM plaintext in operational logs (aligned with BUILT-IN-TIER34 no-body-logging invariant) |
| **Local-first authoring** | Compose works offline; outbox queues until tier34 reachable |

---

## 9. Non-Goals

Explicitly **out of scope** for this specification:

| Non-goal | Notes |
|----------|-------|
| **ActivityPub clone requirement** | Federation MAY be inspired by outbox patterns; full Mastodon compatibility is not a v1 gate |
| **Global public timeline by default** | No planet-scale firehose; visibility is per-node and per-subscription |
| **Ad-supported social** | No ad slots, promoted posts, or engagement monetization |
| **Central Sandbox Inc. social graph** | D-011 — each household owns its outbox |
| **Algorithmic discovery feed** | Chronological + follows only |
| **Merged Social+Video station** | D-035 — separate specs and implementations; interop via Capability Mesh only |

---

## References

| Document | Role |
|----------|------|
| [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md) | `OutboxEntry` model, route inventory |
| [BUILT-IN-TIER34.md](./BUILT-IN-TIER34.md) | OutboxPublisher, household transport invariants |
| [BUILT-IN-VAULT.md](./BUILT-IN-VAULT.md) | Signature Provider, key material |
| [MARKETPLACE.md](./MARKETPLACE.md) | Listing type `listing`, federated commerce |
| [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) | Derived State, Explicit Ownership, Zero Telemetry |
| [DECISIONS.md](./DECISIONS.md) | D-007, D-011, D-033, D-035 |
| [engineering/social/](./engineering/social/) | Engineering layer (stub) |
| [VIDEO-STATION.md](./VIDEO-STATION.md) | Distinct Video station — §7 separation boundary; `mediaRefs` interop; `StreamPeer` playback (D-034, D-035) |

**See also:** [VIDEO-STATION.md](./VIDEO-STATION.md) — **never merge** with Social; video cross-posts use `OutboxEntry` + `mediaRefs` or signed manifests; Social calls `RenderThread()` only; playback invokes Video `StreamPeer()` via Capability Mesh ([D-035](./DECISIONS.md#d-035--social-and-video-remain-separate-station-architectural-specs)).

---

## Appendix A — Current Implementation Reality (Informative)

Honest gap table — reference code in `sovereign-music-console/tier34-server/` and `sandbox-os-core/shell/launcher/` as of this spec:

| Capability | Spec / target | v0 reality | Gap |
|------------|---------------|------------|-----|
| Local outbox CRUD | `PublishPost` → tier34 | `GET/POST /api/social/outbox` **shipped** | No dedicated Social station UI — launcher stub only |
| Local threads / DMs | E2E `message` entries | `GET /api/social/threads`, plaintext on disk | **Not E2E** — aspirational ciphertext in payload |
| Federation pull | `SyncFeed` from peer nodes | `POST /api/social/inbox/pull` returns **501** | Server-to-server pull not implemented |
| Vault-signed posts | §3 invariant #2 | `signature` field optional; verification **partial/TBD** | Signing pipeline not wired end-to-end |
| Chronological feed | §3 invariant #1 | Launcher lists outbox; no algorithmic sort | No first-party feed UX; ordering depends on client |
| Follow graph sync | D-007 household path | `followedArtists` device-local in Music | Social follows not on tier34 yet |
| Ghost-gated peers | §3 invariant #3 | Ghost overlay **not integrated** with outbox pull | Federation blocked until explicit peer + overlay policy |
| View tracking / engagement | Forbidden (§7) | tier34 does not implement analytics | **Aligned** — no product gap |
| Marketplace listings | `type: listing` | `GET/POST /api/marketplace/listings` **shipped** | Marketplace station UI not built |
| Index search over posts | Derived (optional) | Index service **not built** | N/A until Index ships |

**Source routes:** [MUSIC-CONSOLE-LINK.md](./MUSIC-CONSOLE-LINK.md), [PLATFORM-API.md](../sandbox-os-core/docs/PLATFORM-API.md), [audit/launcher-analysis.md](./audit/launcher-analysis.md).

---

## Revision History

| Version | Date | Summary |
| --- | --- | --- |
| 1.0.1 | 2026-07-23 | §7 Station Separation & Video Interop; D-035 cross-links; ownership matrix Video row; non-goal merged station |
| 1.0.0 | 2026-07-23 | Founder Active spec — sections 1–4; Constitutional Inheritance; ownership, marketplace, binding invariants; Appendix A gap table; D-033 amended |
| 0.1.0 | 2026-07-23 | Initial planning draft — superseded by v1.0.0 Active |
