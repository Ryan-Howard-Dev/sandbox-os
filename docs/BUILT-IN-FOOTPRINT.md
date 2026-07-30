# BUILT-IN-FOOTPRINT.md — The Footprint On-Disk Residency Specification

## Document Metadata

| Field | Value |
|-------|-------|
| **Type** | Platform Foundation (**proposed** — not listed in [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §4) |
| **Status** | **Proposal** — nothing in this document is implemented, ratified, or measured |
| **Version** | 0.1.0 (draft) |
| **Last updated** | 2026-07-30 |
| **Applies to** | On-disk residency of built-in components — Stations, Platform Services, Platform Foundations |
| **Related ADRs** | **None.** ADR candidate; no `D-` number assigned. Ratification requires an ADR **and** a [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §4 amendment to admit a new Platform Foundation. |
| **Engineering layer** | `engineering/footprint/` — **does not exist yet**; format selection and tuning belong there (see §4.4) |

> **Status honesty.** No Footprint runtime, image builder, mount policy, benchmark harness, or measurement exists. Every number in this document is an order-of-magnitude expectation drawn from general Linux experience, **not** a measurement of a Sandbox image. Where a figure appears, it is labelled unmeasured. This document is a proposal for review, not a description of the system.

## Scope & Conformance

This document defines the constitutional responsibilities, boundaries, and invariants for **Footprint** — the proposed platform authority for **how built-in components occupy disk when they are not running**.

Sandbox OS has no app store: every component ships built in ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §3, [INSTALL-AND-ADOPTION.md](./INSTALL-AND-ADOPTION.md)). That is a deliberate product choice with a direct storage consequence — the whole inventory is resident on every device, including a 2 GB-RAM budget phone with a small eMMC ([PLATFORM-AND-KERNEL.md](./PLATFORM-AND-KERNEL.md) "Constraints on budget phones"). Footprint exists to make the resident-but-idle case cheap.

The key words SHALL, SHALL NOT, SHOULD, SHOULD NOT, and MAY are to be interpreted as described in RFC 2119. Statements using these terms are normative. All other text is informative unless marked otherwise.

**Terminology note (important).** This document uses the platform's existing vocabulary. The unit of built-in functionality is a **component** — a **Station**, **Platform Service**, or **Platform Foundation** ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) "Conformance & Terminology"; **Station** in [GLOSSARY.md](./GLOSSARY.md)). The word **capability** is already taken: it means a versioned, schema-validated contract in the [Capability Registry](./BUILT-IN-CAPABILITY-REGISTRY.md). Therefore this specification says **one image per component**, never "one image per capability."

## Constitutional Inheritance

This document SHALL be interpreted in conjunction with [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) (Platform Constitution — highest architectural authority). Where conflicts exist between documents at different levels, resolution SHALL follow this hierarchy:

1. **Platform Constitution** ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md))
2. **Station / Service Constitutions** (this document and peer `BUILT-IN-*.md` specs)
3. **Architecture Decision Records** ([DECISIONS.md](./DECISIONS.md))
4. **Engineering Specifications** ([engineering/](./engineering/))
5. **Reference Implementations**

Lower-level documents SHALL conform to higher-level documents. This component specification yields to the Platform Constitution unless the Platform Constitution explicitly delegates authority to this component.

> **Constitutional Minimalism caveat.** [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §"Scope & Constitutional Minimalism" lists **storage engines** and **file formats** among things the Constitution does not define. Footprint therefore does **not** ask the Constitution to name a filesystem. This document holds the *invariants* (idle cost, read-only code, separated writable state, capped logs, per-class and per-device decisions, no recompression). The **choice between EROFS and SquashFS, block sizes, zstd levels, and mount timeouts are engineering-layer decisions** and are recommended here only in informative appendices (§4.4, Appendix B).

---

## 1. Purpose

> **Footprint is the sovereign on-disk residency authority of Sandbox OS.** An idle built-in component SHALL cost approximately one compressed file and nothing else — no mount, no process, no accumulating log. Because Sandbox ships every component rather than renting them from a store, the platform SHALL carry that inventory on the smallest device it claims to support. External packaging tools MAY be used as implementation dependencies but SHALL NEVER define which components exist, what they are permitted to write, or the platform trust model.

Footprint is **not** an installer (that is [Spread](./BUILT-IN-SPREAD.md)), **not** canonical storage for user data (that is Docs / Drive), and **not** a memory-management subsystem. It governs bytes at rest.

**What this design can honestly claim:**

* It reduces **disk footprint** for the built-in inventory.
* It can improve **cold-read throughput on I/O-bound media** (eMMC, SD), where decompression is cheaper than the bytes it avoids reading.
* An unused component is **one file, zero mounts, zero processes**.

**What it does not claim:** it does not make Sandbox OS fast. It does not save RAM. Any statement about speed in this document is either device-class-conditional or explicitly marked unmeasured.

---

## 2. Constitutional Responsibilities

* **Component image residency** — defining that a component's code and assets ship as a single read-only, signed, content-verifiable image, decompressed by the kernel into page cache on read and never decompressed on disk.
* **Demand residency** — defining that images are mounted on first access and unmounted when idle, with idle defined by *references*, not by a clock alone.
* **Compression policy** — owning the rule that compression is decided **per file class** and **per device class**, and owning the benchmark that decides it (Appendix D). Footprint does not own the resulting per-component answer; the component's own constitution and the build metadata do.
* **Mutable state separation** — defining that a component's writable state lives outside its image, and that user-owned data remains canonical and uncompressed.
* **Log residency policy** — defining the retention posture for per-component logs, which compression does not address.

Footprint is accountable for these at the architectural level. Concrete formats, flags, timeouts, and cap values are Engineering Specifications and ADRs.

---

## 3. Ownership Matrix

| Concern | Constitutional Owner | Notes |
| :--- | :--- | :--- |
| **Component image layout & residency rules** | **Footprint** | One read-only image per component; mount-on-demand policy |
| **Compression class of a given file or asset tree** | **Footprint** (rule) + **owning component** (declaration) | Component declares its content classes; Footprint defines the classes and the default per class |
| **Device-class compression policy** | **Footprint** (rule) + **Release Pipeline** (applies at build) | Decided by benchmark per device class (Appendix D), not by a global default |
| **Platform Image Artifacts (signing, distribution)** | **Release Pipeline** | Unchanged — [BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) §3. Footprint adds per-component artifacts to what the pipeline must sign |
| **Image signature verification at provisioning** | **Spread** | [BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) §6.4 Cryptographic Integrity Invariant |
| **Signing keys & trust anchor** | **Vault** | [BUILT-IN-VAULT.md](./BUILT-IN-VAULT.md); Footprint holds no keys |
| **Canonical user data (locker, documents, media library)** | **Docs / Drive** | Never inside a component image; never compressed by Footprint |
| **Derived per-component caches and indexes** | **Owning component**; **Index** for search artifacts | Evictable by definition ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §1.8) |
| **Privileged mount execution** | **Platform Foundation** privileged execution | Same boundary Spread uses for block operations |
| **Log retention configuration** | **Footprint** (policy) + **Shell / init** (enforcement) | Per-component unit configuration |

### Owns / Consumes / Exposes

| Component | Owns | Consumes | Exposes |
|-----------|------|----------|---------|
| **Footprint** | Image residency rules, compression classes, mount/idle policy, log retention posture | Vault `VerifySignature`, privileged mount execution, Release Pipeline artifacts | `ResidencyState`, `EnsureResident`, `ReleaseResident` (proposed — §5) |
| **Spread** | Provisioning and catalog | Footprint images as transfer units (**observation only** — §6.3) | `ValidateTarget`, `ProvisionTarget`, … |
| **Docs / Drive** | Canonical user data | — | File access; **not** subject to Footprint compression |

---

## 4. Constitutional Boundaries

### 4.1 What Footprint owns

Bytes at rest for **component code and assets**, and the lifecycle of the mount that exposes them.

### 4.2 What Footprint SHALL NOT do

* **SHALL NOT compress, relocate, or take custody of user data.** The locker, the media library, documents, and mail stores are canonical user data owned by Docs / Drive ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §1.9). Only a component's **code and assets** are compressed. **The user's locker is not compressed by Footprint and is not inside any component image.**
* **SHALL NOT become a package manager or a store.** There is no install ledger, no per-component download telemetry, no remote enable/disable. The inventory is fixed by the platform build.
* **SHALL NOT recompress data on an idle transition.** See Invariant 6 and Appendix E.
* **SHALL NOT be presented as a performance feature.** Its defensible claims are footprint and, conditionally, cold-read throughput on slow media.
* **SHALL NOT make a single global compression decision** for all components or all devices. See 4.3 and Appendix D.

### 4.3 When NOT to compress (normative exclusion list)

A component's content SHALL be shipped in **uncompressed extents** when it falls into any of the following. This list exists because "compress everything" is the obvious and wrong default.

| Exclusion | Reason |
|-----------|--------|
| **Already-compressed payloads** — MP3, FLAC, AAC, Opus, MP4, WebM, JPEG, PNG, WebP, WOFF2, and any archive format | Entropy is already removed. zstd gains approximately nothing (unmeasured; expect ~1.0–1.05x) and charges CPU on **every** read forever. |
| **Anything requiring cheap random seek into a large file** — audio tracks, video, large sprite atlases | Block-compressed images cannot seek to an arbitrary byte offset. Reaching offset *N* requires decompressing the block that encloses *N*. Track scrubbing, gapless playback, and random seek all get **slower**. This is a net loss with no compensating benefit, since the payload does not shrink. |
| **Anything memory-mapped for sparse random access** — large databases, mmap'd model weights, mmap'd index files | Random 4 KiB faults into a compressed image pay read amplification per fault. Working-set behaviour turns pathological. |
| **Fast storage paired with a constrained or throttled CPU** | Decompression can be slower than reading raw bytes (Appendix D). |
| **Content the component must write to** | A read-only image cannot host it (§4.5). |

Compressing a Media station's assets is the canonical mistake: the files are already compressed, so nothing is saved, and seeking into them becomes worse. **Media assets SHALL be uncompressed extents.** (Note: Media has no ratified constitutional spec — [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §3 lists it against the Music repo — so this classification is Footprint's assumption about its asset layout and must be confirmed when that spec lands.)

### 4.4 Boundary against the engineering layer

This document SHALL NOT be read as constitutionally mandating EROFS, SquashFS, zstd, a block size, a compression level, or an idle timeout. Those are engineering selections, subject to ADR where they are governed policies ([engineering/README.md](./engineering/README.md) "Change control"). Appendix B states a recommendation **with reasoning and a fallback**; it does not bind.

### 4.5 Non-goals (explicit)

* Saving RAM. A running component uses memory normally; `zram` or `zswap` is the separate answer and is out of scope (Appendix A).
* Compressing the writable layer, the locker, or the journal.
* Deduplication across components (a legitimate future question — shared zstd dictionaries, content-addressed extents — but not specified here).
* Supporting components that write into their own install directory without modification. Those do not work (Appendix A).
* Any form of usage reporting derived from mount activity. Mount events SHALL NOT be logged in a way that reconstructs which components a user opens and when, beyond what local debugging requires (§9).

---

## 5. Capability Contracts

Behavioral only. Transport, unit naming, and D-Bus/IPC surfaces belong in `engineering/footprint/`.

### `footprint.EnsureResident`

* **Input:** component identity.
* **Behavior:** guarantees the component's code and assets are readable at its documented mount point, mounting on demand if required. Idempotent.
* **Consent:** none — this is triggered by an already-authorized launch, not a new user-visible action.
* **Side effects:** MAY create a loop device and a mount; MAY incur first-access latency (Appendix A). Adds a reference that blocks idle unmount until released.
* **Failure:** fails closed. A component whose image fails verification SHALL NOT be mounted and SHALL NOT be launched (Invariant 3).

### `footprint.ReleaseResident`

* **Input:** component identity, reference handle.
* **Behavior:** drops the caller's reference. Does **not** itself unmount; unmount is the automount subsystem's decision once references reach zero and the idle timer expires.
* **Side effects:** none observable to other components.

### `footprint.ResidencyState`

* **Input:** component identity (or none, for the inventory).
* **Behavior:** reports whether the component is currently mounted, its on-disk image size, and its compression class. Read-only.
* **Consent:** local query; SHALL NOT be exposed off-device (§9).

### Consumed capabilities

* **Vault** — `VerifySignature` for image authenticity ([BUILT-IN-VAULT.md](./BUILT-IN-VAULT.md)).
* **Privileged execution (Platform Foundation)** — performs mount and loop-device operations; Footprint orchestration logic SHALL remain unprivileged, mirroring the Spread boundary ([BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) §8).

---

## 6. Relationships & Dependencies

### 6.1 Position

```text
Release Pipeline ──builds & signs──► per-component images
                                          │
Spread ──provisions & verifies──────────► on-device image set
                                          │
Footprint ──mounts on demand / unmounts when idle──► component code+assets (read-only)
                                          │
Shell ──LaunchStation──► component process
                                          │
                                          ├──► writable state  ──► Docs / Drive (locker, canonical, UNCOMPRESSED)
                                          └──► derived cache   ──► evictable, non-canonical
```

### 6.2 Peer dependencies

| Peer | Relationship |
|------|--------------|
| **[Spread](./BUILT-IN-SPREAD.md)** | Provisions the image set; owns the signed catalog and Cryptographic Integrity Invariant. Footprint adds artifacts to what Spread must verify. |
| **[Shell](./SHELL-SPEC.md)** | Calls `LaunchStation`; a launch implies `EnsureResident`. Shell SHALL NOT mount images itself. |
| **[Vault](./BUILT-IN-VAULT.md)** | Trust anchor for image signatures. |
| **[Capability Registry](./BUILT-IN-CAPABILITY-REGISTRY.md)** | A component that is unmounted is still *registered*. Registration is a directory fact; residency is a disk fact. `ResolveCapability` SHALL NOT require the provider to be mounted — resolving a capability MAY trigger `EnsureResident`. This is an interaction that needs an engineering spec; it is unresolved here. |
| **[Docs / Drive](./BUILT-IN-DOCS.md)** | Canonical storage for writable state. |
| **[Conduit](./CONDUIT-SPEC.md)** | Model weights are large, mmap'd, and randomly accessed — an explicit exclusion under §4.3, not a compression candidate. |

### 6.3 Observation: component images as Spread transfer units (future work)

A per-component, content-addressed, individually signed compressed image is a natural unit for [Spread](./BUILT-IN-SPREAD.md) to move device-to-device: it is one file, already compressed for the wire, individually verifiable, and amenable to the chunked resumable transfer already inventoried in [ONBOARDING-BUILDING-BLOCKS.md](./ONBOARDING-BUILDING-BLOCKS.md) ("zchunk / casync / rsync deltas", "erofs / squashfs"). A target that already holds an identical image could be sent nothing at all.

**This is an observation, not a specified or implemented path.** It changes nothing in [BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md): the Spread Catalog remains the sole provisioning-eligibility authority (§4 "No Unverified Targets") and Release Pipeline remains canonical owner of platform image artifacts (§3). Adopting per-component transfer would require an ADR and a Spread engineering spec. Footprint claims no authority over Spread's workflow.

---

## 7. Binding Invariants

### Definitions

* **Component** — a built-in Station, Platform Service, or Platform Foundation ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) "Conformance & Terminology").
* **Component image** — a single read-only filesystem image holding exactly one component's code and assets.
* **Idle** — no open file descriptor, no mapped region, and no live process referencing the component's mount, continuously for the configured timeout. Absence of recent access alone is **not** idle.
* **Compression class** — one of: *compressed* (high-ratio, cached-after-first-read content), *uncompressed extent* (already-compressed or seek-sensitive content), or *undecided pending benchmark*.
* **Writable state** — anything a component modifies at runtime: user data, settings, caches, indexes, logs.

### Invariants

1. **One Image Per Component:** Each component's code and assets SHALL ship as exactly one read-only filesystem image. Images SHALL NOT contain another component's code, and SHALL NOT contain user data.
2. **Never Decompressed On Disk:** Compressed extents SHALL be decompressed by the kernel into page cache on read only. No process SHALL write a decompressed copy of a component image to persistent storage at any point in the component's lifecycle.
3. **Verify Before Mount, Fail Closed:** A component image SHALL be authenticity-verified against platform trust policy before it is mounted. Verification failure SHALL prevent mount and prevent launch. There SHALL be no "best effort" mount of an unverified image.
4. **Read-Only Image:** A mounted component image SHALL be read-only. A component SHALL NOT be able to modify its own code or assets at runtime.
5. **Writable State Is Separate:** All writable state SHALL live outside the component image. Canonical user data SHALL remain owned by Docs / Drive and SHALL NOT be compressed by Footprint. Derived state SHALL be reconstructible ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §1.8).
6. **No Recompression Cycle:** The platform SHALL NOT decompress a component for use and recompress it when idle. Component images are permanently compressed at build time. (Rationale: Appendix E. This invariant exists specifically so the idea is not re-proposed.)
7. **Reference-Gated Unmount:** Unmount SHALL occur only when the component is *idle* as defined above. Unmount SHALL NOT be forced while references exist. On `EBUSY`, the platform SHALL keep the mount and retry later.
8. **Per-Class, Per-Device Compression:** Compression SHALL be decided per compression class and per device class, never by a single platform-wide setting. The exclusions in §4.3 SHALL be honoured. Where a device-class decision is not backed by the benchmark in Appendix D, the decision SHALL be recorded as unmeasured.
9. **Bounded Log Growth:** Every component's logs SHALL be bounded by an explicitly configured policy — volatile or hard-capped (§9.2). Unbounded per-component log growth SHALL be treated as a conformance failure. Log bounding is a policy obligation and SHALL NOT be described as a consequence of compression.
10. **Failure Isolation:** Failure to mount, verify, or unmount one component SHALL NOT prevent other components from operating ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §1.12).

---

## 8. Failure & Recovery

### 8.1 Mount fails

Verification failure, corrupt image, missing loop device, or exhausted loop devices → the component does not launch, the user sees a plain-language failure naming the component, and other components are unaffected. Fail closed; never mount unverified (Invariant 3).

### 8.2 Unmount while the component holds open file handles

This is the case the design must answer precisely, and the answer is structural:

* **The image itself is never mid-write.** It is read-only by Invariant 4. There is no dirty state in a component image to lose, ever. "Mid-write" cannot apply to it.
* **Open handles block unmount.** `umount` on a busy mount returns `EBUSY`. Per Invariant 7 that is not an error condition — it is the correct answer, meaning "still in use." The idle timer resets and the mount stays.
* **Forced and lazy unmount are prohibited.** `umount -f` / `umount -l` while a process holds mapped executable pages from the image invites `SIGBUS` when a page is faulted from a filesystem that has gone away. Footprint SHALL NOT do this. A component crashing because the OS pulled its own text pages out from under it is a worse outcome than a mount that stays resident.
* **This is why idle is reference-based, not clock-based.** A clock-only idle timer would eventually fire while a long-lived process still had the image mapped. That is the failure mode this invariant is written to prevent.

### 8.3 Mid-write in the *writable* layer

Writes go to the writable state location, which is on a separate, normally-mounted filesystem that Footprint does not unmount. Unmounting a component image therefore cannot interrupt a write to user data or to a cache. If a component is genuinely mid-write, it also has a live process, which by definition means it is not idle, so no unmount is attempted.

The one exception is the compatibility overlay in Appendix A (a writable `upperdir` layered over the image for components that insist on writing to their install directory). That overlay is a documented shim, and its `upperdir` SHALL be treated as non-canonical, SHALL NOT be unmounted while the component runs, and SHALL be excluded from the image signature — which is precisely why it is discouraged rather than blessed.

### 8.4 Storage exhaustion

If the writable layer or journal fills, components SHALL degrade rather than corrupt: bounded logs drop oldest-first per Invariant 9, and canonical user data SHALL NOT be discarded to make room. Silent data loss is prohibited.

---

## 9. Security & Trust Boundaries

### 9.1 Integrity

* A read-only, signed image is a **stronger** integrity posture than a writable install tree: the code cannot be modified in place by a compromised component, and integrity is verifiable at rest. This aligns with the tamper-evidence building blocks already inventoried in [ONBOARDING-BUILDING-BLOCKS.md](./ONBOARDING-BUILDING-BLOCKS.md) (`dm-verity` / `fsverity`, Ed25519 image and catalog signing).
* Vault is the trust anchor; Footprint holds no keys and performs no cryptography of its own.
* The writable overlay shim (Appendix A) **breaks** this posture, because an `upperdir` is outside the signed image. That is the security reason to refuse it for first-party components, not merely a purity argument.
* Per-component images multiply the signed-artifact count and therefore the verification surface. That cost is real and is named in Appendix A.

### 9.2 Log residency policy (a policy decision, not a compression effect)

Compression shrinks code. It does nothing about logs, which grow while a component runs and persist after it stops. Being unmounted means a component has no process and therefore emits nothing *while idle* — but everything it wrote earlier is still on disk unless retention is capped. Stating "no logs when not in use" as a property of compression would be false.

Two per-component options:

| Option | Mechanism | Gains | Costs |
|--------|-----------|-------|-------|
| **Volatile** | journald `Storage=volatile` — journal in a RAM-backed runtime directory | Zero disk growth, zero flash wear from logging | Logs are **lost at reboot**. A crash-on-boot or a failure the user reboots to escape becomes undiagnosable. |
| **Capped persistent** | Persistent journal with a hard `SystemMaxUse=` ceiling, plus per-unit rate limiting and a retention horizon | Survives reboot; bounded by construction | Consumes a fixed, small slice of disk; some flash write traffic |

**Recommended default: capped persistent, per component, with a small ceiling.** Reasoning: Sandbox OS has **no telemetry and no remote crash reporting** by deliberate constitutional choice ([BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) Non-Goals; Legacy Rule 8 Zero Telemetry). The local journal is consequently the *only* diagnostic that exists. Discarding it at reboot to save a few megabytes trades away the sole debugging channel of a sovereign OS.

**Recommended exception: volatile on footprint-critical device classes** — the "Lite image on cheap phone" case in [INSTALL-AND-ADOPTION.md](./INSTALL-AND-ADOPTION.md), where small eMMC and flash wear dominate. This is a per-device-class override of the default, consistent with Invariant 8's reasoning.

**The ceiling value is not set here.** It is a governed policy requiring an ADR. Guessing a number in a constitutional document would be exactly the false precision this document is trying to avoid.

### 9.3 Privacy

Mount activity is a behavioural signal: which components a user opens, and when. Footprint SHALL NOT emit, sync, or persist mount events in a form that reconstructs that pattern beyond local debugging need, and SHALL NOT expose `ResidencyState` off-device. This follows the platform's no-usage-telemetry stance rather than adding a new rule.

---

## 10. Lifecycle & Evolution

### 10.1 Amendment

Changes to §7 Binding Invariants or §1 Purpose require an ADR. Format selection, block sizes, compression levels, idle timeouts, and the log ceiling are **governed policies**: they require an ADR to set and may be revised by ADR without amending this document ([engineering/README.md](./engineering/README.md) "Change control").

### 10.2 What ratification requires

This document is a **Proposal**. Before it could become Active:

1. An ADR ratifying Footprint as a Platform Foundation, plus an amendment adding it to [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §4. (This document does not perform that amendment. Adding a Platform Foundation is a constitutional act and is not something a component spec may do to itself.)
2. An `engineering/footprint/` specification covering image format selection, per-file compression hints, mount unit generation, verification chain, and writable-state layout.
3. Execution of the Footprint Decision Benchmark (Appendix D) on at least one reference device per device class, with results recorded. **Until that exists, no compression default should be written into any build.**

### 10.3 Phased evolution (informative — criteria, not dates)

| Phase | Criterion |
|-------|-----------|
| **P0** | Benchmark harness exists; one reference component measured compressed vs uncompressed on one eMMC device and one NVMe device. |
| **P1** | One component ships as a read-only image, mount-on-demand, with a signed image and a bounded log policy. Measured footprint delta published. |
| **P2** | Per-file compression classes applied within a single image; Media station assets verified as uncompressed extents; seek behaviour measured. |
| **P3** | Device-class policy applied at build; inventory-wide footprint measured on a budget-phone reference device. |
| **P4** | Spread transfer-unit question opened as its own ADR (§6.3) — not before. |

Each phase's exit criterion is a **measurement**, not a shipped feature. That is deliberate: the entire justification for this design is quantitative, and it is currently unquantified.

---

## 11. References

### Related constitutions

| Document | Role |
|----------|------|
| [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) | Platform Constitution — component terminology, §1.8 Capability Purity, §1.9 Derived State, §1.12 Failure Isolation, §4 Platform Foundations, Non-Goals (no storage-engine mandate, zero telemetry) |
| [COMPONENT-CONSTITUTION-TEMPLATE.md](./COMPONENT-CONSTITUTION-TEMPLATE.md) | 11-section structure this document follows (D-026) |
| [BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) | Provisioning, signed catalog, Cryptographic Integrity Invariant, Release Pipeline artifact ownership — §3, §4, §6.4 |
| [BUILT-IN-VAULT.md](./BUILT-IN-VAULT.md) | Signing trust anchor |
| [BUILT-IN-CAPABILITY-REGISTRY.md](./BUILT-IN-CAPABILITY-REGISTRY.md) | Registration vs residency distinction; source of the reserved meaning of "capability" |
| [SHELL-SPEC.md](./SHELL-SPEC.md) | `LaunchStation` — the caller that triggers residency |
| [BUILT-IN-DOCS.md](./BUILT-IN-DOCS.md) | Canonical storage owner for writable state and the locker |
| [CONDUIT-SPEC.md](./CONDUIT-SPEC.md) | Model weights as an explicit compression exclusion |
| [GLOSSARY.md](./GLOSSARY.md) | **Station**, **Locker** — vocabulary used here |

### Informative and product context

| Document | Role |
|----------|------|
| [ONBOARDING-BUILDING-BLOCKS.md](./ONBOARDING-BUILDING-BLOCKS.md) | Existing inventory already naming `erofs / squashfs`, `zchunk / casync`, `dm-verity / fsverity`, Ed25519 signing |
| [PLATFORM-AND-KERNEL.md](./PLATFORM-AND-KERNEL.md) | Device classes, budget-phone constraints, distro-LTS kernel base (kernel-feature availability caveat, Appendix B) |
| [INSTALL-AND-ADOPTION.md](./INSTALL-AND-ADOPTION.md) | "Built-in life", Lite vs full image, adoption context for footprint pressure |
| [DECISIONS.md](./DECISIONS.md) | ADR register — **no entry for this document yet** |

### Engineering specifications

* `engineering/footprint/` — **not created.** Required before ratification (§10.2).

---

## Appendix A (Informative) — Honest Limits

Read this section before advocating for the design.

### A.1 This saves disk, not RAM

Decompressed pages live in the **page cache**, which is RAM. A running component's memory use is unchanged by how its image is stored. Its heap, stack, and anonymous mappings are entirely unaffected. If RAM is the constraint — and on a 2 GB budget phone it is ([PLATFORM-AND-KERNEL.md](./PLATFORM-AND-KERNEL.md)) — the answer is `zram` / `zswap`, which is a **separate, unrelated mechanism** and out of scope here. Conflating the two is the most likely way this design gets oversold.

A second-order caveat: decompression needs working buffers, so a compressed image can raise transient RAM use slightly during cold reads. Unmeasured, expected to be small, and not a reason to reject the design — but it is not free either.

### A.2 First-access latency

Cold access to an unmounted, compressed component costs strictly more than cold access to a mounted, uncompressed one. The shape of the cost, decomposed:

| Cost | Nature | When paid |
|------|--------|-----------|
| Automount trigger + loop device setup + superblock/metadata read | Fixed, one-off per mount | First access after idle unmount |
| Integrity verification setup (`dm-verity` target or `fsverity` check) | Fixed, one-off per mount; grows with image size if the whole image is hashed at mount | First access after idle unmount |
| Per-read decompression CPU | Proportional to bytes decompressed; scales with zstd level chosen at build | Every **cold** read |
| Read amplification | SquashFS: a small random read may decompress an entire input block (default 128 KiB), i.e. up to ~32x extra work for a 4 KiB read. EROFS's fixed-output-block layout bounds this far more tightly. | Every cold **random** read |
| Warm reads | **Zero extra cost** — served from page cache exactly like any file-backed page | After first read, until reclaim |

So the profile is: a one-off mount cost, a per-cold-read CPU tax, and then nothing. The worst case is a component that is opened briefly and repeatedly with long idle gaps — it pays the mount cost over and over and never amortizes the warm-cache benefit. Such a component is a candidate for a longer idle timeout or for staying resident.

**All of the above is unmeasured.** No mount time, no decompression throughput, no amplification factor in this document has been observed on Sandbox hardware. Benchmarking on target hardware is required (Appendix D).

### A.3 Build and supply-chain complexity

Per-component images must be **built reproducibly, versioned, and signed**. Consequences:

* The number of signed artifacts scales with the component count instead of being one system image. Every one must be verifiable and revocable.
* [BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) §3 makes **Release Pipeline** the canonical owner of platform image artifacts and requires Spread to validate them against platform trust policy; §6.4 makes cryptographic verification a binding invariant. Per-component images multiply what that pipeline must produce and what Spread must verify. This does not conflict with Spread — but it does add work inside Spread's boundary, and Spread's spec has not been amended to describe it.
* Device-class compression policy (Appendix D) means the same component may be built more than once. That multiplies the build matrix, working against the "one image per SoC family, not 400 bespoke ROMs" discipline in [ONBOARDING-BUILDING-BLOCKS.md](./ONBOARDING-BUILDING-BLOCKS.md). The mitigation is to keep the number of device classes very small (two or three), and that constraint should be treated as binding on any future policy work.
* Reproducibility requires attention: image builders can embed timestamps and non-deterministic ordering. Without reproducible builds, "same version" images may differ byte-for-byte, which undermines signature comparison and content-addressed transfer (§6.3).

### A.4 Components that write to their own install directory

A component that expects to write into its own installation tree **cannot work unmodified.** Options, in order of preference:

1. **Fix the component** to write to its designated writable state location. Mandatory for first-party components.
2. **Symlink or bind-mount** specific paths from the image into the writable area. Workable when the write targets are few and known.
3. **overlayfs** with the image as `lowerdir` and a per-component writable `upperdir`. This works, and it is a real cost: the `upperdir` is outside the signed image, so Invariant 4's integrity guarantee no longer covers the component's effective code (§9.1). Permitted only as a documented compatibility shim for third-party or Builder-installed components, never for first-party ones.

There is no fourth option. This limitation is inherent to read-only images and does not go away with a better format.

### A.5 Operational overhead

One loop device and one mount per resident component. Dozens of concurrent mounts is ordinary on Linux; hundreds warrants checking loop-device limits and per-mount kernel memory. The idle-unmount design keeps the resident count low by construction, which is the point — but the ceiling should be measured, not assumed.

---

## Appendix B (Informative) — Image Format Selection: EROFS vs SquashFS

### B.1 Comparison

| Dimension | **EROFS** | **SquashFS** |
|-----------|-----------|--------------|
| **Compression unit** | Fixed-size **output** blocks — compressed data is packed so that satisfying a small read touches a bounded amount of physical I/O | Fixed-size **input** blocks (default 128 KiB, up to 1 MiB) — a 4 KiB read may require decompressing the whole enclosing block |
| **Random-read behaviour** | Better by design; the format was built for it | Read amplification on small random reads, proportional to block size |
| **Mixed compressed + uncompressed in one image** | **Yes** — supports uncompressed ("plain") extents alongside compressed ones, and `mkfs.erofs` exposes per-file compression hints (path-pattern driven algorithm/level, or none). Verify the exact flag name and semantics against the pinned `erofs-utils` version. | **No per-file control.** `mksquashfs` compression switches are image-wide. The workaround is to split a component into two images (compressed code, uncompressed assets), which doubles mounts and loop devices per component. |
| **Production precedent** | Android uses EROFS for read-only system partitions; also used for container image layers | Very long history across live media, embedded systems, and appliance images |
| **Availability** | Newer. Algorithm support was added incrementally — LZ4 first, then LZMA, DEFLATE, and **zstd most recently**. zstd-on-EROFS therefore requires a **recent** kernel. | Effectively universal in Linux kernels; zstd support has been present for years in both kernel and `squashfs-tools` |
| **Build tooling** | `erofs-utils` — capable, less ubiquitous | `mksquashfs` — simpler, extremely well-known, easy to make deterministic |

### B.2 Recommendation: EROFS primary

**Reasoning, in priority order:**

1. **Per-file compression decisions require mixed extents in one image.** §4.3 and Appendix C are not optional refinements — they are the core of the policy. A Media station must ship uncompressed audio next to compressed UI code. EROFS does that inside a single image. SquashFS forces the decision up to whole-image granularity, meaning either the wrong answer for half the content or two images per component. **This alone decides it.**
2. **Random-read profile.** Components are demand-paged: executables and shared libraries fault in sparsely. EROFS's fixed-output-block design bounds the amplification that a 128 KiB SquashFS input block imposes on a 4 KiB fault.
3. **Precedent at exactly this workload.** Android's read-only system partition is the same problem — a large, immutable, demand-paged code and asset tree on mobile flash.

### B.3 Fallback: SquashFS

Use SquashFS where the shipped kernel lacks EROFS with the chosen algorithm. This is a live concern, not hypothetical: [PLATFORM-AND-KERNEL.md](./PLATFORM-AND-KERNEL.md) specifies a **distro LTS kernel base**, and an LTS kernel may predate EROFS's newer algorithm support. The kernel config for each target SHALL be verified rather than assumed.

Two honest consequences of the fallback:

* **Per-file granularity is lost.** On SquashFS the compression decision degrades to per-image, so the component must either accept one answer for all its content or ship split images. Appendix C's classification still applies — it is just enforced at a coarser boundary.
* **A different algorithm may be the right fallback** on an older kernel: EROFS with LZ4 (weaker ratio, very fast decompression) can beat SquashFS with zstd on a CPU-constrained device. Which fallback wins is a benchmark question (Appendix D), not a preference.

### B.4 Compression ratio expectations (estimates — not promises)

| Content | Expected zstd ratio | Confidence |
|---------|--------------------|------------|
| Text, source, JSON/YAML config, HTML/CSS/JS | ~5–10x | General experience; high variance with content |
| Mixed native binaries and assets | **~2.5–3.5x** | General experience |
| Already-compressed media (MP3, JPEG, MP4, WOFF2) | ~1.0–1.05x | Effectively nothing |

**These are estimates requiring measurement, not promises.** No Sandbox component has been built into an image and measured. Ratio depends on content mix, zstd level, block size, and whether a shared dictionary is used. Any planning that treats these numbers as commitments is misusing them. The first deliverable of P0 (§10.3) is to replace this table with measurements.

---

## Appendix C (Informative) — Compression Classes by Component Content

Classification is by **content**, not by component name — most components contain more than one class, which is why per-file control (Appendix B) matters.

| Class | Typical content | Policy | Reasoning |
|-------|-----------------|--------|-----------|
| **Text / code / config heavy** | Docs and Marketplace station code, Mail and Social UI, Shell chrome, JS/HTML/CSS bundles, JSON schemas, locale files | **Compress** | High ratio (text often 5–10x, unmeasured). Read once at startup then served warm from page cache. Small working set, so the decompression tax is paid once per boot-ish, not continuously. Clear win. |
| **Already-compressed payloads** | Media station audio (MP3, FLAC, AAC, Opus), Video assets, images (JPEG, PNG, WebP), WOFF2 fonts, bundled archives | **Uncompressed extents** | Entropy already removed — near-zero size gain. CPU cost on every read, forever. And block compression destroys cheap random seek: reaching an arbitrary offset requires decompressing the enclosing block, so **scrubbing a track, gapless playback, and random seek all get slower**. Net loss on both axes. **This is the obvious mistake and it must not be made.** |
| **Native binaries and shared libraries** | Compiled component binaries, `.so` files, runtime engines | **Compress only with measurement** | Moderate ratio (~2–3x, unmeasured), but demand-paged with sparse random access — this is the class where read amplification hurts most, and where the EROFS-vs-SquashFS choice matters most. Compressible in principle (Android does it); requires per-device-class measurement before committing. |
| **Memory-mapped random-access data** | Conduit model weights, prebuilt databases, mmap'd index files | **Uncompressed extents** | Random 4 KiB faults into compressed blocks are pathological. Excluded under §4.3. |
| **Mixed (most real components)** | Practically every station: code + assets + a few large binaries | **Per-file decision inside one image** | The reason EROFS is recommended. The unit of decision is a file (or a path pattern), not an image. |

**Worked example — the Media station.** Its UI code, templates, and configuration belong in the compressed class. Its bundled audio and artwork belong in uncompressed extents. Shipping the whole station compressed would save almost nothing (the assets dominate the byte count and are incompressible) while making playback seek slower. Shipping the whole station uncompressed would waste the easy win on its code. **One EROFS image, two extent policies** is the correct answer, and it is only expressible because the format supports both. (Media has no ratified spec — see §4.3 — so this example rests on an assumption about its asset layout.)

---

## Appendix D (Informative) — Device-Class Policy and the Footprint Decision Benchmark

### D.1 Why there cannot be a global setting

Compression trades **CPU for I/O**. Whether that trade wins depends entirely on which of the two is scarce, and Sandbox OS targets device classes where the answer is opposite:

| Device class | Bottleneck | Expected policy | Reasoning |
|--------------|-----------|-----------------|-----------|
| **Desktop / laptop, fast NVMe, CPU sometimes throttled** | CPU | **Prefer uncompressed** for binaries; compress only high-ratio text | NVMe can deliver raw bytes faster than a throttled core can decompress them. Compression makes cold reads **slower** here. Footprint pressure is also lowest on this class. |
| **Budget phone / tablet / Pi, eMMC or SD** | I/O | **Compress** | I/O is the bottleneck; fewer bytes read means less waiting. Compression is expected to be **both smaller and faster** on this class. This is the case the design is really for. |
| **Thermally or battery constrained (any form factor)** | Power and sustained clocks | **Compress selectively** — high-ratio text yes, large binaries with care | Decompression costs energy on every cold read, and sustained decompression can provoke throttling, which then slows everything. Favour classes where bytes-avoided are large relative to CPU spent. |
| **Small-disk devices where footprint is the binding constraint** | Capacity | **Compress, accepting a latency cost** | If the inventory does not otherwise fit, a measured latency regression is the price. State the trade explicitly rather than pretending it is free. |

Because these conclusions conflict, the compression policy SHALL be chosen **per device class at image build or install time** (Invariant 8), and recorded in build metadata.

### D.2 The Footprint Decision Benchmark

Do not assert a default. Measure this, per device class, on a reference device:

| # | Measurement | Method |
|---|-------------|--------|
| 1 | **Raw cold-read throughput** of the uncompressed image — sequential and 4 KiB-random | Drop caches before each run; report both |
| 2 | **Compressed cold-read throughput** of the same content as a compressed image — sequential and 4 KiB-random | Identical content, identical access pattern, caches dropped |
| 3 | **Single-core decompression throughput** on the target SoC, at the candidate algorithm and level | Isolates the CPU side from storage |
| 4 | **Energy per GiB read**, both variants | Matters on the battery-constrained class; often the deciding factor where 1 and 2 are close |
| 5 | **Mount + verification latency** for the compressed image | The one-off cost in Appendix A.2 |
| 6 | **On-disk size**, both variants | The benefit side of the trade |

**Decision rule.** Compress a class on a device class when either:

* **(2) ≥ (1)** for the access pattern that class actually exhibits — compression is free or better; or
* footprint is the **binding** constraint and the regression in (2) and (5) is within a latency budget stated in the governing ADR.

Otherwise ship uncompressed extents.

**Nothing above has been run.** No default is asserted anywhere in this document, and none should be written into a build until this benchmark has output. The benchmark is named here so that the decision has an owner and a method instead of a preference.

### D.3 What this does *not* license

This section does **not** support any claim that Footprint makes Sandbox OS fast. Compression can improve cold-read throughput **on I/O-bound media only**, and can degrade it elsewhere. The universally defensible claim is the footprint reduction. Any performance statement in downstream documents must carry either a citation or an explicit "unmeasured, requires benchmarking on target hardware."

---

## Appendix E (Informative) — Rejected Alternative: Compress-on-Idle

**The idea:** keep a component decompressed while in use, recompress it when it goes idle.

**Rejected.** Invariant 6 makes the rejection normative. Recorded here so it is not re-proposed.

| Objection | Detail |
|-----------|--------|
| **Write amplification** | Every idle transition rewrites the component's entire payload — potentially hundreds of MiB per component. A permanently-compressed read-only image writes those bytes **once, at build time.** The recompression cycle writes them repeatedly for the life of the device, in exchange for nothing. |
| **Flash wear** | NAND has finite program/erase cycles. A timer-driven recompression loop across the whole built-in inventory is a mechanism for consuming that budget on a device the user cannot replace the storage in. On the budget phones this design exists to serve, that is actively harmful. |
| **CPU and power on every transition** | Compression is far more expensive than decompression. Paying full compression cost on each idle transition burns battery precisely when the user has stopped interacting — the moment the device should be quiescent. |
| **Peak space is worse, defeating the goal** | During either transition both representations must exist. Peak requirement approaches uncompressed + compressed size — *more* than either steady state. A scheme adopted to fit into small storage would need the most space at the worst moment. |
| **Corruption window** | Power loss mid-recompress leaves a partially-written image. Recovery requires either a redundant copy (more space) or re-provisioning (worse). A read-only image has no such window: it is never written after build. |
| **Breaks the signed-image trust model** | Every recompression produces new bytes, which invalidates the image signature and any `dm-verity` / `fsverity` measurement over it. Re-establishing trust would mean either signing on-device (putting a signing key on the device, unacceptable) or abandoning at-rest verification. This directly contradicts [BUILT-IN-SPREAD.md](./BUILT-IN-SPREAD.md) §6.4 Cryptographic Integrity and §9.1 here. **This objection is fatal on its own.** |
| **Zero benefit over the accepted design** | The steady-state idle footprint of compress-on-idle equals that of a permanently-compressed image. Every cost above is paid to reach a footprint that is already available for free. |

**The insight worth keeping from the original idea:** the *idle* state should be cheap. That is correct, and it is what this design delivers — but the mechanism is *never decompressing on disk in the first place*, plus unmounting when idle, not cycling between two on-disk representations.

---

## Appendix F (Informative) — Implementation Status (v0)

| Area | Status |
|------|--------|
| Footprint runtime / mount policy | **Not shipped.** No component in any Sandbox tree exists. |
| Per-component images | **Not built.** No component has ever been packaged as an image. |
| Image signing / verification chain | **Not wired.** Ed25519 and `dm-verity` appear in [ONBOARDING-BUILDING-BLOCKS.md](./ONBOARDING-BUILDING-BLOCKS.md) as available parts, not as integrated platform behaviour. |
| Automount units / idle policy | **Not written.** |
| Compression classification of any component | **Not done.** Appendix C is a proposed taxonomy, not an audit of real content. |
| Footprint Decision Benchmark | **Not run.** No device measured. No numbers exist. |
| Log retention policy | **Not configured.** No ceiling value chosen; no ADR. |
| Spread per-component transfer | **Not specified.** Observation only (§6.3). |
| `engineering/footprint/` | **Does not exist.** |

Per [BUILT-IN-PLATFORM.md](./BUILT-IN-PLATFORM.md) §"Non-Goals" and the repository's **Honest status** principle: this document states an intended design. It does not describe running code, and it should not be cited as evidence that any of this works.

---

## Revision History

| Version | Date | Summary |
| --- | --- | --- |
| 0.1.0 | 2026-07-30 | Initial **Proposal** draft. One read-only compressed image per component; mount-on-demand with reference-gated idle unmount; per-file and per-device-class compression policy with a named benchmark; explicit "when not to compress" exclusion list; compress-on-idle rejected as a binding invariant; writable state and log retention separated from compression; honest limits section. Nothing implemented, ratified, or measured. No ADR assigned. |
