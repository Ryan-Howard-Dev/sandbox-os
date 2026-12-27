# Diátaxis map — Sandbox OS docs

This repository’s documentation is organized roughly along [Diátaxis](https://diataxis.fr/) quadrants. Mapping is imperfect (the suite grew as design notes); this file is the intentional index for readers and contributors.

## Tutorials (learning-oriented)

| Doc | Notes |
|-----|--------|
| [GETTING-STARTED.md](./GETTING-STARTED.md) | On-ramp for builders |
| [WSL-DEV-SETUP.md](./WSL-DEV-SETUP.md) | Windows + WSL bench for tier34 |

## How-to guides (task-oriented)

| Doc | Notes |
|-----|--------|
| [WSL-DEV-SETUP.md](./WSL-DEV-SETUP.md) | Start / status tier34 from Windows |
| [scripts/wsl/](../scripts/wsl/) | Operator scripts (`tier34-status`, `start-tier34-and-wait`, …) |
| [INSTALL-AND-ADOPTION.md](./INSTALL-AND-ADOPTION.md) | Spread / Hydra adoption tasks (product) |
| [FIRE-TABLET.md](./FIRE-TABLET.md) | Sideload path on Fire OS |

## Reference (information-oriented)

| Doc | Notes |
|-----|--------|
| [DECISIONS.md](./DECISIONS.md) | Immutable architecture choices (ADR-style) |
| [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) | Sandbox OS Platform Constitution v1 — 14 Binding Platform Principles, governance hierarchy (D-027), constitutional semver policy (D-028) |
| COMPONENT-CONSTITUTION-TEMPLATE.md (indexed source unavailable) | Canonical 11-section structure for component constitutional specs (Station, Platform Service, Platform Foundation); Document Metadata versioning policy (D-028) |
| STATION-CONSTITUTION-TEMPLATE.md (indexed source unavailable) | Superseded — redirects to component template (D-026) |
| [engineering/README.md](./engineering/README.md) | Engineering layer index — APIs, schemas, state machines (below constitutions, above reference code) |
| [engineering/ENGINEERING-SPEC-TEMPLATE.md](./engineering/ENGINEERING-SPEC-TEMPLATE.md) | Canonical structure for engineering specifications |
| [engineering/tide/](./engineering/tide/) | Tide engineering specs (IPC, dashboard, privacy, webview adapter, …) |
| [engineering/vault/](./engineering/vault/) | Vault engineering specs (crypto, IPC, database, unlock lifecycle, sync blob) |
| [engineering/harvest/](./engineering/harvest/) | Harvest engineering specs (extraction pipeline, pluggable extractors, scraper API, modes, export routing, automation, legal policy) |
| [engineering/archive/](./engineering/archive/) | Archive engineering specs (snapshot format, offline replay) |
| [engineering/index/](./engineering/index/) | Index engineering specs (search API — draft) |
| [engineering/tier34/](./engineering/tier34/) | tier34 engineering specs (stub — sync transport, platform API wire detail) |
| [engineering/docs/](./engineering/docs/) | Docs engineering specs (stub — document-schema, spreadsheet-formula-sandbox, sync-delta-format) |
| [engineering/social/](./engineering/social/) | Social engineering specs (stub — outbox-entry-schema, feed-sync-delta, thread-rendering) |
| [engineering/mail/](./engineering/mail/) | Mail engineering specs (stub — e2e-envelope-format, mailbox-sync, thread-model) |
| [engineering/ghost/](./engineering/ghost/) | Ghost engineering specs (stub — tunnel-protocol, policy-engine, telemetry-blocklist) |
| [engineering/shell/](./engineering/shell/) | Shell engineering specs (stub — station isolation, LaunchStation, ApplyDesign, LockSession) |
| [GHOST-SPEC.md](./GHOST-SPEC.md) | Ghost — sovereign overlay Platform Foundation v1.0.0 Active (D-037) |
| [engineering/conduit/](./engineering/conduit/) | Conduit engineering specs (stub — inference runtime, model manifest, resource limits, embedding format) |
| [engineering/capability-registry/](./engineering/capability-registry/) | Capability Registry engineering specs (stub — uri-schema, registration-wire-format, semver-negotiation, json-schema-catalog; D-043) |
| BUILT-IN-CAPABILITY-REGISTRY.md (indexed source unavailable) | Capability Registry — Global Capability Registry Platform Foundation v1.0.0 Active (D-043) |
| CONDUIT-SPEC.md (indexed source unavailable) | Conduit — Local Reasoning & AI Engine Platform Foundation v1.0.0 Active (D-038) |
| SHELL-SPEC.md (indexed source unavailable) | Shell — Unified UI Runtime & Window Manager Platform Foundation v1.0.0 Active (D-039) |
| [TIER34-INDEX.md](./TIER34-INDEX.md) | Cross-repo navigation hub for Sandbox Server / tier34 |
| [INFRASTRUCTURE-MARKET-CONTEXT.md](./INFRASTRUCTURE-MARKET-CONTEXT.md) | Decentralized systems & enterprise alignment — DePIN, DeFi, L1/L2, regulatory drivers (D-042) |
| [GLOSSARY.md](./GLOSSARY.md) | Shared terms |
| [PHASES.md](./PHASES.md) | Roadmap phases |
| [audit/documentation-manifest.md](./audit/documentation-manifest.md) | Inventory of all docs |
| [audit/*-invariants.md](./audit/) | Subsystem invariants tables |

## Explanation (understanding-oriented)

| Doc | Notes |
|-----|--------|
| [VISION.md](./VISION.md) | Why Sandbox OS |
| [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) | Sandbox OS Platform Constitution v1 — 14 Binding Platform Principles, architectural stack, topology, foundations |
| [BUILT-IN-TIDE.md](./BUILT-IN-TIDE.md) | THE TIDE browser — constitutional spec v1.0.0 Active (D-044); four binding invariants; Harvest/Archive/INDEX-SPEC boundaries; Conduit AI path |
| [BUILT-IN-DOCS.md](./BUILT-IN-DOCS.md) | Docs/Sheets station constitution — conflict copies, Vault secrets, formats |
| [DOCS-AND-SHEETS.md](./DOCS-AND-SHEETS.md) | Docs+Sheets planning architecture — capability contracts, ownership matrix, phased roadmap (D-032; post-Music freeze) |
| [BUILT-IN-MAIL.md](./BUILT-IN-MAIL.md) | Mail station constitution / product wedge — IMAP/SMTP client, optional tier34 mail module |
| [MAIL-STATION.md](./MAIL-STATION.md) | Mail station architectural spec v1.0.0 Active — async E2E messaging, local-first queue, zero metadata leakage; §6 Social separation (D-040) |
| [BUILT-IN-VPN.md](./BUILT-IN-VPN.md) | Network / Ghost product doc — Settings UX, phases (constitutional authority: [GHOST-SPEC.md](./GHOST-SPEC.md)) |
| [GHOST-SPEC.md](./GHOST-SPEC.md) | Ghost — sovereign overlay Platform Foundation v1.0.0 Active (D-037); default-deny ingress, E2E PQ-ready, zero-telemetry routing |
| [BUILT-IN-VAULT.md](./BUILT-IN-VAULT.md) | Vault / Pass — Platform Foundation v1.0.0 Active (D-036); cryptographic identity & trust; Pass tile is station UX |
| [BUILT-IN-HARVEST.md](./BUILT-IN-HARVEST.md) | Harvest — sovereign web extraction Platform Service v1.0.0 Active (D-045); pipeline, Sandbox Scraper API, Tide boundary |
| [BUILT-IN-ARCHIVE.md](./BUILT-IN-ARCHIVE.md) | Archive — offline preservation Platform Service v1.0.0 Active (D-046); private Internet Archive; Replay Fidelity invariant |
| [INDEX-SPEC.md](./INDEX-SPEC.md) | Index — Derived Knowledge Graph & Search Platform Foundation v1.0.0 Active (D-041); `QueryIndex`/`RebuildIndex`/`IngestMetadata`; Conduit `EmbedText` vectors |
| BUILT-IN-CAPABILITY-REGISTRY.md (indexed source unavailable) | Capability Registry — Global Capability Registry Platform Foundation v1.0.0 Active (D-043); RegisterCapability/ResolveCapability/VerifyCapability/RevokeCapability; Vault trust anchor; fail-closed validation |
| [engineering/capability-registry/](./engineering/capability-registry/) | Capability Registry engineering specs (stub — uri-schema, registration-wire-format, semver-negotiation, json-schema-catalog) |
| [BUILT-IN-INDEX.md](./BUILT-IN-INDEX.md) | Index — legacy constitutional draft v0.2 (superseded as primary Active spec by INDEX-SPEC; retained with pointer banner) |
| [BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) | Spread — adoption/deployment Platform Service v1.0.0 (Hydra model, 8 binding invariants, capability contracts) |
| [BUILT-IN-FOOTPRINT.md](./BUILT-IN-FOOTPRINT.md) | Footprint — on-disk residency **Proposal** v0.1.0 (**nothing implemented, no ADR**); one read-only compressed image per component, mount-on-demand, per-file and per-device-class compression policy, compress-on-idle rejected |
| [BUILT-IN-TIER34.md](./BUILT-IN-TIER34.md) | tier34 — household Sandbox Server Platform Foundation v1.0.0 Active (D-047); sync transport, zero-knowledge Vault boundary, eight invariants |
| CONDUIT-SPEC.md (indexed source unavailable) | Conduit — Local Reasoning & AI Engine Platform Foundation v1.0.0 Active (100% local default, zero prompt exfiltration, RunInference/EmbedText; D-038) |
| [TIER34-FOUNDER-BRIEF.md](./TIER34-FOUNDER-BRIEF.md) | Founder brief — tier34 executive summary (implementation matrix, architectural debt, platform relationships) |
| [TIER34-INDEX.md](./TIER34-INDEX.md) | Cross-repo tier34 documentation map |
| [VAULT-PASSWORDS.md](./VAULT-PASSWORDS.md) | Vault summary — data model overview, phased checklist (detail in [engineering/vault/](./engineering/vault/)) |
| [NETWORK-OVERLAY-GHOST.md](./NETWORK-OVERLAY-GHOST.md) | Ghost overlay tactics — informative; superseded for constitutional authority by GHOST-SPEC.md |
| [INFRASTRUCTURE-MARKET-CONTEXT.md](./INFRASTRUCTURE-MARKET-CONTEXT.md) | Decentralized infrastructure, DeFi, L1/L2, and regulatory market context — architectural benchmark for external protocol alignment (D-042) |
| [THREAT-MODEL-TARGETED.md](./THREAT-MODEL-TARGETED.md) | Adversary model |
| [ETHICS-AND-ECONOMICS.md](./ETHICS-AND-ECONOMICS.md) | Hosted vs self-host |
| [CHRONICLE.md](./CHRONICLE.md) | Design conversation chronicle |
| DESIGN-LAYER.md (indexed source unavailable) | Design Layer — presentation decoupling, zero-execution themes, tier34 P2P distribution (Active v1.0.0; D-031); Shell implements ApplyDesign |
| SHELL-SPEC.md (indexed source unavailable) | Shell Platform Foundation v1.0.0 Active — unified UI runtime, window manager, LaunchStation/ApplyDesign/LockSession (D-039) |
| [SOCIAL-STATION.md](./SOCIAL-STATION.md) | Social station architectural spec v1.0.1 — outbox feed, chronological invariants, Vault signing, explicit federation; §7 Video separation (D-033, D-035) |
| [VIDEO-STATION.md](./VIDEO-STATION.md) | Video station architectural spec v1.0.1 — sovereign media, CSAM/safety invariants, anti-algorithm feeds, P2P streaming, Vault signing; §7 Social separation (D-034, D-035) |

## Documentation practice (meta)

| Doc | Notes |
|-----|--------|
| [audit/](./audit/) | Multi-pass audit: inventory, interfaces, evidence, confidence |
| [MUSIC-CONSOLE-LINK.md](./MUSIC-CONSOLE-LINK.md) | Cross-repo map to Sandbox Music |
| [CONDUIT-LINK.md](./CONDUIT-LINK.md) | Cross-repo map to Conduit **Builder** repo; constitutional authority for Local Reasoning is CONDUIT-SPEC.md (indexed source unavailable) |

## Status discipline

Prefer **audit Verified Facts** over older “planned / docs only” lines when they conflict. Known drift targets are tracked as GitHub issues after publish.
