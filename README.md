# Engineering Ideas

Public engineering incubator for technical concepts that are not yet mature
enough to deserve their own implementation repository.

The purpose of this repository is to preserve architecture decisions, bounded
MVPs, open questions, validation plans and promotion criteria before active
implementation begins.

> **Status boundary:** an item marked `Concept` is a design or test plan, not a
> claim that the feature is deployed, production-ready or live-validated.

## Why this repository exists

The implementation repositories answer **what is running or being built**.
This repository answers **what may be worth building next, why, and under what
conditions**.

That distinction is deliberate:

```text
idea
  ↓
architecture / MVP / risks / acceptance criteria
  ↓
controlled implementation
  ↓
validation and evidence
  ↓
promotion into an implementation repository
```

## Working rule

Keep at most **one or two implementation-heavy projects active at the same
time**. New ideas can be captured here without becoming immediate work.

**2026-12-23 portfolio reconciliation:** OpenXplorer Fedora R5 is recorded in maintenance, Graphite Resume Studio 1.0 remains in maintenance, Graphite Desktop is deferred, Finder is discontinued, and RouterCloud/local AI remain paused. Since 21 December, at most two implementation-heavy workstreams are active, tracked in their owning project records. No incubator item is activated by this update; earlier prioritization is historical. [Current backlog](BACKLOG.md#2026-12-23-portfolio-reconciliation).

**2026-12-01 (historical):** [AI, GPU research and recovery idea capture](BACKLOG.md#2026-12-01-idea-capture--ai-gpu-research-and-recovery-not-activation) records six deferred research directions: supervised Graphite Desktop Agent, reusable local-model qualification, dubbing translation review, nvdriver evaluation, recovery-point UX and NectarLink Fedora/Android continuity with agent integration. Existing priorities and deployment HOLD gates remain unchanged.

**2026-11-30 (historical):** [maintenance review](BACKLOG.md#2026-11-30-maintenance-review--current-priority-not-deployment-approval) prioritizes completion of OpenXplorer KDE integration and existing recovery/security work. GF.04B was staging only; GF.04C was the next proposed step at that checkpoint. Software Center stays a concept; no new implementation authorization.

**2026-11-26:** [backlog source-state refresh](BACKLOG.md) records Fedora #31/#70 as an unmerged candidate with successful isolated CI; no deployment or new project authorization.

**2026-11-24 backlog review (historical):** see the [proposed prioritization](BACKLOG.md#2026-11-24-review--proposed-prioritization-not-activation). Graphite/KDE and a shared workstation-management architecture are candidate directions; existing operational owners, acceptance criteria and HOLD gates remain unchanged. Fedora office-suite fork #49 is closed NOT PLANNED.

## Historical suggested network-lab execution path

The following sequence is retained for later network-lab work; it does not override the current priority above:

1. **LAN / Wi-Fi Performance & Latency Benchmark Lab**
   - the Acer MT7922 HE80/HE160 throughput investigation and independent Android
     HE160 reference comparison are complete;
   - the resulting bounded interoperability case study has been promoted to the
     ASUS Edge implementation repository;
   - deferred follow-up: boot the Acer from Fedora Workstation Live and repeat
     the HE160 throughput test with the Linux MT7922 driver path before deciding
     whether the case study needs an OS/driver-specific addendum.
2. **ASUS Edge Architecture Maturity Roadmap — MVP only**
   - Policy Model v3;
   - Tailscale/local-firewall consistency;
   - deployment manifest / drift detection;
   - kernel-level packet CI.
3. **Home Lab Attack Surface & Vulnerability Assessment**
   - establish exposure baselines and remediation/retest evidence.
4. **Tailscale Android DNS Regression Lab**
   - transport handover, resume and DNS/routing recovery.
5. **Privacy & Telemetry Audit**
   - Android resolver-bypass and post-hardening telemetry scenarios.
6. **Android Ad / Tracker Blocking Comparative Lab**
   - compare browser-native, local-VPN and router-side filtering layers.

After those, choose the next item based on practical need rather than opening
all remaining concepts in parallel.

## Network, edge and security

| Idea | Status | Summary |
| --- | --- | --- |
| [ASUS Edge Architecture Maturity Roadmap](ideas/asus-edge-architecture-maturity-roadmap/README.md) | Concept / architecture hardening | Policy Model v3, policy consistency, runtime drift, kernel packet CI, safer deployment, resilience, observability, IPv6 assurance and the eventual boundary toward OPNsense. |
| [LAN / Wi-Fi Performance & Latency Benchmark Lab](ideas/lan-wifi-performance-latency-benchmark/README.md) | Validated baseline / deferred follow-up | Controlled 80/160 MHz benchmarking with live-verified client capability; current follow-up is a deferred Fedora Live HE160 isolation test on the Acer MT7922. |
| [Home Lab Attack Surface & Vulnerability Assessment](ideas/home-lab-attack-surface-vulnerability-assessment/README.md) | Concept / defensive security lab | Repeatable attack-surface, exposure and vulnerability assessment across owned devices and isolated lab targets. |
| [GeForce NOW Packet-Loss Correlation Lab](ideas/gfn-packet-loss-correlation-lab/README.md) | Concept / diagnostic lab | Synchronized client/router captures to localize intermittent real-time loss. |
| [RouterCloud Metro UI](ideas/routercloud-metro-ui/README.md) | Design concept / initial Web and Android features implemented | Tile-based RouterCloud Web and Android design inspired by Windows 8 / Windows Phone, while preserving the existing backend security boundary. |

**Status update (2026-11-13):** RouterCloud Web and [Android](https://github.com/wojko6/routercloud-android) have implemented selected Metro features; a shared design system is still a concept. The physical [Fedora workstation](https://github.com/wojko6/fedora-workstation-setup) has been upgraded to **Fedora 45 / KDE Plasma 6.8.2 / Wayland**, but the last fully accepted reproducible restore baseline remains historical **Fedora 44 / GNOME 50.5**. An opt-in [Fedora 45 KDE Graphite restore-design branch](https://github.com/wojko6/fedora-workstation-setup/tree/feature/fedora45-kde-graphite-restore) contains read-only inventories and a proposed disposable VM verification plan; no KDE clean-room restore or custom ISO has been accepted.

## Android, privacy and telemetry

| Idea | Status | Summary |
| --- | --- | --- |
| [Tailscale Android DNS Regression Lab](ideas/tailscale-android-dns-regression-lab/README.md) | Concept / investigation | Reproducible Android/Tailscale DNS, transport-handover and routing diagnostics. |
| [Privacy & Telemetry Audit](ideas/privacy-telemetry-audit/README.md) | Concept | Repeatable DNS/network telemetry measurement across controlled scenarios, including Android post-hardening evidence. |
| [Android Ad / Tracker Blocking Comparative Lab](ideas/android-ad-tracker-blocking-comparative-lab/README.md) | Concept / comparative privacy lab | Compare browser-native, Content Blocker API, local-VPN and router-side ad/tracker filtering with network evidence. |

## Fedora, recovery and workstation engineering

| Idea | Status | Summary |
| --- | --- | --- |
| [System Drift Detector](ideas/system-drift-detector/README.md) | Concept | Compare the live workstation with repository-defined desired state. |
| [Fedora Upgrade Readiness Engine](ideas/fedora-upgrade-readiness-engine/README.md) | Concept / future automation layer | Reusable readiness automation after the active Fedora major-upgrade workflow is stable; current execution remains in the Fedora workstation roadmap. |
| [Btrfs Safe Change & Rollback](ideas/btrfs-safe-change-rollback/README.md) | Concept | Guarded snapshot/change/verify/rollback workflow for risky system changes. |
| [Disaster Recovery Drill Automation](ideas/disaster-recovery-drill-automation/README.md) | Concept / future automation layer | Automate repeatable disposable-environment recovery drills after the active Fedora recovery workflow is stable. |
| [Graphite Software Center](ideas/graphite-software-center/README.md) | Concept / parked | Unified installed-version inventory, metadata-only update monitoring, and later explicitly approved version management and driver downgrade. |
| [Workstation Health Dashboard](ideas/workstation-health-dashboard/README.md) | Concept | Evidence-backed summary of workstation health and maintenance state. |
| [Fedora Localization Audit & Repair Engine](ideas/fedora-localization-audit-repair-engine/README.md) | Concept | Reusable localization scan, repair, install and verification pipeline. |
| [Reproducible KDE Wayland Session](ideas/reproducible-kde-wayland-session/README.md) | Operating KDE pilot / reproducibility still pending | Architecture notes for optional KDE coexistence; current planning and acceptance remain in the Fedora workstation project. |

## Desktop / experimental software

| Idea | Status | Summary |
| --- | --- | --- |
| [XNU / AMD Binary Compatibility Research — Lenovo Legion 5](ideas/xnu-amd-compatibility-lab/README.md) | Offline binary research / boot not tested | Pinned Darwin 27.2 XNU byte-pattern and patch-order audit with synthetic unit tests and explicit evidence boundaries; no EFI deployment. |
| [Stela Apple Silicon-on-x86 Compatibility Lab — Lenovo Legion 5](ideas/stela-apple-silicon-on-legion-lab/README.md) | Concept / parked | Evaluate current Stela compatibility on Ryzen 7 5800H + RTX 3060 Laptop using a verified, disposable USB; OpenCore stays ON HOLD, no installation or disk writes approved. |
| [Universal Tabs for GNOME](ideas/gnome-universal-tabs/README.md) | Concept / architecture | System-wide window grouping and tabbed workspace model for GNOME, with later deep application adapters. |
| [Fedora Application Discovery and Controlled Evaluation](ideas/fedora-application-discovery-evaluation/README.md) | Concept / parked | Curated AlternativeTo candidate shortlist for KDE desktop workflows, AppImage/Flatpak tooling, monitoring and gaming; read-only screening before optional isolated trials. |
| [Graphite UI Design Audit — Unslop-inspired evaluation](ideas/graphite-ui-design-audit/README.md) | Concept / isolated test proposed | Review an AI-agent design-audit method on a disposable web fixture, then evaluate which findings transfer to Qt6/QSS; no live KDE changes. |
| [Raven Windows Compatibility Runtime — Fedora Evaluation](ideas/raven-windows-compatibility-lab/README.md) | Concept / parked — upstream watch | Research an experimental alternative Windows runtime; compare against Wine/Bottles/Proton only in a future authorized disposable test, with no Fedora changes now. |

See [BACKLOG.md](BACKLOG.md) for the prioritized queue and additional remembered
ideas that have not yet been expanded.

## Scope ownership map

Several ideas intentionally reuse the same devices and evidence sources. To
avoid duplicate or conflicting documentation, each outcome has one primary
owner inside this incubator:

| Topic | Primary owner | Boundary |
| --- | --- | --- |
| Ethernet / Wi-Fi throughput, 80 vs 160 MHz, latency under load | [LAN / Wi-Fi Performance & Latency Benchmark Lab](ideas/lan-wifi-performance-latency-benchmark/README.md) | Cloud gaming may be used only as optional application-level validation. |
| Intermittent GeForce NOW packet-loss localization | [GeForce NOW Packet-Loss Correlation Lab](ideas/gfn-packet-loss-correlation-lab/README.md) | Activate only for reproducible loss and synchronized capture. |
| ASUS policy, drift, resilience, WLAN assurance architecture | [ASUS Edge Architecture Maturity Roadmap](ideas/asus-edge-architecture-maturity-roadmap/README.md) | Reference benchmark results; do not duplicate its measurement dataset. |
| Android telemetry and DNS resolver-bypass methodology | [Privacy & Telemetry Audit](ideas/privacy-telemetry-audit/README.md) | Owns generic endpoint/DNS-path evidence, not blocker-product comparison. |
| Android ad/tracker blocker comparison | [Android Ad / Tracker Blocking Comparative Lab](ideas/android-ad-tracker-blocking-comparative-lab/README.md) | Owns comparative blocking efficacy and trade-offs. |
| Tailscale Android handover / DNS / route recovery | [Tailscale Android DNS Regression Lab](ideas/tailscale-android-dns-regression-lab/README.md) | Reuse transport states without duplicating raw Wi-Fi benchmarking. |
| Home-lab exposure and vulnerability assessment | [Home Lab Attack Surface & Vulnerability Assessment](ideas/home-lab-attack-surface-vulnerability-assessment/README.md) | ASUS roadmap may reference the resulting exposure model. |

If a test can support more than one idea, store the result with the owner of the
**question being answered** and link to it from the other concept. Do not
publish the same evidence as independent findings in multiple projects.

## Relationship to implementation repositories

Ideas that become active should move into the repository that owns the running
implementation and its evidence. Current examples include:

- [Advanced ASUS Edge Gateway & Zero-Trust Lab](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure)
- [Fedora Workstation Setup](https://github.com/wojko6/fedora-workstation-setup)

This repository should not become a second operational source of truth for those
projects.

## Public-data boundary

This repository is intentionally suitable for public viewing.

Do not commit credentials, auth keys, private keys, real deployment addresses,
hostnames, MAC addresses, raw packet captures, browser dumps, private logs,
device identifiers, storage identifiers, personal browsing history or
deployment-specific configuration.

Use abstract names or documentation-only example ranges instead.

See [PUBLICATION.md](PUBLICATION.md) for the publication checklist and
[SECURITY.md](SECURITY.md) for reporting accidental sensitive-data exposure.

A lightweight automated check runs in CI to catch common publication mistakes,
but human review remains required.

## Workflow

1. Capture the problem and intended user experience.
2. Define a bounded MVP.
3. Record architectural constraints and rejected shortcuts.
4. Split implementation into stages.
5. Define evidence and rollback requirements before risky live changes.
6. Keep operational source-of-truth material in the active implementation
   repository rather than duplicating it here.
7. Promote an idea into its own repository only when the MVP and technical
   direction are stable enough to justify active development.

Use [the idea template](templates/IDEA-TEMPLATE.md) for future concepts.

## Contributing

Corrections, methodology improvements and architecture discussion are welcome.
See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Unless stated otherwise, this repository is licensed under the
[MIT License](LICENSE).
