# PLATFORM-TRUTH-SYNTHESIS.md

## Document Metadata

| Field | Value |
|-------|-------|
| **Type** | Audit / Synthesis |
| **Status** | Active |
| **Version** | 1.0.0 |
| **Date** | 2026-07-30 |
| **Method** | Full docs pass (100 markdown files under `docs/`) + `sandbox-os-core` code inspection + `sovereign-music-console` cross-check |
| **Scope** | Report only — does not amend constitutional specs or fix contradictions |

### Tree-1 SHALL vs Past-tense measurement

| Class | Meaning | Examples in this document |
|-------|---------|---------------------------|
| **Tree-1 SHALL** | Normative constitutional law from Platform Constitution, `BUILT-IN-*`, `*-SPEC`, and ADRs. Stays binding until superseded by ADR — not stale because code lags. | Vault is sole root of trust; Tide never Firefox/Chromium; tier34 SHALL NOT decrypt Vault blobs |
| **Past-tense measurement** | Empirical claim about what runs today, with implicit review date **2026-07-30** unless a source doc cites an older audit date. | `spread-host.mjs` exposes three CLI verbs; ISO package list has no `sandbox-browser` package |

---

## Section A — Complete Component Inventory

Sources: [BUILT-IN-PLATFORM.md](../BUILT-IN-PLATFORM.md) §3–§4, [DECISIONS.md](../DECISIONS.md), [diataxis.md](../diataxis.md), [documentation-manifest.md](./documentation-manifest.md), `sandbox-os-core/shell/stations/catalog.json`.

| Component | Type | Constitutional doc | Status | Implementation | Primary code location | ADR |
|-----------|------|-------------------|--------|----------------|----------------------|-----|
| **Tide** (Sandbox Browser) | Station | [BUILT-IN-TIDE.md](../BUILT-IN-TIDE.md) v1.0.0 | Ratified Active v1.0.0 | Partial — Conduit Tide route + `sandbox-browser` binary target; not bundled in ISO | `sandbox-conduit (1)` / Tide; `catalog.json` `id: browser` | D-017, D-044 |
| **Social** | Station | [SOCIAL-STATION.md](../SOCIAL-STATION.md) v1.0.1 | Active arch spec (no `BUILT-IN-SOCIAL`) | Partial — tier34 outbox routes; launcher HTML panel only | `tier34-server/routes/platform.ts`; `shell/launcher/app.js` | D-033, D-035 |
| **Mail** | Station | [BUILT-IN-MAIL.md](../BUILT-IN-MAIL.md) + [MAIL-STATION.md](../MAIL-STATION.md) v1.0.0 | Constitution wedge + Active arch spec | Not shipped — `catalog.json` stub; no `sandbox-mail` | `catalog.json` `id: mail` only | D-040 |
| **Media** (Sandbox Music) | Station | — (Music repo; linked via [MUSIC-CONSOLE-LINK.md](../MUSIC-CONSOLE-LINK.md)) | Shipped product; not a `BUILT-IN-*` constitution | Shipped — full player + tier34 | `sovereign-music-console/`; `catalog.json` `id: music` | D-002, D-003, D-004 |
| **Video** | Station | [VIDEO-STATION.md](../VIDEO-STATION.md) v1.0.1 | Active arch spec (no `BUILT-IN-VIDEO`) | Partial — `/api/videos` discover in tier34; no Video station UI | `tier34-server/index.ts` | D-034, D-035 |
| **Network UX** (Ghost product) | Station chrome | [BUILT-IN-VPN.md](../BUILT-IN-VPN.md) | Product doc (constitutional authority: Ghost) | Not shipped — launcher panel stub | `catalog.json` `id: vpn`; `app.js` panel | D-037 |
| **Docs** (Drive) | Station | [BUILT-IN-DOCS.md](../BUILT-IN-DOCS.md) | Architecture / product spec | Not shipped | — | D-016, D-032 |
| **Harvest** | Platform Service | [BUILT-IN-HARVEST.md](../BUILT-IN-HARVEST.md) v1.0.0 | Ratified Active v1.0.0 | Not shipped — engineering drafts only | `docs/engineering/harvest/` | D-045 |
| **Archive** | Platform Service | [BUILT-IN-ARCHIVE.md](../BUILT-IN-ARCHIVE.md) v1.0.0 | Ratified Active v1.0.0 | Not shipped — engineering drafts only | `docs/engineering/archive/` | D-046 |
| **Index** | Platform Foundation | [INDEX-SPEC.md](../INDEX-SPEC.md) v1.0.0 (+ legacy [BUILT-IN-INDEX.md](../BUILT-IN-INDEX.md) v0.2 draft) | Ratified Active v1.0.0 | Not shipped as platform Index; Meilisearch + `sandboxIndexer` are Media-scoped | `tier34-server/lib/meilisearchIndexer.ts`, `sandboxIndexer.ts` | D-041 |
| **Spread** | Platform Service | [BUILT-IN-SPREAD.md](../BUILT-IN-SPREAD.md) v1.0.0 | Ratified Active v1.0.0 (frozen) | Partial — PC→USB v0 CLI only | `sandbox-os-core/spread/host/spread-host.mjs` | D-030 |
| **Pass** | Station UX | [BUILT-IN-VAULT.md](../BUILT-IN-VAULT.md) §5 (over Vault) | Pass is UX; Vault is foundation v1.0.0 | Not shipped as OS Vault daemon; Music uses "Vault" settings label for server URL | `BUILT-IN-VAULT.md`; Music Settings "Vault" | D-036 |
| **Marketplace** | Station | [MARKETPLACE.md](../MARKETPLACE.md) | Product concept | Partial — tier34 listings API; launcher panel | `tier34-server` marketplace routes; `app.js` | D-012 |
| **Builder** | Station | — (Conduit repo per [CONDUIT-LINK.md](../CONDUIT-LINK.md)) | Shipped as separate product | Shipped — `sandbox-builder` / Conduit stations | `sandbox-conduit (1)`; `catalog.json` `id: builder` | D-013 |
| **Share** (launcher tile) | Station chrome | — (folded into Social outbox UX) | Not specified | Partial — launcher panel calling tier34 | `catalog.json` `id: share`; `app.js` | — |
| **Settings** (system) | Shell chrome | [SHELL-SPEC.md](../SHELL-SPEC.md) | Active foundation spec | Partial — opens tier34 `/health` | `catalog.json` `id: settings` | D-039 |
| **Steam / gaming** | Optional station | — | Not specified | Not shipped in OS core | — | — |
| **Vote** (governance) | Proposed station | — | Proposed / later | Not shipped | — | — |
| **Shell** | Platform Foundation | [SHELL-SPEC.md](../SHELL-SPEC.md) v1.0.0 | Ratified Active v1.0.0 | Partial — launcher-server + labwc scripts; no process isolation | `sandbox-os-core/shell/` | D-039 |
| **Vault** | Platform Foundation | [BUILT-IN-VAULT.md](../BUILT-IN-VAULT.md) v1.0.0 | Ratified Active v1.0.0 | Not shipped — specs + engineering stubs only | `docs/engineering/vault/` | D-036 |
| **tier34** (Sandbox Server) | Platform Foundation | [BUILT-IN-TIER34.md](../BUILT-IN-TIER34.md) v1.0.0 | Ratified Active v1.0.0 | Shipped — household server in Music repo | `sovereign-music-console/tier34-server/` :3001 | D-047 |
| **Conduit** (Local Reasoning) | Platform Foundation | [CONDUIT-SPEC.md](../CONDUIT-SPEC.md) v1.0.0 | Ratified Active v1.0.0 | Partial — inference code in Builder repo, not extracted | `sandbox-conduit (1)` inference paths | D-038 |
| **Ghost** (overlay) | Platform Foundation | [GHOST-SPEC.md](../GHOST-SPEC.md) v1.0.0 | Ratified Active v1.0.0 | Not shipped — docs + launcher stub | `docs/engineering/ghost/` | D-037 |
| **Capability Registry** | Platform Foundation | [BUILT-IN-CAPABILITY-REGISTRY.md](../BUILT-IN-CAPABILITY-REGISTRY.md) v1.0.0 | Ratified Active v1.0.0 | Not shipped | `docs/engineering/capability-registry/` | D-043 |
| **Canonical Storage** (Drive) | Owned by Docs station | [BUILT-IN-DOCS.md](../BUILT-IN-DOCS.md) | Architecture spec | Partial — Music locker blobs only | `tier34-server/lib/lockerPaths.ts`; Music locker | D-016 |
| **Design Layer** | Cross-cutting arch spec | [DESIGN-LAYER.md](../DESIGN-LAYER.md) v1.0.0 | Active architectural spec | Partial — static CSS tokens in shell | `shell/design/tokens.css` | D-031 |
| **Footprint** | Proposal | [BUILT-IN-FOOTPRINT.md](../BUILT-IN-FOOTPRINT.md) v0.1.0 | Proposal — no ADR | Not shipped | — | — |

**Component count:** **28** inventoried (22 named in Platform Constitution topology + Share, Settings, Design Layer, Footprint, Steam, Vote).

---

## Section B — Spec vs Reality

### B.1 What actually runs today (measurement baseline)

| Runtime | Port / path | Role | Evidence |
|---------|-------------|------|----------|
| **tier34-server** | `:3001` | Household server — locker, outbox, marketplace, device secrets, Meilisearch, sandboxIndexer | `sovereign-music-console/tier34-server/index.ts` |
| **launcher-server** | `:3002` | Shell home — static HTML/CSS/JS, catalog fetch, spawn via `launch.mjs` | `sandbox-os-core/shell/launcher-server.mjs` |
| **Station catalog** | `/stations/catalog.json` | Metadata for 11 launcher tiles | `shell/stations/catalog.json` |
| **Spread Host CLI** | CLI | `list`, `check`, `prepare-usb` only | `spread/host/spread-host.mjs` |
| **Health probe** | script | tier34 connectivity check | `server/health-check.mjs` |
| **ISO image** | `image/out/` | sway + Node launcher; **no Tide package in chroot list** | `image/package-lists/sandbox.list.chroot` |
| **Music app** | `:3002` dev / Tauri | Most complete station. "Shipped" here means **builds run on device** (web, Tauri Windows/Linux, Android/Capacitor) — **not** publicly released: no tag, no release artifact, no store or F-Droid listing | `sovereign-music-console/src/sandboxLayer3.tsx` |
| **Builder / Tide dev** | `:5174` / `:5175` | Conduit dev servers | `catalog.json` `devUrl` fields |

**Boot model (measured):** compositor + `launcher-server.mjs` + async tier34 `/health` probe. Stations with `kind: spawn` invoke `launch.mjs`; `kind: panel` render inline HTML in `app.js` (Social, Messages, Marketplace, Network, Share).

### B.2 Appendix A v0 gap tables — synthesized

| Component | Key Appendix A rows (paraphrased) | Measured reality |
|-----------|-----------------------------------|------------------|
| **Tide** | Zero boot telemetry unverified; workspace dashboard partial; Vault autofill not wired; no Registry mesh | Browser binary not in ISO packages; dev via Conduit `:5175`; autostart expects `/opt/sandbox/stations/browser/sandbox-browser` |
| **Shell** | Station isolation **not implemented** — HTML panels not separate processes; `ApplyDesign` / `LockSession` not built | Confirmed: `app.js` inline panels; `launch.mjs` for spawn kinds only |
| **Vault** | No Vault daemon shipped; Pass tile not wired | Music "Settings → Vault" is server URL / storage UX, not `BUILT-IN-VAULT` crypto foundation |
| **tier34** | Music-repo reference; federation 501; DM plaintext; Vault blob sync planned | `device-secrets.json` plaintext JSON on disk; outbox/threads live |
| **Index** | No platform `QueryIndex`; Meilisearch is Media locker only | `meilisearchIndexer.ts` + UI "SANDBOX INDEXER" ≠ INDEX-SPEC |
| **Harvest / Archive** | Engineering drafts only; no Scraper API runtime | Specified only |
| **Spread** | Five capability contracts; v0 maps partially to USB write | Only USB imaging — no `ValidateTarget`/`BackupTarget`/`RestoreTarget`/`RollbackTarget` |
| **Ghost** | No `sandbox-networkd`; launcher VPN stub | Specified only |
| **Conduit** | Inference in Builder repo; mesh contracts not wired | Builder ships; Platform Foundation runtime not extracted |
| **Capability Registry** | No runtime; ad-hoc HTTP/IPC | `catalog.json` hard-coded ports |
| **Mail** | No `sandbox-mail`; no E2E | `catalog.json` stub only |
| **Social** | Outbox API shipped; DMs plaintext; no Vault signing pipeline | Launcher panels call tier34 |
| **Video** | No station UI; `/api/videos` discover only | Music-tier34 routes |
| **Mail vs Social** | Plaintext tier34 threads ≠ Mail E2E model | Both coexist in tier34 today |

### B.3 Specified only (no reference implementation in audited repos)

Harvest, Archive, platform Index (`QueryIndex`), Vault daemon, Ghost tunnel, Capability Registry runtime, Mail client, Docs station, Design Manifest loader (`ApplyDesign`), Spread migration/rollback capabilities, Video station UI, CSAM pipeline, P2P video mesh, tier34 mail module, Vault opaque blob sync route, federation inbox pull (returns 501), OS-level Pass station, Footprint compression images.

**Partial exceptions:** tier34 platform routes, Spread USB write, Shell launcher, Music/Builder apps, Meilisearch/sandboxIndexer (Media-scoped), taste signing (Music-local keys).

---

## Section C — Contradictions Register

Severity: **Critical** = breaks constitutional invariant or misleads security posture; **High** = doc-doc or major spec-code gap; **Medium** = version/metadata drift; **Low** = stale informative text.

| ID | Severity | Type | Source A | Source B | Nature of conflict | Tree-1 or Measurement? | Notes |
|----|----------|------|----------|----------|-------------------|------------------------|-------|
| C-001 | Medium | doc-doc | [BUILT-IN-PLATFORM.md](../BUILT-IN-PLATFORM.md) §3 — Social v1.0.0 | [SOCIAL-STATION.md](../SOCIAL-STATION.md) metadata v1.0.1 | Version mismatch in inventory table vs spec file | Measurement (manifest drift) | D-033 cites v1.0.0; file bumped to 1.0.1 |
| C-002 | Medium | doc-doc | [BUILT-IN-PLATFORM.md](../BUILT-IN-PLATFORM.md) §3 — Video v1.0.0 | [VIDEO-STATION.md](../VIDEO-STATION.md) v1.0.1 | Same pattern as Social | Measurement | D-034 cites v1.0.0 |
| C-003 | High | doc-doc | [documentation-manifest.md](./documentation-manifest.md) — Vault v0.2.0 | [BUILT-IN-VAULT.md](../BUILT-IN-VAULT.md) v1.0.0 Active | Manifest not updated after D-036 reclassification | Measurement | Manifest dated 2026-07-20 |
| C-004 | High | doc-doc | [DECISIONS.md](../DECISIONS.md) D-024 table — Index → BUILT-IN-INDEX.md | [INDEX-SPEC.md](../INDEX-SPEC.md) + D-041 | ADR still points legacy doc as constitutional spec | Tree-1 (D-041 supersedes for Index authority) | D-024 not amended for INDEX-SPEC |
| C-005 | High | doc-doc | [BUILT-IN-INDEX.md](../BUILT-IN-INDEX.md) Type: Platform Service draft | [INDEX-SPEC.md](../INDEX-SPEC.md) Type: Platform Foundation Active | Dual Index specs with conflicting type/status | Tree-1 (INDEX-SPEC wins per D-041) | Legacy banner present but type still Service |
| C-006 | Critical | doc-code | [BUILT-IN-VAULT.md](../BUILT-IN-VAULT.md) §7 invariant 3 — Vault sole root of trust | `sovereign-music-console/src/tasteSigning.ts` — local Ed25519 JWK in prefs | Music generates/stores signing keys outside Vault | Tree-1 SHALL vs Measurement | `tasteManifest.ts` signs without Vault `SignPayload` |
| C-007 | Critical | doc-code | [BUILT-IN-VAULT.md](../BUILT-IN-VAULT.md) §7 — zero plaintext transmission | `tier34-server/lib/deviceSecrets.ts` — "Plain JSON in locker storage" | Device API keys stored readable on server disk | Tree-1 SHALL vs Measurement | Conflicts with DeviceSecretsBroker + zero-knowledge framing |
| C-008 | Critical | doc-code | [BUILT-IN-TIER34.md](../BUILT-IN-TIER34.md) — zero-knowledge Vault transport | `deviceSecrets.ts` + `/api/device/secrets` | tier34 holds decryptable secrets, not opaque Vault blobs | Tree-1 SHALL vs Measurement | BUILT-IN-TIER34 §7 non-goals admits DeviceSecretsBroker "distinct" — tension unresolved |
| C-009 | High | doc-code | [INDEX-SPEC.md](../INDEX-SPEC.md) — platform derived search foundation | `tier34-server/lib/sandboxIndexer.ts` — "Sandbox Indexer — built-in Prowlarr-lite" | Name/capability collision; Media acquire indexer ≠ platform Index | Tree-1 vs Measurement | UI string "SANDBOX INDEXER (BUILT-IN)" amplifies confusion |
| C-010 | High | doc-code | [INDEX-SPEC.md](../INDEX-SPEC.md) Appendix A — Meilisearch locker-only | Product UI — "Locker search (Meilisearch)" + INDEX-SPEC naming | Users may infer platform Index shipped | Measurement | Engineering boundary documented but UX blurs it |
| C-011 | Critical | doc-code | [SHELL-SPEC.md](../SHELL-SPEC.md) §2 — strict station isolation (separate processes) | `shell/launcher/app.js` — `kind: panel` inline HTML | Social/Messages/Marketplace/Network run inside launcher DOM | Tree-1 SHALL vs Measurement | SHELL-SPEC Appendix A acknowledges gap |
| C-012 | High | doc-code | [MAIL-STATION.md](../MAIL-STATION.md) — E2E SHALL; Vault owns keys | `tier34-server` — plaintext `GET /api/social/threads` | Household DMs stored plaintext while Mail spec forbids conflation | Tree-1 target vs Measurement | MAIL-STATION Appendix A flags explicitly |
| C-013 | High | doc-code | [SOCIAL-STATION.md](../SOCIAL-STATION.md) §7 — Vault-signed posts | tier34 outbox — optional `signature`; verification partial | Signing pipeline not end-to-end | Tree-1 vs Measurement | Taste keys compound C-006 |
| C-014 | High | doc-code | [BUILT-IN-SPREAD.md](../BUILT-IN-SPREAD.md) §5 — ValidateTarget, BackupTarget, ProvisionTarget, RestoreTarget, RollbackTarget | `spread-host.mjs` — `list`, `check`, `prepare-usb` | Five contracts vs three CLI commands (USB imaging only) | Tree-1 vs Measurement | [deployment-analysis.md](./deployment-analysis.md) Pass 2 confirms |
| C-015 | High | doc-code | [BUILT-IN-PLATFORM.md](../BUILT-IN-PLATFORM.md) + D-017 — ISO includes Tide; never Firefox/Chromium | `image/package-lists/sandbox.list.chroot` — no browser package | ISO builds without Tide binary dependency | Tree-1 SHALL vs Measurement | Autostart warns "Incomplete image" if binary missing |
| C-016 | High | doc-code | D-017 / current `autostart` — never Firefox/Chromium | `image/live-build-work/.../sandbox.list.chroot` — includes `chromium` | Stale live-build chroot artifact contradicts D-017 | Measurement | Source tree updated; build workdir stale |
| C-017 | High | doc-code | D-017 / `install-labwc.sh` — no Chromium | `image/live-build-work/.../install-labwc.sh` — installs chromium | Stale hook installs forbidden browser | Measurement | Same workdir staleness class as C-016 |
| C-018 | Medium | doc-doc | [INFRASTRUCTURE-MARKET-CONTEXT.md](../INFRASTRUCTURE-MARKET-CONTEXT.md) — KYC/AML pools, tokenized RWAs, DeFi | [VISION.md](../VISION.md) — sovereign keys, invert surveillance incentives | Market-context doc uses enterprise/regulated DeFi framing vs anti-platform VISION | Tree-1 N/A (informative vs vision) | D-042 subordinates market doc to constitution — tone still diverges |
| C-019 | High | doc-doc | [CONDUIT-SPEC.md](../CONDUIT-SPEC.md) — Conduit Platform Foundation | [CONDUIT-LINK.md](../CONDUIT-LINK.md) + D-013 — `sandbox-conduit` = Builder station | Same name; different component types | Tree-1 (D-038/D-013 clarify) vs Measurement | Path `sandbox-conduit` not found; docs reference `sandbox-conduit (1)` |
| C-020 | Medium | doc-code | [CONDUIT-SPEC.md](../CONDUIT-SPEC.md) Appendix A — extract Conduit runtime from Builder | Inference still in Builder repo | Foundation not extracted | Measurement | Expected per gap table |
| C-021 | Critical | doc-code | [BUILT-IN-CAPABILITY-REGISTRY.md](../BUILT-IN-CAPABILITY-REGISTRY.md) — RegisterCapability/ResolveCapability required | `catalog.json` + hard-coded ports | No registry; ad-hoc discovery | Tree-1 SHALL vs Measurement | Appendix A documents gap |
| C-022 | High | doc-code | [GHOST-SPEC.md](../GHOST-SPEC.md) — EstablishTunnel, RoutePacket | `catalog.json` `id: vpn` — WireGuard overlay stub | No `sandbox-networkd` | Tree-1 vs Measurement | BUILT-IN-VPN product phases ahead of code |
| C-023 | Medium | doc-doc | [diataxis.md](../diataxis.md) — Vault v1.0.0 Active | [documentation-manifest.md](./documentation-manifest.md) — Vault v0.2.0 | Diátaxis updated; manifest stale | Measurement | Inventory pass not re-run after D-036 |
| C-024 | Medium | doc-doc | [DECISIONS.md](../DECISIONS.md) D-029 text — BUILT-IN-TIER34 v0.1.0 | [BUILT-IN-TIER34.md](../BUILT-IN-TIER34.md) v1.0.0 Active | ADR body not updated after D-047 | Measurement | Change log lists D-047 |
| C-025 | High | doc-code | [BUILT-IN-MAIL.md](../BUILT-IN-MAIL.md) — v0 capable IMAP client | [MAIL-STATION.md](../MAIL-STATION.md) Appendix A — not shipped | Constitution claims phased IMAP; no client exists | Measurement | catalog stub contradicts both |
| C-026 | Medium | doc-code | `catalog.json` `id: mail` — `sandbox-mail` binary paths | No `sandbox-mail` in repos | Catalog asserts future binary as if present | Measurement | |
| C-027 | High | doc-code | [MUSIC-CONSOLE-LINK.md](../MUSIC-CONSOLE-LINK.md) — identity in Music (`tasteSigning`) | [BUILT-IN-VAULT.md](../BUILT-IN-VAULT.md) — extract `sandbox-identity` later | Doc acknowledges split but Vault constitution already binding | Tree-1 vs Measurement | Extraction criteria "two stations" not met |
| C-028 | Low | doc-code | `sovereign-music-console/docs/CONSOLIDATED-REVIEWS.md` — `project.godot`, `project.test.godot`, `project.release.godot` key paths | Glob search — **no `.godot` files** in music repo (2026-07-30) | Doc references Godot dual-project architecture not present in tree | Measurement | User reports fix today — docs may still describe friction |
| C-029 | Medium | doc-doc | [BUILT-IN-PLATFORM.md](../BUILT-IN-PLATFORM.md) §3 — Media "Music repo" only | [STATIONS-ARCHITECTURE.md](../../sandbox-os-core/docs/STATIONS-ARCHITECTURE.md) — Music owns tier34 in-process | OS doc implies server separation; Music embeds server | Measurement | Extraction doc exists |
| C-030 | High | doc-code | [BUILT-IN-TIDE.md](../BUILT-IN-TIDE.md) — complete image requires Tide at `/opt/sandbox/...` | ISO build does not package `sandbox-browser` | Constitutional completeness vs build output | Tree-1 SHALL vs Measurement | README states ~493MB ISO without Tide |
| C-031 | Medium | doc-doc | [PHASES.md](../PHASES.md) / [CHRONICLE.md](../CHRONICLE.md) velocity labels | Multiple `BUILT-IN-*` v1.0.0 Active specs | Roadmap phase language may predate constitutional ratification wave | Measurement | Phase ≠ semver status |
| C-032 | High | doc-code | [SOCIAL-STATION.md](../SOCIAL-STATION.md) — no engagement algorithms | Music app — taste feedback, discover shelves | Media station uses taste scoring; distinct from Social but naming overlap ("Feed") | Measurement | Station boundary OK; UX naming collision |
| C-033 | Medium | doc-code | [DECISIONS.md](../DECISIONS.md) D-003 — Conduit Feed/locker sync UI not wired | Builder + Music both clients | Still true per CONDUIT-SPEC Appendix A | Measurement | |
| C-034 | Low | doc-doc | [README.md](../README.md) sibling path `sandbox-conduit (1)` | `C:\Users\RH\Downloads\sandbox-conduit` — **path does not exist** | Workspace path drift | Measurement | |
| C-035 | Medium | doc-doc | [BUILT-IN-FOOTPRINT.md](../BUILT-IN-FOOTPRINT.md) v0.1.0 Proposal | [BUILT-IN-PLATFORM.md](../BUILT-IN-PLATFORM.md) foundations list | Footprint not in Platform §4 inventory | Tree-1 N/A | Proposal correctly marked |
| C-036 | High | doc-code | [VIDEO-STATION.md](../VIDEO-STATION.md) — CSAM hash matching binding SHALL | No `engineering/video/csam-hash-policy.md` | Constitutional obligation without engineering artifact | Tree-1 SHALL vs Measurement | Engineering stub only |
| C-037 | Medium | doc-code | [DESIGN-LAYER.md](../DESIGN-LAYER.md) — manifests via tier34 locker | Shell uses static `tokens.css` | ApplyDesign not implemented | Tree-1 vs Measurement | SHELL-SPEC Appendix A |
| C-038 | Medium | doc-code | `catalog.json` `music.devUrl` → `http://localhost:3002` | launcher-server also `:3002` | Port collision in dev — Music devUrl should not be launcher port | Measurement | Dev ergonomics bug |
| C-039 | High | doc-code | [BUILT-IN-TIER34.md](../BUILT-IN-TIER34.md) — no body logging | Operational reality depends on server logging config | Invariant not verified in code audit | Tree-1 vs Measurement | Needs tier34 log audit |
| C-040 | Medium | doc-doc | [DECISIONS.md](../DECISIONS.md) D-033 — "v1.0.0 Active" | SOCIAL-STATION v1.0.1 | ADR version string lags spec patch | Measurement | |

**Contradiction count:** **40** registered (C-001 … C-040).

### Pre-seeded items — verification

| Seed | Verdict |
|------|---------|
| `project.release.godot` / `project.test.godot` | **C-028** — referenced in `CONSOLIDATED-REVIEWS.md`; files absent from music repo on 2026-07-30 (user fix not reflected in sandbox-os docs) |
| Music root of trust vs Vault invariant 3 | **C-006, C-027** — confirmed via `tasteSigning.ts` |
| INFRASTRUCTURE-MARKET-CONTEXT vs VISION | **C-018** — confirmed tone/scope divergence |
| INDEX-SPEC vs sandboxIndexer | **C-009, C-010** — confirmed |
| BUILT-IN-INDEX vs INDEX-SPEC versions | **C-004, C-005** — confirmed |
| documentation-manifest Vault versions | **C-003, C-023** — confirmed |
| diataxis version drift | **C-023** — partial; diataxis mostly current |
| Social/Video v1.0.0 vs v1.0.1 | **C-001, C-002, C-040** — confirmed |
| Mail E2E vs plaintext outbox | **C-012** — confirmed |
| tier34 zero-knowledge vs device-secrets plaintext | **C-007, C-008** — confirmed |
| Shell isolation vs launcher panels | **C-011** — confirmed |
| Spread v1.0.0 vs spread-host.mjs | **C-014** — confirmed |
| Conduit foundation vs Builder repo | **C-019, C-020** — confirmed |
| Tide in ISO vs image build | **C-015, C-030** — confirmed |
| D-017 Firefox removal vs remnants | **C-016, C-017** — stale live-build-work only |
| Capability Registry vs no runtime | **C-021** — confirmed |

---

## Section D — Measurement Expiry Register

Past-tense claims that will go stale. **Review trigger** = event that should force re-audit.

| ID | Claim | Source | Review trigger |
|----|-------|--------|----------------|
| M-001 | `sandbox-os` docs repo has **no application runtime** (scripts only) | documentation-manifest.md | Any app code landing in sandbox-os |
| M-002 | ISO size **~493MB** | sandbox-os-core README | Rebuild ISO after package list change |
| M-003 | `catalog.json` updated **2026-07-12** | catalog.json | Any launcher station add/remove |
| M-004 | tier34 on port **3001**, launcher **3002** | STATIONS-ARCHITECTURE, launcher-server | Port or catalog change |
| M-005 | **No dedicated Registry runtime** | BUILT-IN-CAPABILITY-REGISTRY Appendix A | `sandbox-capability-registry` service appears |
| M-006 | **No platform Index** shipped | INDEX-SPEC Appendix A | `sandbox-index` or QueryIndex wire-up |
| M-007 | Meilisearch = **Media locker only** | INDEX-SPEC, tier34 | Platform Index ingests Harvest/Archive |
| M-008 | Spread Host = **three commands** | deployment-analysis.md | spread-host.mjs command surface change |
| M-009 | Federation pull returns **501** | BUILT-IN-TIER34 Appendix A, MUSIC-CONSOLE-LINK | `/api/social/inbox/pull` implementation |
| M-010 | **Plaintext** social threads on tier34 | SOCIAL-STATION Appendix A | E2E message envelopes shipped |
| M-011 | `device-secrets.json` **plaintext JSON** | deviceSecrets.ts | Vault-wrapped secrets or E2EE blob |
| M-012 | Taste keys in **browser prefs** (`tasteSigning.ts`) | tasteSigning.ts | Vault SignPayload integration |
| M-013 | **firefox-esr/chromium removed** from package list | STATIONS-ARCHITECTURE | image/package-lists edit |
| M-014 | live-build-work contains **stale chromium** hooks | sandbox-os-core grep | Clean rebuild after hook purge |
| M-015 | Music `sandboxLayer3.tsx` **~9,659 lines** | CONSOLIDATED-REVIEWS.md | Major refactor or split |
| M-016 | Vitest **224 files / 1,545 tests** at commit `2925782` | CONSOLIDATED-REVIEWS.md | CI baseline change |
| M-017 | **Pass 1 inventory date 2026-07-20** | documentation-manifest.md | Any D-036–D-047 doc addition |
| M-018 | **Pass 2 audit dates 2026-07-21** | audit/*-analysis.md | Launcher or spread code change |
| M-019 | sovereign-music-console **~120k+ LOC** (D-002) | DECISIONS.md | Repo scale order-of-magnitude shift |
| M-020 | Conduit **~608 TS/TSX files** (D-013) | DECISIONS.md | Builder repo restructure |
| M-021 | **No `.godot` files** in music repo | This synthesis glob | Game subtree added |
| M-022 | PHASES.md **velocity-recalibrated** roadmap | PHASES.md | Phase completion claims |
| M-023 | **Music freeze/CI** prerequisite for Docs | BUILT-IN-DOCS, D-032 | Music CI freeze declared |
| M-024 | tier34 extraction **criteria not met** | TIER34-EXTRACTION.md | Second station depends on shared server |
| M-025 | CHRONICLE **Last updated** lines per session | CHRONICLE.md | Each constitutional ratification |
| M-026 | BUILT-IN-FOOTPRINT **nothing implemented** | BUILT-IN-FOOTPRINT.md | Footprint ADR or prototype |
| M-027 | Ghost **docs-only** — no binary | GHOST-SPEC Appendix A | sandbox-networkd shipped |
| M-028 | Mail station **architecture only** | BUILT-IN-MAIL header | sandbox-mail binary exists |
| M-029 | `sandbox-conduit` path **`(1)` suffix** on Windows | DECISIONS D-002, CONDUIT-LINK | Repo rename or symlink |
| M-030 | Documentation manifest lists **~100 docs** | documentation-manifest.md | New engineering spec dirs |

---

## Section E — Recommended Reading Order

For founders and engineers validating **what is law vs what runs**.

### Track 1 — Constitutional law (Tree-1, read in order)

1. [VISION.md](../VISION.md) — why (non-normative but orients tradeoffs)
2. [BUILT-IN-PLATFORM.md](../BUILT-IN-PLATFORM.md) — Platform Constitution v1.0.0
3. [DECISIONS.md](../DECISIONS.md) — immutable ADRs D-001–D-047
4. [COMPONENT-CONSTITUTION-TEMPLATE.md](../COMPONENT-CONSTITUTION-TEMPLATE.md) — how `BUILT-IN-*` specs are structured
5. Component constitutions for the area under review:
   - Stations: BUILT-IN-TIDE, BUILT-IN-MAIL, BUILT-IN-DOCS
   - Arch specs: SOCIAL-STATION, VIDEO-STATION, MAIL-STATION
   - Services: BUILT-IN-HARVEST, BUILT-IN-ARCHIVE, BUILT-IN-SPREAD
   - Foundations: BUILT-IN-VAULT, BUILT-IN-TIER34, INDEX-SPEC, GHOST-SPEC, CONDUIT-SPEC, SHELL-SPEC, BUILT-IN-CAPABILITY-REGISTRY
6. [DESIGN-LAYER.md](../DESIGN-LAYER.md) — presentation cross-cutting rules

### Track 2 — Empirical truth (measurement, read after Track 1)

1. **This document** — Section B–C
2. [MUSIC-CONSOLE-LINK.md](../MUSIC-CONSOLE-LINK.md) — what tier34 actually exposes
3. `sandbox-os-core/docs/STATIONS-ARCHITECTURE.md` — launcher + spawn model
4. `sandbox-os-core/shell/stations/catalog.json` — station truth table
5. `sandbox-os-core/spread/host/spread-host.mjs` — Spread v0 surface
6. [audit/launcher-analysis.md](./launcher-analysis.md) + [audit/deployment-analysis.md](./deployment-analysis.md) — Pass 2 code audits
7. `sovereign-music-console/tier34-server/index.ts` + `lib/deviceSecrets.ts` — server reality
8. `sovereign-music-console/src/tasteSigning.ts` — identity divergence from Vault

### Track 3 — Navigation & drift detection

1. [TIER34-INDEX.md](../TIER34-INDEX.md) — cross-repo tier34 map
2. [CONDUIT-LINK.md](../CONDUIT-LINK.md) — Builder vs Conduit Foundation naming
3. [diataxis.md](../diataxis.md) — doc quadrant map (prefer over documentation-manifest for versions)
4. [CHRONICLE.md](../CHRONICLE.md) — design session history (informative)
5. [INFRASTRUCTURE-MARKET-CONTEXT.md](../INFRASTRUCTURE-MARKET-CONTEXT.md) — **last**; external market alignment only (D-042)

### Decision rule

When Track 1 and Track 2 conflict: **Tree-1 states target architecture**; **Track 2 states delivery debt**. Resolve delivery debt via ADR + engineering specs — do not silently edit constitutional SHALL language to match v0 code.

---

## Revision History

| Version | Date | Summary |
|---------|------|---------|
| 1.0.0 | 2026-07-30 | Initial platform truth synthesis — 28 components, 40 contradictions, measurement register |
