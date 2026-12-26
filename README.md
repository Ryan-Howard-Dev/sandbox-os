# Sandbox OS

**Public documentation for an operating system built around stations** — Music, Browser, Builder,
Social, Marketplace and others — together with the household **Sandbox Server (`tier34`)** and
**Spread**, the installation mechanism. It is not an app store of wrappers around web pages.

This repository holds the architecture, the decisions behind it, and the documentation practice used
to keep both honest. The runnable parts — the shell, the ISO and the Spread host — live in a
separate private tree (`sandbox-os-core`) until that tree is ready for release.

## What a station is

A conventional desktop presents a screen of separate programs and leaves the person using it to work
out which combination performs the task in hand. A station is the task itself, with everything
needed to complete it gathered in one place, governed by a written specification setting out what it
may do, what it may store, and what it must never send elsewhere.

The consequence is that a station is a module of one system rather than a tenancy in someone else's.
Nothing about it is rented, and nothing depends on a company continuing to trade.

## The Sandbox Server

Stations share a single small server that you run yourself, on a spare machine, a home server or a
single-board computer. It keeps a library consistent across your devices by transferring files
directly between machines on your own network, it searches collections too large for a phone to
index, and it allows one device to resume what another had begun. Nothing passes through an outside
service, and the server is optional: without one, each station still works alone.

Its capabilities, including those not yet built, are recorded in
[TIER34-FOUNDER-BRIEF.md](./docs/TIER34-FOUNDER-BRIEF.md).

## Projects

| Project | Public | Role |
|---------|--------|------|
| **[Sandbox Audio](https://github.com/Ryan-Howard-Dev/sandbox-audio)** | Yes | Beta station with public source and on-device builds — music, podcasts and audiobooks — with the `tier34` server, architecture records and a multi-pass audit |
| **Sandbox OS** (this repository) | Yes | Vision, decisions, platform specifications, audit passes 1–2 |
| **Sandbox Builder** (Conduit) | Source private | Creative stations and the Tide browser; [operator documentation is public](https://github.com/Ryan-Howard-Dev/sandbox-builder-docs) |
| **sandbox-os-core** | Private for now | The bootable shell, the ISO and the Spread host — audited, not yet published |

### Build, deployment and runtime (documented architecture)

![Sandbox OS documented build, deployment and runtime flow: WSL2 workbench to private ISO; QEMU testing or private Spread USB path; intended shell, Node launcher, station catalogue and optional tier34 server.](./docs/assets/sandbox-os-architecture.svg)

*Scope:* Public documentation and the July 2026 private-code audit, not a current boot-test result. This does not imply a published ISO, complete installer or production-ready platform. [Build bench](./docs/WSL-DEV-SETUP.md) · [Deployment audit](./docs/audit/deployment-analysis.md) · [Launcher audit](./docs/audit/launcher-analysis.md) · [tier34 status](./docs/TIER34-FOUNDER-BRIEF.md).

## Start here

| What you need | Where to go |
|---------------|-------------|
| **Why Sandbox OS exists** | [docs/VISION.md](./docs/VISION.md) · [docs/diataxis.md](./docs/diataxis.md) |
| **Decisions that are fixed** | [docs/DECISIONS.md](./docs/DECISIONS.md) |
| **Setting up a development bench** | [docs/WSL-DEV-SETUP.md](./docs/WSL-DEV-SETUP.md) · [scripts/wsl/](./scripts/wsl/) |
| **How the auditing is done** | [docs/audit/](./docs/audit/) |

A fuller index is in [docs/diataxis.md](./docs/diataxis.md).

## How the documentation is audited

Pass 1 records an inventory; Pass 2 audits individual subsystems — the launcher, the Spread host,
Conduit's provider routing. Every Pass 2 analysis separates **verified facts** from **architectural
interpretation** and from **engineering assessment**, carries machine-readable evidence, and rates
its own confidence as high, medium, low or unknown. The purpose is that a specification can be
trusted to describe the software as it is, rather than as it is meant to become.

| Document | Purpose |
|----------|---------|
| [documentation-manifest.md](./docs/audit/documentation-manifest.md) | Master table of contents |
| [BUILT-IN-DOCS.md](./docs/BUILT-IN-DOCS.md) | Documents and Sheets station specification (planning only) |
| Design Layer (indexed source unavailable at documented path) | Themes and the zero-execution manifest; historical description, current status unverified |
| [BUILT-IN-PLATFORM.md](./docs/BUILT-IN-PLATFORM.md) | Public platform design overview — shell and stations; the detailed Shell specification is not available at its indexed path |
| [launcher-analysis.md](./docs/audit/launcher-analysis.md) | Node station launcher and daemon |
| [deployment-analysis.md](./docs/audit/deployment-analysis.md) | Spread host USB deployment |
| [provider-analysis.md](./docs/audit/provider-analysis.md) | Conduit provider and model routing |

## Principles

- **Local first.** Data belongs on the device and on a Sandbox Server you own.
- **Stations, not applications.** Modules of one system, not rented silos.
- **Identity is yours.** You hold cryptographic keys on your own hardware. There is no account on
  anyone else's server. Federation between machines is optional.
- **Honest status.** A specification says when the code behind it does not yet exist, and the audits
  name documentation that has drifted from the software it describes.

## Status

- **This repository:** public documentation and WSL helper scripts.
- **Application status:** Sandbox Audio is beta with public source and on-device builds, not a published release. Sandbox Builder application source remains private; public operator documentation is available.
- **Bootable system:** private until the ISO and worktree cleanup are finished.

## Evidence-linked open issues

These documented July 2026 discrepancies remain open as of 26 December 2026. They are historical audit observations, not current native reproduction results.

| Issue | Recorded concern | Evidence and next verification |
|---|---|---|
| [#1 — Spread documentation status drift](https://github.com/Ryan-Howard-Dev/sandbox-os/issues/1) | The architecture description and documented host tooling disagree. | [Deployment analysis](./docs/audit/deployment-analysis.md). Reconcile against the authorised current private core when available. |
| [#2 — Launcher catalogue / grid discrepancy](https://github.com/Ryan-Howard-Dev/sandbox-os/issues/2) | The audited catalogue included Mail/VPN without corresponding complete grid/loader paths. | [Launcher analysis](./docs/audit/launcher-analysis.md). Reproduce against the authorised current private launcher before declaring a fix. |

No issue is closed by this documentation, and no installable ISO or private runtime acceptance is inferred.

## Contributing

Corrections to the documentation and issue reports are welcome — see
[CONTRIBUTING.md](./CONTRIBUTING.md).

## Licence

The documentation and scripts in this repository are licensed under [MIT](./LICENSE).
