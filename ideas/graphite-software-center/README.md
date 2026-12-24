# Graphite Software Center

**Status:** Concept / parked — 2026-11-28. No implementation or deployment approved.

## Problem and goal

Desktop software is installed and maintained through several unrelated
channels. It is difficult to see all installed versions, distinguish a new
upstream release from an installable distribution update, or select an older
driver version and prevent an unwanted upgrade through one GUI.

Provide one Graphite-style interface for software inventory and version
management. Automatically discover and notify about updates, but **never install,
download update payloads, remove, downgrade or change version locks without
explicit user authorization**. Automatic metadata refresh and checks are
allowed; an offline or failed check must not be presented as "up to date".

## Scope and ownership

Fedora KDE/Wayland is the first candidate platform. The
[Fedora Graphite Design System](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/design/FEDORA-GRAPHITE-DESIGN-SYSTEM.md)
owns the shared visual and interaction rules. A possible future Graphite
Settings frontend may expose or link to this center; no commitment to
replacing KDE System Settings or Discover. Keep existing KDE configuration
modules and native configuration backends wherever feasible.

This concept owns software inventory, version discovery and user-approved
software transaction UX. The [Health Dashboard](../workstation-health-dashboard/README.md)
may consume its results; [System Drift Detector](../system-drift-detector/README.md)
owns desired-state comparison; [Upgrade Readiness](../fedora-upgrade-readiness-engine/README.md)
and [Safe Change & Rollback](../btrfs-safe-change-rollback/README.md) own their
respective risk/recovery questions. Reuse them rather than duplicate their
state. Operational evidence belongs to the Fedora implementation repository.

## Proposed user experience

Sections: Overview, Applications, Packages, Drivers, Updates, Version Locks,
History, Repositories and Settings. Provide a searchable unified view with
filters by installation source, security status and update availability.

For every identifiable item, distinguish:

- installed version, source, architecture and installation scope;
- latest compatible candidate from enabled trusted repositories;
- latest verified upstream release, including its channel (stable/prerelease);
- last check time, freshness, source error, available/held/unknown state;
- changelog or advisory link and known dependency implications when available.

An upstream release is information, not proof that a compatible or authorized
installation candidate exists. Preserve native version ordering (e.g. RPM
epoch/version/release); do not compare arbitrary version strings lexically.
Do not conflate multiple installations of the same application.

## Candidate architecture

A read-only inventory/refresh layer feeds normalized records to a Graphite
frontend and notification service. Backends retain authoritative package
state, version ordering, signing and solver behavior. Cache only necessary
metadata and query with bounded frequency, backoff and configurable channels.

| Source | Candidate integration | Boundary |
| --- | --- | --- |
| RPM / system packages / drivers | DNF5 or libdnf5 | Preserve solver, repository trust and version locks. |
| Flatpak | Native Flatpak tooling/API | Distinguish user/system installations and remotes. |
| AppImage | Registered update metadata or trusted release feed | Unknown if no reliable mapping; never guess a download. |
| GitHub releases / local builds | Explicitly registered project, release channel and installed revision | Source releases are not necessarily installable builds. |
| Firmware | fwupd, where supported | Discovery first; firmware changes require separate approval. |

Evaluate existing frontends (KDE Discover, DNF UI, bauh) and the package
manager APIs before selecting any implementation stack. These are candidates,
not validated solutions; verify their current capabilities, maintenance,
licensing and integration cost. Avoid a new package manager or package
database. No framework or programming language selected.

## Bounded MVP — read-only

1. List installed RPM packages and available candidates; distinguish blocked,
   unavailable and unknown states. Show explicit check timestamp.
2. Add Flatpak inventory and candidates, retaining backend-specific identity.
3. Support a small explicitly registered sample of AppImage/local applications
   with trusted upstream releases.
4. Manual refresh plus optional scheduled metadata-only checks and
   notifications, deduplicated by source/version. Show stale or failed sources.
5. Display results in a simple UI or reusable read-only prototype before
   investing in a complete frontend.

No privileged daemon, installation transaction, automatic payload download,
version-lock mutation, repository modification or firmware update in MVP.
The schedule, notification defaults and UI design remain to be agreed.

## Later, separately authorized stages

- Version Manager: list installable historical versions, preview upgrades,
  downgrades and lock/unlock operations; make absence of older packages clear.
- Transaction Safety: show exact affected packages, dependency changes,
  conflicts, download size and reboot requirements where supported. Explicit
  confirmation before mutation; revalidate the plan and stop if it changes.
- Driver management: treat related NVIDIA kernel modules, userspace libraries
  and architecture variants as a coherent transaction; validate compatibility
  with target kernels, akmods/build status and recovery options. Do not promise
  arbitrary downgrades or successful rollback just because history exists.
- Recovery: establish a verified rollback/recovery procedure in a disposable
  environment before live transactions. Snapshot support is not a substitute
  for checking boot, EFI and other filesystem boundaries.
- Graphite integration: consistent Polish terminology, accessible controls,
  predictable focus and menu geometry; optional integration with system
  settings and health dashboard.

## Validation and promotion

Compare inventory and candidate versions with authoritative native CLI output.
Test held versions, missing historical packages, multiple installations,
prereleases, stale cache, unreachable sources and interrupted refresh.
Demonstrate no package/configuration changes during repeated read-only checks.
Check that notification deduplication does not hide genuinely new versions.
Use a disposable VM for any later privileged action and require a demonstrated
recovery path before deployment.

**Public-data boundary:** no private installed-software inventory, credentials,
authenticated URLs, host identifiers or raw logs in this public repository.
Use synthetic fixtures and public upstream links.

Promote only when a real gap remains after evaluating existing tools, the
read-only MVP has reproducible evidence and the operator chooses it within
the one-or-two-heavy-project limit. No additional active project is created
by this document.

DEPLOYMENT_GATE=HOLD
