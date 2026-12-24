# Engineering Ideas Backlog

This backlog preserves ideas discussed before they become active implementation
projects.

The list is intentionally larger than the active work queue. The operating rule
is to keep at most one or two implementation-heavy projects active at the same
time.

**2026-11-26 source-only reconciliation:** Fedora installer preflight [#31](https://github.com/wojko6/fedora-workstation-setup/issues/31) is no longer just a candidate coding task: [Draft PR #70](https://github.com/wojko6/fedora-workstation-setup/pull/70) exists, remains unmerged, and its exact HEAD `3340d9fd` has a [successful static CI run](https://github.com/wojko6/fedora-workstation-setup/actions/runs/45628171780). This is isolated implementation evidence, not physical restore acceptance. Graphite/KDE stays within the Fedora implementation repository; no duplicate implementation project or change to Fedora 45/KDE restore HOLD. Offline macOS/XNU research [Draft PR #7](https://github.com/wojko6/engineering-ideas/pull/7) remains parked, unmerged, with no boot or deployment approval. Earlier Nov 24 prioritization below remains historical; the one-or-two-heavy-project rule still applies.

## 2026-12-23 portfolio reconciliation

The 21 December decision limits active implementation to two existing workstreams, tracked in their respective project repositories. This backlog does not activate new projects. OpenXplorer Fedora R5 is the recorded local maintenance baseline; general deployment and rollback qualification remain HOLD/NOT_TESTED. Graphite Resume Studio 1.0 remains in maintenance, Graphite Desktop deferred, Graphite Finder discontinued, RouterCloud and local AI paused. See the [Fedora workstation status](https://github.com/wojko6/fedora-workstation-setup/blob/main/PROJECT-STATUS.md). The XNU offline research [#7](https://github.com/wojko6/engineering-ideas/pull/7) is merged documentation/research, not approval for boot or implementation. No new project activation or qualification; subsequent changes require a separate user decision.

## 2026-12-13 historical project status reconciliation

| Project | Current status | Boundary |
| --- | --- | --- |
| OpenXplorer Fedora R4.2 | **Maintenance** | Local installation and bounded context-menu acceptance confirmed. No general deployment or R4.2 rollback qualification. [Fedora status](https://github.com/wojko6/fedora-workstation-setup/blob/main/PROJECT-STATUS.md) |
| Graphite Resume Studio 1.0 | **Maintenance for the released baseline; candidate qualification ongoing** | No new candidate deployment or publication approved. |
| Graphite Desktop / Graphite Finder | **Deferred / discontinued respectively** | No resumption authorized. |
| RouterCloud | **Paused; open issues retained** | Backend #235 and Android #4 remain open; no deployment promotion. |
| Graphite Local AI | **Paused** | Existing implementation and qualification HOLD. |

The December 8 table below remains a dated snapshot for historical decisions and unaffected project items. This update does not activate new projects.

## 2026-12-08 historical project status reconciliation

| Project | Current status | Evidence or next checkpoint |
| --- | --- | --- |
| OpenXplorer 2.0.29 Fedora r3 | **Maintenance** | Bounded local deployment and directory-handler migration accepted. Wider deployment remains on hold. [Fedora project status](https://github.com/wojko6/fedora-workstation-setup/blob/main/PROJECT-STATUS.md) |
| Graphite Resume Studio 1.0 | **Maintenance** | Version 1.0.0 tagged and local acceptance recorded. |
| Graphite Desktop | **Deferred by operator** | Pause cross-toolkit visual unification. Revisit when the operator decides to resume. |
| Graphite Finder | **Discontinued** | Superseded by OpenXplorer. [Fedora checkpoint](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/WORKLOG-2026-12-07.md) |
| Fedora App Update Hub | **Lab / deployment on hold** | Read-only preflight completed. Next checkpoint is an isolated install, start and rollback rehearsal. |
| RouterCloud | **Open engineering work** | [Backend security and stability #235](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/235) and [Android sync integrity #4](https://github.com/wojko6/routercloud-android/issues/4) remain open. |
| Fedora Disaster Recovery | **Open / restore on hold** | [#32](https://github.com/wojko6/fedora-workstation-setup/issues/32) tracks the controlled restore. Installer preflight [PR #70](https://github.com/wojko6/fedora-workstation-setup/pull/70) remains an unmerged draft. |
| ASUS Edge Gateway | **Open recovery and security work** | [Recovery #129](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/129) remains open. The defensive audit is at the planning stage. |
| Homelab Control Center | **Source integrated / pilot pending** | Optional Fedora-only V0.4 source merged in [PR #318](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/318). [Pilot #314](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/314) remains open. |
| NectarLink | **Evaluation candidate** | [Upstream v0.1.6](https://github.com/thtbee/nectarlink/releases/tag/v0.1.6) is available. Local qualification remains pending. |
| Local AI and agents | **Supervised lab qualification** | The December 7 checkpoint below records the bounded tests. Production remains on hold. |

Graphite Dubbing Studio and NET-002 retain their prior planning status pending
confirmation from their owning sources. The November 30 review below is a
historical snapshot. Its OpenXplorer priority was superseded by the December 7
local acceptance. [Fedora PR #77](https://github.com/wojko6/fedora-workstation-setup/pull/77)
was merged on December 1 as a documentation checkpoint.

## 2026-12-07 checkpoint — Local agent architecture and supervised document operations

**Status:** bounded laboratory qualification. Supervised document operations validated within the tested scope. Autonomous document editing failed qualification. Production deployment HOLD.

### Component responsibilities

- T3 Code and ORCA serve as alternative agent clients.
- OpenCode provides agent execution, context management and tool orchestration.
- llama.cpp provides local model inference.
- Standard and fast inference profiles share the same inference server and model. They do not represent independent agents or models.
- WordCraft provides document operations through CLI and MCP.
- Graphite Document Adapter (GDA) is a separately qualified deterministic control layer under development, not an approved production integration.

### Operator-reported laboratory results

- Read-only document inspection, deterministic CLI editing and direct MCP editing passed within the tested scope.
- Guided document editing in thinking mode passed.
- Original document integrity was preserved.
- A dedicated document agent substantially reduced initial context consumption and exposed a smaller tool catalog.
- The non-thinking inference profile passed its runtime checks and improved response times in individual trials.
- Fast guided editing remained PARTIAL. Successful document validation did not establish exact output equivalence.
- Autonomous document editing failed qualification, including a resource-exhaustion event. Runtime recovery passed.
- Long-running stability, multi-agent operation and comprehensive runtime permission isolation remain unqualified.

These are operator-reported laboratory observations, not an independent security audit or generalized performance benchmark.

### Deterministic document architecture

Continue qualification of the Graphite Document Adapter with explicit operation validation, source protection, restricted filesystem access, independent output verification, bounded retries and fail-closed behavior.

The language model must not be the sole authority for declaring operation success or granting permissions.

### Security and promotion gates

- Supervised document operations: PASS_LIMITED.
- General model autonomy: PARTIAL.
- Autonomous document editing: FAIL.
- Runtime permission isolation: PARTIAL.
- Independent audit: PENDING.
- DOCUMENT_EDIT_GATE: HOLD.
- IMPLEMENTATION_GATE: HOLD.
- PRODUCTION_GATE: HOLD.
- Production security: HOLD.
- Deployment: HOLD.

Raw evidence, private configuration and detailed diagnostic records remain in the private laboratory.

No production migration, remote access, expanded permissions, autonomous deployment or backend replacement is authorized by this checkpoint. Existing project priorities and laboratory qualification requirements remain unchanged.

## 2026-12-06 idea capture — GAA.05: Magnitude inference backend (not activation)

**Status:** parked / candidate for a separately approved laboratory comparison. Retain the qualified llama.cpp baseline and existing T3 Code, OpenCode and WordCraft MCP workflows. This is not a new implementation project or a backend migration.

- Upstream: [Magnitude](https://github.com/magnitudedev/magnitude), Apache-2.0; [CLI 0.3.19](https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev%2Fcli%400.3.19), published December 6, 2026. Release notes include VRAM exhaustion and bounded graph-cache fixes. Upstream describes GPU/RAM/SSD expert streaming for sparse MoE, hardware-specific kernel tuning, speculative decoding and shared prefix caches. Performance and resource benefits on the target laptop remain unverified.
- [Hardware](https://github.com/magnitudedev/magnitude/blob/main/docs/hardware.mdx), [models](https://github.com/magnitudedev/magnitude/blob/main/docs/models.mdx), [Linux](https://github.com/magnitudedev/magnitude/blob/main/docs/installation/linux.mdx), [OpenCode](https://github.com/magnitudedev/magnitude/blob/main/docs/integrations/opencode.mdx) and [API](https://github.com/magnitudedev/magnitude/blob/main/docs/api/overview.mdx): documented Ampere CUDA support, RPM and headless CLI, in-place discovery of supported GGUF files, OpenAI-compatible inference and OpenCode v2 integration. Documented context floor of 32K may constrain a 6 GB VRAM / 16 GB RAM laptop. Automatic connection can change OpenCode configuration; prefer a separate manually scoped test configuration. CLI auto-update and model/drafter downloads must be controlled.

### Proposed GAA.05 qualification (separate approval required)

- **A — provenance:** pin release artifacts, verify SHA-256, inspect dependencies, licensing and update behavior; no system RPM installation during screening.
- **B — inventory:** hardware probe, supported families and discovery of existing GGUFs without copying or downloading models. Verify exact model architecture, quantization and effective context; do not assume Qwen3.5 9B or Qwen4 35B-A3B compatibility.
- **C — dense baseline:** compare the existing Qwen3.5 9B reference GGUF with llama.cpp using frozen prompts, identical supported context, quantization, generation settings and tool budgets. If context or other settings cannot be matched, label the comparison non-equivalent and retain separate results.
- **D — MoE comparison:** only if compatible existing weights are available, compare Qwen4 35B-A3B with Strata. Its existing proprietary-format model files are not assumed reusable. No additional large model download authorized.
- **E — agent compatibility:** isolated synthetic OpenCode v2/T3 Code and WordCraft MCP tests; validate tool arguments, structured results, independent artifact checks, access boundaries and failure handling. Do not overwrite the qualified project configuration.
- **F — resource and closure:** sequential runs; measure cold/warm first-token latency, prefill/decode speed, RAM, VRAM, swap, memory PSI, disk I/O, responsiveness, and cleanup. Use predefined resource stop conditions and preserve failures. Record speculative decoding separately and distinguish engine estimates from measured results.

**Promotion gate:** repeatable measured improvement without quality, security or resource regressions; independent review and clean rollback. Local-only access, no expanded permissions, no new spending, no system changes, no automatic integration or production deployment authorized by this capture. Existing priorities and the one-or-two-heavy-project limit remain in force. GAA.05=NOT_STARTED; deployment HOLD.

## 2026-12-06 checkpoint — Graphite Local AI and Office integration

**Status:** bounded laboratory qualification; deployment HOLD.

- One-click KDE launcher for the local AI runtime and T3 Code, with observed automatic resource cleanup.
- WordCraft 0.20.1 integration through OpenCode 2.4.5 and MCP.
- Validated DOCX creation, text formatting, paragraphs, tables, document inspection, targeted editing and PDF export.
- Six out of six tested MCP file-access boundary checks passed.
- Targeted table modification preserved all 11 unaffected cells and the inspected document structure and styles.
- PDF export preserved all 12 table cells.
- Office evidence manifest: 56/56 entries verified; 260 verified manifest entries across successive local AI laboratory stages, not necessarily unique files.

**Limitations:** tool invocation loops, incorrect generated table data, instruction violations and false success reporting were observed. Some successful tasks required operator intervention. Model autonomy remains PARTIAL.

**Proposed next steps:** reusable office procedures, deterministic tool routing, loop prevention and independent result validation. Prefer existing interfaces over custom GUI development.

Independent audit PENDING. Production security and deployment HOLD. No expanded permissions or production migration approved.

## 2026-12-06 checkpoint — T3 Code local-agent pilot (bounded validation)

**Status:** completed laboratory pilot; functional qualification PASS_LIMITED,
production deployment HOLD. This supersedes the parked status of the T3
concept below for the completed pilot only.

- Architecture: T3 Code 0.1.14 → OpenCode 2.4.5 → local llama.cpp API →
  Qwen3.5 9B Q4_K_M, 16K context, RTX 3060 Laptop 6 GB.
- Operator-reported functional qualification: 10/10 categories on a small
  synthetic project, including file reading, code analysis and editing,
  test execution, regression repair and read-only Git analysis.
  Independent operator tests: 8/8; injected regression changed 6/8 to 8/8
  after agent repair, with exact baseline restoration.
- Final controlled cleanup and evidence manifests passed; 204/204 manifest
  entries across the broader local AI lab, not necessarily unique files.
  Raw evidence remains with the local implementation lab.
- Package integrity matched release metadata; this is not independent
  binary-signature verification. Functional trials were not fully
  system-isolated; external network inactivity, production permission
  boundaries, large-repository reliability and general Codex equivalence
  remain unverified.
- Prefer T3 Code as the experimental client; defer a custom GUI. Keep
  model selection provisional and general-assistant capabilities separate.
  No production migration, remote access or expanded agent authority
  is approved. Independent audit PENDING; deployment and production
  security HOLD. Existing project priorities remain unchanged.

## 2026-12-05 idea capture — T3 Code as a unified AI-agent workspace (not activation)

**Status:** concept / parked. Evaluate [T3 Code](https://t3.codes/) as a possible unified workspace for existing coding agents and, separately, a client integration for Graphite AI Assistant. This is not a migration decision or a new implementation project.

- **T3.01 — read-only screening:** verify pinned upstream release, license, Linux x86_64 packaging, integrity/provenance, supported Codex and Claude Code integrations, OpenCode adapter and custom-provider support. Verify mobile/remote supervision, Git/worktree features and permissions rather than assuming platform parity. Existing subscriptions and provider limits remain in force; no new spending is authorized.
- **T3.02 — bounded Fedora/KDE pilot (separate approval required):** compare the desktop client against existing CLI workflows using a disposable synthetic Git repository. Measure idle and active RAM, CPU, startup, GPU memory where relevant, and cleanup. Test session isolation, explicit approvals, diff review and worktree integrity. Keep existing clients and configurations unchanged.
- **T3.03 — optional local-model path:** evaluate T3 Code → OpenCode → local OpenAI-compatible inference API → qualified Qwen or another interchangeable model. Compatibility, streaming, tool calling, context limits and structured-output reliability are unverified. A short-context conversational model is not yet a qualified coding agent. Consider [Local Studio](https://github.com/sybil-solutions/local-studio) only as a separate upstream comparison; verify its current status and provenance.
- **Security boundary:** default to local-only access, least privilege and synthetic fixtures; no automatic shell execution, privileged actions, cloud transfer, exposed inference endpoint or remote access without separately reviewed authentication, authorization and operator consent.
- **Promotion gate:** demonstrate reliable agent integration, independent task validation, clean rollback, acceptable memory overhead on constrained hardware and no regressions in existing workflows. Prefer reuse over a custom frontend only if the evidence supports it. Keep general assistant UX, durable memory and coding-agent orchestration as distinct concerns.

Relates to the December 1 Graphite Desktop Agent and reusable local-model qualification concepts; operational evidence remains with the owning implementation lab. Preserve current project priorities and the one-or-two-heavy-project limit. No installation, migration, fork, additional download or production deployment is authorized by this capture.

## 2026-12-04 idea capture — ArtCraft upstream contribution evaluation

**Status:** parked / already installed on the Fedora workstation according to the operator; installed versions, packaging, licenses, runtime behavior and upstream contribution rules are not yet independently verified. This is a contribution-oriented evaluation, not a revival of the cancelled custom office-suite fork proposal or a new implementation project.

**Candidates:** WordCraft, PDFCraft and PhotoCraft. Motivation: [community review video](https://www.youtube.com/watch?v=rSidH_Nvegk); its issue counts and readiness estimates are third-party observations, not local validation.

- **AC.01 — read-only inventory:** identify installed builds, versions, package origins, official upstream repositories, licenses, contribution guidelines, existing Polish catalogs and relevant open issues/PRs. Check whether upstream accepts AI-assisted contributions before preparing any submission.
- **AC.02 — localization:** prioritize WordCraft (Polish UI, terminology, spell-check and diacritics) and PDFCraft (UI and availability of Polish OCR); PhotoCraft later (UI terminology, menus and tools). Compare existing catalogs against source keys and avoid duplicating active upstream work.
- **AC.03 — bounded Fedora/KDE Wayland tests:** use synthetic documents, PDFs and images only. Check tables, headers/footers and DOCX round-trip in WordCraft; page operations, forms, Polish OCR and PDF export in PDFCraft; layers, selections, masks and saving in PhotoCraft. Record exact versions, reproducible steps, expected/actual behavior and PASS/FAIL/NOT_TESTED. Compare launch time, memory, CPU/GPU usage and stability only under documented conditions.
- **AC.04 — upstream gate:** select small reproducible findings, respect each project's preferred translation workflow, obtain operator review, and submit only permitted, independently validated changes. No accepted upstream contribution is claimed until maintainers actually accept it.

Existing installations remove the need for a new installation phase, but do not establish readiness or compatibility. No upgrades, system changes, personal documents, public bug reports, forks or production migration are authorized by this capture. Preserve current OpenXplorer and other active priorities and the one-or-two-heavy-project limit.

## 2026-12-01 idea capture — AI, GPU research and recovery (not activation)

Six research directions from the December 1 discussions. These are additions
to the incubator, not six new implementation projects. Preserve the November
30 delivery priorities and the one-or-two-heavy-project limit. No new spending,
system changes, downloads, driver installation or production promotion are
authorized here.

### 1. Graphite Desktop Agent — supervised local AI (resume earlier work)

- **Status:** proposed continuation of an existing local prototype; deployment HOLD.
- **Background:** the [November 3–5 supervised GUI boundary](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/blob/main/docs/design/local-qwen-supervised-gui-2026-11-03.md)
  documents the Qwen 4B prototype, through v0.12.29. The local GUI source is not
  published there. Its limited executor and the separate C.63/C.64 research
  agent have distinct authority boundaries.
- **MVP:** recover and audit the existing local source; add a replaceable
  Bonsai backend; compare it with Qwen using identical synthetic tasks.
  A deterministic task router validates typed tool calls, applies allowlists,
  checks scope and obtains single-use operator consent for bounded mutations.
  Verify results independently and retain an audit trail. Treat model output,
  logs, screenshots and file contents as untrusted.
- **Later research:** optional image-input support using a compatible vision
  projector, if available for the pinned model/runtime; qualify memory,
  visual grounding and UI accuracy independently. Prefer application APIs,
  D-Bus and accessibility interfaces (AT-SPI) over coordinate-based clicks;
  evaluate Wayland portals and consent in a disposable session. Integrate
  with Finder/OpenXplorer and other Graphite applications only after adapter
  qualification. Keep cloud transfer opt-in; no unrestricted shell, sudo,
  router operations or input injection.
- **Promotion gate:** source provenance, baseline parity, adversarial tests
  of tool and approval boundaries, repeatable task success, safe rejection
  of unauthorized requests and explicit review. No authority expansion now.

### 2. Graphite Agent Benchmark — reusable local-model qualification

- **Status:** concept; existing BONSAI LAB evidence is a starting point,
  not a production or broad quality certification.
- **Candidate:** [Ternary Bonsai 2.5 27B GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)
  on the existing single-GPU laptop; retain Qwen 4B as a smaller comparison.
  December 1 operator-reported benchmark: 15/15 execution and simple sanity
  checks, 12/15 cgroup peak samples, 8K configured context; Q8 KV cache is a
  provisional working candidate, Q4 KV cache a long-context candidate.
  Host swap changed after round two; same-environment reproducibility is
  partial. GPU offload differs by cache mode and host file cache is not
  independently controlled. No general agent-quality conclusion follows.
- **MVP:** complete comparable repeated measurements and assess F16/Q8/Q4
  cache quality. Freeze fixtures, environment, seed, tool and time budgets;
  use independent hidden tests, exact diffs and failure classifications.
  Proposed GA.01–GA.10: logic fix, compile fix, function implementation,
  regression tests, multi-file edit, log diagnosis, behavior-preserving
  refactor, code-grounded documentation, small GUI task, multi-step repair.
  Compare correct completion, unauthorized actions, retries, latency and
  resource pressure, not token rate alone.
- **Later:** Claude Code and OpenCode adapters under identical permissions;
  Graphite Task Router with interchangeable backends, bounded retries and
  explicit consent for cloud transfer. Test 16K/32K context, MTP and GDN
  optimizations separately; no assumed support or speedup.
- **Promotion gate:** reproducible evidence, task-specific quality thresholds,
  isolation and failure containment. Keep operational evidence in the
  implementation lab; publish only sanitized summaries.

### 3. Graphite Dubbing Studio — local translation review

- **Status:** extension concept, not a new project or accepted pipeline.
- **MVP:** compare TranslateGemma 4B alone, TranslateGemma plus Qwen review,
  TranslateGemma plus Bonsai review, and Bonsai alone on the same permitted
  fixtures. Evaluate Polish fluency, meaning preservation, terminology,
  segment identifiers, timing constraints and hallucinated additions;
  use human acceptance before TTS or export.
- **Resource boundary:** schedule inference sequentially on the shared GPU;
  preserve original translation and reviewed revisions. Do not overwrite
  accepted segments or change the production pipeline for this experiment.
- **Promotion gate:** measurable improvement on independently reviewed
  examples, stable schema/segment mapping, bounded memory and latency, and
  reproducible rollback to the existing pipeline.

### 4. NVDRIVER LAB — alternative NVIDIA kernel driver

- **Status:** parked / upstream research watch; no host installation.
- **Candidate:** [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver),
  a Rust kernel-driver project. As reviewed December 1, the README reports
  physical Volta/V100 tests and offline validation for Ampere and other
  non-Volta architectures; the advertised V100 memory-clock/throughput gains
  are not evidence of equivalent RTX 3060 Laptop gains. Recheck upstream
  claims, issues and compatibility before any future trial.
- **MVP:** read-only source, provenance, licensing, ABI, firmware and
  security review; later isolated build and test-suite evaluation if
  separately authorized. Check kernel and userspace compatibility, hybrid
  graphics, KDE Wayland, power/thermal behavior, suspend/resume and CUDA.
  P2P unlocks have limited relevance to a single GPU; no increase in physical
  VRAM is implied.
- **Future experimental gate:** independent evidence for physical Ampere
  support, a verified recovery drill including boot/EFI, and a separately
  approved disposable environment with suitable GPU access. Compare
  identical Bonsai workloads against stock NVIDIA; include NVENC/NVDEC
  and desktop regressions if relevant. No live driver replacement, module
  loading, clock changes, security bypasses or stock-driver blacklisting.

### 5. Graphite Recovery System — restore-point experience

- **Status:** proposed UX and automation extension of
  [Btrfs Safe Change & Rollback](ideas/btrfs-safe-change-rollback/README.md)
  and [Disaster Recovery Drill Automation](ideas/disaster-recovery-drill-automation/README.md),
  not a separate operational recovery project.
- **MVP:** inventory existing snapshots and independent backups read-only;
  evaluate Snapper, Btrfs Assistant and Timeshift before building a frontend.
  Design explicit before/after points for risky DNF and driver changes,
  retention and free-space checks, user-readable history, and a fail-closed
  manual rollback procedure. Separate root and home recovery scope.
- **Recovery boundary:** Btrfs snapshots on the same disk are not independent
  backups. Separate boot and EFI partitions need coordinated preservation;
  retain matching kernel/initramfs/module state. Independent encrypted
  backups and recovery media are complementary. Test a disposable VM
  failure/restore cycle before automating transactions or considering
  GRUB snapshot boot integration. A successful snapshot alone is not
  proof of a bootable rollback.
- **Owner and gate:** Fedora [recovery #32](https://github.com/wojko6/fedora-workstation-setup/issues/32)
  owns operational restore; Fedora 45/KDE clean-room recovery remains HOLD.
  Proposed safety prerequisite for risky driver experiments, not approval
  to install tooling or change bootloader/snapshot policy.

### 6. NectarLink — Fedora/Android continuity and agent integration

- **Status:** parked / upstream candidate for controlled evaluation, not an
  installed or accepted replacement for KDE Connect.
- **Candidate:** [thtbee/nectarlink](https://github.com/thtbee/nectarlink);
  [v0.1.6](https://github.com/thtbee/nectarlink/releases/tag/v0.1.6), published
  December 1, 2026. Upstream declares Fedora-compatible RPM and AppImage,
  Android support, Polish localization, Qt Quick/Rust desktop UI, file and
  clipboard transfer, notifications, screen mirroring and optional Tailscale
  connectivity. Platform-specific capabilities require local qualification.
- **MVP:** inspect pinned release provenance, checksums, packaging and
  dependencies before a separately approved isolated desktop/Android test.
  Start with synthetic files and minimal permissions; compare pairing,
  local transfer, disconnect/reconnect, revocation and resource use with
  KDE Connect and existing tools. Keep existing applications unchanged.
- **Agent research:** [documented MCP, CLI and local HTTP interfaces](https://github.com/thtbee/nectarlink/blob/main/docs/agents/README.md)
  could provide a future adapter for Graphite Desktop Agent/Bonsai. Start
  with read-only synthetic device status, scoped permissions and bounded
  calls; verify denial, confirmation, revocation and untrusted-content
  handling independently. Do not equate an agent token with a sandbox.
- **Security boundary:** review the [upstream security model](https://github.com/thtbee/nectarlink/blob/main/docs/technical/security-model.md).
  QUIC/TLS and per-device controls are upstream claims, not local audit
  findings. Linux identity keys rely on file permissions; inspect at-rest
  protection, default feature permissions, optional telemetry, update
  behavior, relay paths and firewall changes. No real messages, contacts,
  clipboard secrets or personal files in initial tests. No Play Protect
  bypass, elevated Android debugging, remote commands, input control,
  PAM changes or automatic installer execution authorized by this entry.
- **Promotion gate:** verified packaging, minimal network exposure,
  reproducible functionality on Fedora/KDE Wayland and Android, independent
  permission-boundary tests and explicit approval before enabling any
  sensitive capability or agent integration. No separate fork or paid
  service required for the proposed evaluation.

All six entries are research or extension proposals. Existing OpenXplorer and
Dubbing Studio work stays in its implementation scope. No additional heavy
project is activated by this capture.

## 2026-11-30 maintenance review — current priority, not deployment approval

- **Active delivery priority:** OpenXplorer/Graphite KDE integration in the Fedora project. [Draft PR #77](https://github.com/wojko6/fedora-workstation-setup/pull/77) records GF.03B.8 accepted LAB baseline (8/8 operator GUI), GF.04A read-only audit and GF.04B packaging 17/17 with stubs. GF.04C real private D-Bus NOT_STARTED. GF.04D VM, GF.04E coexistence, and individually gated switch/rollback qualification follow. Production migration remains after GTK4/Motion and final optimization. Qt pilot deferred; no new implementation repository.
- **Maintenance priority:** Fedora installer [#70](https://github.com/wojko6/fedora-workstation-setup/pull/70) remains draft/unmerged; HEAD `a27cc90e` static [CI passed](https://github.com/wojko6/fedora-workstation-setup/actions/runs/45781514263) but GitHub reports not mergeable. Inspect integration conflict before any merge, retain restore HOLD. Do not equate static CI with physical replay.
- **Operational safety backlog:** Fedora [#32 recovery](https://github.com/wojko6/fedora-workstation-setup/issues/32), [#30 secret scanning](https://github.com/wojko6/fedora-workstation-setup/issues/30); ASUS [#129 recovery](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/129), [#235 RouterCloud privilege audit](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/235), and Android [#4 sync integrity](https://github.com/wojko6/routercloud-android/issues/4). Proposed next maintenance review, not new implementation authorization.
- **Parked:** Graphite Software Center concept published via [#10](https://github.com/wojko6/engineering-ideas/pull/10); no implementation started by this review. macOS/XNU and other desktop concepts stay parked. One-or-two-heavy-project limit applies.
- **Repository hygiene:** review docs-only drafts, use small source-only updates, record fork divergence separately, never blindly sync downstream code or claim a merged fork is a deployed build.

## 2026-11-24 review — proposed prioritization, not activation

Keep the existing one-or-two-heavy-project limit. Prefer completing existing
implementation work before opening new projects. The following is a review
proposal, not a replacement for the queue or permission to deploy.

- **Graphite / reproducible Fedora KDE:** prioritize a shared design language,
  toolkit-specific adapters, exact-version validation and a clean-room restore.
  Preserve the historical GNOME profile. The Fedora implementation repository
  and its [#12](https://github.com/wojko6/fedora-workstation-setup/issues/12),
  [#13](https://github.com/wojko6/fedora-workstation-setup/issues/13),
  [#50](https://github.com/wojko6/fedora-workstation-setup/issues/50) own the
  execution work. The design-audit concept supplies a method, not a second
  implementation.
- **Workstation management:** consider a shared modular architecture for System
  Drift Detector, Upgrade Readiness, Btrfs Safe Change & Rollback, DR Drill
  Automation, Localization Audit and Health Dashboard. Start with read-only
  drift classification; reuse evidence and avoid duplicate sources of truth.
  Recovery and mutation automation remain gated by independently validated
  manual procedures. Localization stays need-driven; dashboard is a consumer
  of existing checks. No new implementation repository is proposed.
- **ASUS Edge:** retain Policy Model v3 and isolated packet-level tests as a
  bounded MVP; do not expand the production router or lift any HOLD. Black Box
  belongs to the existing [HCC/Black Box work](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/304);
  RouterCloud Android sync integrity belongs to its existing tracker.
- **Candidate first repository-only coding task:** Fedora
  [#31](https://github.com/wojko6/fedora-workstation-setup/issues/31)
  (installer preflight/check mode), with isolated tests and review before
  merge. Other candidate tasks are Fedora #29/#30/#33, ASUS #254/#284/#327
  and Android #7–9, respecting existing prerequisites and gates.
- **Parked / event-driven:** Universal Tabs for GNOME is a candidate for
  retirement because KDE is now the reference desktop; no retirement decision
  yet. Tailscale Android DNS, GFN loss, telemetry and ad-blocking labs remain
  deferred until a concrete need. Raven and Stela/stambha remain research
  watches; no boot, installation or device modification authorized. LAN/Wi-Fi
  retains the deferred Fedora Live HE160 comparison.
- **Confirmed cancellation:** the separate custom office-suite fork proposal
  [Fedora #49](https://github.com/wojko6/fedora-workstation-setup/issues/49)
  was closed as NOT PLANNED. Prefer evaluating existing upstream applications
  rather than committing to a downstream fork. No PoC or package replacement.

Any agent-assisted implementation must produce portable source, tests and
documentation, use isolated environments and separate reviewable changes,
and not depend on continuing access to a particular hosted agent service.
No new tasks or deployments are authorized by this review.

## 2026-11-28 desktop concepts — parked, not activation

- [Graphite Software Center](ideas/graphite-software-center/README.md): unified
  inventory for RPM, Flatpak and explicitly registered applications; automatic
  version checks and notifications, never automatic update transactions.
  Driver downgrade, version locks and transaction safety are later gated work.
  Evaluate existing tools before building a new frontend.
- **Graphite Settings:** consider Windows 10/11-inspired categories, searchable
  sidebar and cards using existing KDE configuration modules where feasible.
  The [Fedora design standard](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/design/FEDORA-GRAPHITE-DESIGN-SYSTEM.md)
  remains the design owner; proposed direction and motion rules are recorded
  in [Fedora Draft PR #76](https://github.com/wojko6/fedora-workstation-setup/pull/76).
  Fedora first; LiberNT only a possible later portability target.
- **Sets-style grouping:** retain the historical [Universal Tabs concept](ideas/gnome-universal-tabs/README.md).
  Evaluate [Window Groups](https://github.com/eugene-lesnov/kwin-window-groups)
  and [HyprKwin](https://github.com/DGBooth/HyprKwin) on KDE before considering
  custom implementation. No installation or runtime validation yet; internal
  KWin API compatibility is a risk.

These entries do not change the execution queue, authorize installation or
open additional implementation projects. Prefer research and bounded tests
before using coding-agent resources.

## Now / finish before opening more work

### 1. LAN / Wi-Fi Performance & Latency Benchmark Lab

[Expanded concept](ideas/lan-wifi-performance-latency-benchmark/README.md)

Current status:

- Lenovo / RTL8852AE remains the validated 80 MHz reference;
- Acer / MediaTek MT7922 has a live-validated 160 MHz association and
  2402/2402 Mb/s PHY under strong-signal conditions;
- POCO F8 Pro has a live-validated 160 MHz association;
- the ASUS configured-vs-runtime 160 MHz discrepancy was isolated to a
  controlled `bw_switch_160` family test without permanently committing the
  temporary values.

Next measurement phase:

- run the same-server Acer 80 MHz vs 160 MHz iperf3 matrix;
- capture idle latency, jitter, packet loss and latency under load;
- repeat each accepted measurement enough times for a stable comparison;
- add POCO wired-vs-Wi-Fi measurements where useful;
- optionally compare GeForce NOW at 80 vs 160 MHz only as an application-level
  validation after the LAN benchmark is complete.

### 2. ASUS Edge Architecture Maturity Roadmap — MVP only

[Expanded concept](ideas/asus-edge-architecture-maturity-roadmap/README.md)

Do **not** attempt the whole roadmap at once.

Initial bounded MVP:

1. Policy Model v3 with explicit source / destination / service tuples.
2. Source-scoped exit-node forwarding at the local firewall layer.
3. Tailscale Grants ↔ local-firewall consistency checking.
4. Deployment manifest and running-state drift detection.
5. Kernel-level network namespace packet tests.

Defer fault injection, full observability, SLO work, IPv6 expansion and
architecture migration until the MVP is stable.

## Next

### Home Lab Attack Surface & Vulnerability Assessment

[Expanded concept](ideas/home-lab-attack-surface-vulnerability-assessment/README.md)

Use the ASUS, Fedora and hardened Android device first; add intentionally
vulnerable VMs for controlled exploitation later.

### Tailscale Android DNS Regression Lab

[Expanded concept](ideas/tailscale-android-dns-regression-lab/README.md)

Priority extension:

- Wi-Fi ↔ LTE/5G;
- Wi-Fi ↔ USB-C Ethernet;
- sleep/resume;
- tunnel / DNS recovery timing;
- manual-intervention requirements.

### Privacy & Telemetry Audit

[Expanded concept](ideas/privacy-telemetry-audit/README.md)

Priority extensions:

- Android DNS enforcement / resolver-bypass matrix;
- post-hardening telemetry correlation;
- controlled app / WebView / Custom Tab scenarios;
- Wi-Fi, Ethernet, LTE/5G and Tailscale path comparison where meaningful.

### Android Ad / Tracker Blocking Comparative Lab

[Expanded concept](ideas/android-ad-tracker-blocking-comparative-lab/README.md)

Keep the comparison focused on materially different blocking layers:

- Brave Shields;
- browser Content Blocker API;
- TrackerControl;
- Rethink;
- router-side filtering.

Do not expand the MVP into a catalogue of every Android ad blocker.

### System Drift Detector

[Expanded concept](ideas/system-drift-detector/README.md)

Natural next workstation-engineering project after the ASUS running-state drift
work because the same desired-state thinking can be reused.

### Fedora Upgrade Readiness Engine

[Expanded concept](ideas/fedora-upgrade-readiness-engine/README.md)

Future automation layer for the major-upgrade readiness workflow. The active
upgrade procedure and Issue #13 remain owned by the Fedora workstation
repository; promote automation here only after that manual workflow is stable.

## Later

### Btrfs Safe Change & Rollback

[Expanded concept](ideas/btrfs-safe-change-rollback/README.md)

Build after the desired-state / upgrade workflow is stable.

### Disaster Recovery Drill Automation

[Expanded concept](ideas/disaster-recovery-drill-automation/README.md)

Future automation layer for repeatable clean-room drills after the active
Fedora recovery refresh / controlled bare-metal work (Issue #32) is stable.
Keep the operational runbook and destructive acceptance work in the Fedora
repository.

### Workstation Health Dashboard

[Expanded concept](ideas/workstation-health-dashboard/README.md)

Treat the dashboard as a presentation layer over real health/drift/recovery
checks, not as an independent source of truth.

### Fedora Localization Audit & Repair Engine

[Expanded concept](ideas/fedora-localization-audit-repair-engine/README.md)

Useful when localization problems recur; otherwise keep parked behind the
network/security work.

### RouterCloud Metro UI

[Expanded concept](ideas/routercloud-metro-ui/README.md)

Extend and standardize the shared tile-based UX direction beyond the already implemented RouterCloud Web elements and existing [RouterCloud Android client](https://github.com/wojko6/routercloud-android). The complete cross-platform design system remains a concept; the client itself is not merely a future idea.

The visual language should be inspired by Windows 8 / Windows Phone /
Windows 10 Mobile while retaining modern responsive behavior and the existing
RouterCloud security boundary.

Operational implementation remains owned by the active ASUS Edge project. This
incubator entry owns the visual concept, bounded browser MVP and shared design
language only.

## Optional / event-driven

### Stela Apple Silicon-on-x86 Compatibility Lab — Lenovo Legion 5

[Expanded concept](ideas/stela-apple-silicon-on-legion-lab/README.md)

Parked research alternative to the ON HOLD OpenCore effort. The latest
available Stela release may be worth a read-only compatibility preflight on
Ryzen 7 5800H / RTX 3060 Laptop.
The former `TAHOE_OC` SanDisk USB may be repurposed **only** after verifying its
identity, preserving any needed data and separately authorizing its erasure.
Keep the Fedora installation and internal disks untouched; do not treat
upstream GPU-family support as a validated laptop boot.

### Secure mobile Grafana access over Tailscale

[Expanded concept](ideas/secure-mobile-grafana-access/README.md)

Evaluate a phone-friendly, self-hosted Grafana access path without exposing the
monitoring UI to the public Internet. The current reference Grafana instance is
loopback-only, while the official Grafana mobile app is oriented around Grafana
Cloud, so the first practical path should be browser access over Tailscale with
strict source/access controls. Re-evaluate the native Android app if upstream
adds suitable self-managed Grafana support.

### Microsoft 365 on Fedora via Bottles compatibility lab

[Expanded concept](ideas/microsoft-365-bottles-fedora-compatibility-lab/README.md)

Activate only when the upstream Bottles Office 365 port is mature enough to be
useful for a controlled test rather than routine break/fix work. Current
upstream guidance explicitly treats the port as unstable and not recommended
for daily use, so keep this parked for now.


### GeForce NOW Packet-Loss Correlation Lab

[Expanded concept](ideas/gfn-packet-loss-correlation-lab/README.md)

Resume only when the intermittent symptom is reproducible or when a controlled
loss-localization exercise is intentionally scheduled.

A normal GeForce NOW 80/160 MHz latency comparison does not activate this lab;
that belongs to the LAN/Wi-Fi benchmark as optional application-level
validation.

### Reproducible KDE Wayland Session

[Expanded concept](ideas/reproducible-kde-wayland-session/README.md)

A physical Fedora 45/KDE pilot exists, while **clean-room restore acceptance remains HOLD**. A separate Fedora 45 KDE Graphite design branch now covers the reviewed inventory and future disposable VM test under Fedora roadmap Issue #12. Do not maintain a second execution checklist in this incubator.

### Universal Tabs for GNOME

[Expanded concept](ideas/gnome-universal-tabs/README.md)

Large standalone software/desktop project. Keep parked until there is deliberate
time for application architecture work.

### Fedora Application Discovery and Controlled Evaluation — AlternativeTo Shortlist

[Expanded concept](ideas/fedora-application-discovery-evaluation/README.md)

**Concept / parked.** Capture candidates found through AlternativeTo without
creating twelve active projects or treating upstream feature claims as local
validation. Initial priority: Vicinae, Gear Lever and Warehouse; Glance and
NetAlertX are secondary monitoring/UI candidates. Compare against existing KDE,
launcher, packaging and monitoring capabilities before selecting at most one or
two non-invasive experiments. No installation or system changes are authorized
by this backlog entry.

### Graphite UI Design Audit — Unslop-inspired evaluation

[Expanded concept](ideas/graphite-ui-design-audit/README.md)

**Concept / proposed isolated test; not a production install.** Review the upstream Unslop AI skill, test its audit methodology on a disposable HTML fixture, and separately assess applicability to Qt6/QSS Finder Graphite and KDE. No agent-driven edit of the system Dolphin or working desktop is authorized. Keep the Graphite runtime/build/restore source of truth in `fedora-workstation-setup`.

### Raven Windows Compatibility Runtime — Fedora Evaluation

[Expanded concept](ideas/raven-windows-compatibility-lab/README.md)

**Concept / parked; read-only upstream watch.** Monitor the experimental Raven
Windows runtime and its application matrix, releases, security model and
build reproducibility. Compare it with Wine/Bottles/Proton only if a later,
separately approved disposable Fedora test has a concrete target application.
No host installation, dependency changes or production prefix migration are
authorized by this entry.

## Router ideas already tracked in the active ASUS project

The following remain useful, but their operational source of truth is the active
`Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure` roadmap rather than this
incubator:

- router personal cloud / automated file sync using the dedicated data SSD;
- Pi-hole + Unbound migration as an alternative DNS-filtering architecture;
- severity-aware router alerting with phone notifications and recovery events;
- off-router backup automation, retention, integrity verification and recovery
  measurement;
- OPNsense / x86 edge migration;
- VLAN / trust-zone segmentation;
- Suricata IDS/IPS evaluation;
- Wazuh / centralized detection and response;
- metrics, network assurance and later evidence-backed SLO;
- hardware/ISP failure testing and incident runbooks.

The new
[ASUS Edge Architecture Maturity Roadmap](ideas/asus-edge-architecture-maturity-roadmap/README.md)
acts as the incubator index for architectural hardening ideas that may later be
promoted into the active ASUS repository.

## Additional remembered Fedora / platform ideas not yet expanded

- Security Exposure Monitor for Fedora;
- Update Risk Analyzer before major package/system upgrades;
- SBOM / package provenance inventory;
- Policy-as-Code for workstation desired state;
- private Fedora recovery ISO built only after clean-restore validation;
- future controlled full-disk-encryption evaluation during a reinstall.

These remain remembered ideas only. Expand them when a real implementation need
appears instead of opening them merely to increase project count.

## Mobile extensions already folded into expanded concepts

The following are not separate projects:

1. **Android transport handover and Tailscale recovery**  
   Lives under
   [Tailscale Android DNS Regression Lab](ideas/tailscale-android-dns-regression-lab/README.md).

2. **Android DNS enforcement / resolver-bypass matrix**  
   Lives under
   [Privacy & Telemetry Audit](ideas/privacy-telemetry-audit/README.md).

3. **Controlled Android telemetry correlation**  
   Lives under
   [Privacy & Telemetry Audit](ideas/privacy-telemetry-audit/README.md).

4. **POCO Ethernet vs Wi-Fi 80/160 MHz**  
   Lives under
   [LAN / Wi-Fi Performance & Latency Benchmark Lab](ideas/lan-wifi-performance-latency-benchmark/README.md).

## Queue discipline

Before promoting a new idea into active work, answer:

1. Is one of the current "Now" items unfinished?
2. Does the new work reuse evidence/tools from the current project?
3. Is there a bounded MVP?
4. Is there a rollback or disposable test environment where needed?
5. Will the result produce a distinct engineering lesson rather than duplicate
   an existing case study?

If the answer is mostly "no", keep the idea documented and return to it later.
