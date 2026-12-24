## &#x1F384; Merry Christmas from Sw3Defy! - 24 December 2026

To everyone following the K2 Plus Helper Script project: Merry Christmas, and thank you for your patience, feedback and support!

We've made substantial progress toward our first public release. The development printer is running **Core 0.3.109-dev / Recovery v99**, with independent Git-based updates, a redesigned 23-option menu and installation/removal progress indicators. Fourteen options have passed their documented acceptance scope, including the full Fluidd and Mainsail frontends, live camera video and snapshots, Entware and configuration backup. Timelapse is active with automatic capture and rendering; OctoEverywhere and Mobileraker are installed and awaiting account pairing.

Our remaining work is to complete the final feature integrations and physical acceptance, then significantly reduce installation times. A Better Input Calibration and Advanced Klipper Macros are registered but still await safe activation. We will not compromise native Creality functionality or recovery to rush the release.

**v1.0.0 is not yet released, and public installation remains disabled.** We're excited to share the finished project when it is ready.

Wishing you and your families a wonderful Christmas and happy printing!

- Jimmy / Sw3Defy

[Current acceptance status](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) | [Live Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

---

## Current status - 24 December 2026

Core 0.3.109-dev / Recovery v99 is installed. The native startup activation review found all three registered macros absent in live Klipper. Normal startup also initializes the CFS wrapper; its mechanical behavior is unverified. Do not restart solely to clear the gate. No restart, motion, calibration or regression rerun occurred. [Activation guidance](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/native-startup-activation.md).

**Public installation remains disabled.** [Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) | [Live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

---

**Historical records below:** old versions, numbering and installation instructions are retained as evidence, not current deployment instructions.

## 0.3.109-dev / v99 — guarded deployment

One direct Git update reached the ready menu in 32.963 s, above the 30 s limit. Scoped native protection passed. Non-actuating Stock Mode and approved file-only restore use scoped gates; native reload remains gated. [Acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md).

---

## v1.0.0 - staged for release approval

The owner accepted the measured v99 timing deviations. Core 0.3.99-dev / Recovery v96 retains direct Git and passed scoped native protection. The v98-driven update took 34.465 s excluding confirmation waits; standalone startup took 3.306 s. Both exceeded the original limits. Public installation remains disabled pending final approval. [Release record, proposed command and limitations](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v1.0.0-release.md).

## Core 0.3.99-dev - installed

Core 0.3.99-dev / Recovery v96 is installed on the development printer. The guarded update and scoped native protection passed. The v98 updater took 34.465 s through the ready menu excluding confirmation waits, above 30 s. Standalone startup took 3.306 s, above 1 s. The v99 updater remains unmeasured. Public installation remains disabled. [Update record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v99-direct-git-update.md).

## Core 0.3.98-dev - previous baseline

Core 0.3.98-dev / Recovery v96 is installed on the development printer. Scoped native protection passed and Klipper and Moonraker were ready. The v96 updater took 36.205 s through the ready menu excluding confirmation waits, above the 30 s limit. Menu relaunch took 1.412 s, above 1 s. The v98 updater remains unmeasured. Public installation is disabled. [Update record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v98-direct-git-update.md).

Previous [v96 update](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v96-direct-git-update.md) took 35.107 s. The v95 updater performed that transaction.

## Core 0.3.95-dev — installed

Core 0.3.95-dev / Recovery v96 is installed on the development printer. The approved revision and digest matched, the guarded native boundary passed, and Klipper and Moonraker were ready. The complete update took 51.075 s, exceeding the 30 s maximum. The v94 updater performed this transaction. The inner bottleneck remains unmeasured. Public installation remains disabled. [Update record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v95-direct-git-update.md).

## Core 0.3.95-dev — development candidate

Core 0.3.95-dev / Recovery v96 is a Git-only development candidate. The development printer remains on v94. The candidate batches pinned Git metadata and avoids repeated bootstrap and selected-module reads. Native safeguards remain in place. Physical performance is unverified; the 30 s limit remains mandatory. Public installation is disabled. [Release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.95-dev)

## Core 0.3.92-dev / Recovery v95 - 21 December 2026

One guarded Git update completed in 132.205 seconds through the ready menu. Scoped native protection passed, native services were ready and no transaction remained pending. The 30-second limit failed. The new verification changes apply to future updates.

[Development release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.92-dev)

Earlier status below is historical.

## Modular Git migration — 19 December 2026

Core 0.3.85-dev / recovery v88 is a development candidate. The owner printer remains on v87. Feature code can be managed independently through Option 27. Public installation remains disabled.

[Architecture and migration](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/02351fdf6043a6887f4558a1e2f35d87d2194f8f/docs/modular-git-architecture.md) · [Development release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.85-dev) · [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50543391821)

Earlier status below is historical.

## Offline critical-path correction — 19 December 2026

Core 0.3.84-dev / recovery v87 remains installed. The 84.084-second complete
update failed the 30-second limit. Offline source now overlaps read-only
preparation, reduces duplicate snapshot work and refreshes menu information.
No replacement package or physical performance result is available. Public
installation remains disabled.

[Design and limits](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v87-critical-path-correction.md) · [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50538783459)

Earlier instructions and measurements below are historical.

## v87 guarded installation — 19 December 2026

Core 0.3.84-dev / recovery v87 is installed. Native readiness and registered
feature states passed. The complete update took 84.084 seconds excluding
transfer, exceeding the 30-second limit. Public installation stays disabled.

[Installation evidence](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v87-installation.md)

Earlier instructions and measurements below are historical.

## v87 offline speed correction — 19 December 2026

Core 0.3.82-dev / recovery v85 remains installed. The v87 candidate removes
duplicate preparation and native Fluidd reference work. Physical performance
remains unverified. Public installation stays disabled.

[Candidate design and identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/core-speed-correction-v87.md) · [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50532667709)

Earlier instructions and measurements below are historical.

## v85 installation and v86 candidate — 19 December 2026

Core 0.3.82-dev / recovery v85 is installed. The guarded update took
75.811 seconds to the ready menu, or 95.992 seconds including local
preparation, excluding transfer. The 30-second limit failed. Core
0.3.83-dev / recovery v86 is an offline correction and requires separate
physical authorization. Public installation stays disabled.

[Installation evidence](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v85-installation.md) · [Candidate design](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/core-only-transactions-v86.md) · [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50518425961)

Earlier instructions and measurements below are historical.

## Core-only update candidate — 19 December 2026

Core 0.3.81-dev / recovery v84 remains installed on the owner printer.
Core 0.3.82-dev / recovery v85 is an offline candidate. It publishes only
changed core files and leaves unrelated add-ons in place. The v84 update took
202.083 seconds to the ready menu; v85 target timing remains unverified.
Public installation stays disabled.

[Architecture and package identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/core-only-transactions-v85.md) · [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50515668048)

Earlier instructions and measurements below are historical.

## Guarded v84 installation — 19 December 2026

The owner-installed baseline is Core 0.3.81-dev / recovery v84. The guarded update returned to the menu and preserved registered feature states. Update to ready menu took 202.083 seconds, exceeding the 30-second limit. No repeat installation was performed. Public installation stays disabled.

[Installation record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v84-installation.md)

Earlier instructions and measurements below are historical.

## Consolidated offline performance candidate — 19 December 2026

Core 0.3.81-dev / recovery v84 consolidates guarded core staging, transaction
inventory reuse, recovery publication and deferred menu observations. The
installed 0.3.79-dev / v82 remains unchanged. Target timing and reflink support
remain unverified. Public installation stays disabled.

[Performance record and package identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/project-wide-performance-v84.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50507068822)

Earlier instructions and measurements below are historical.

## Offline performance candidate - 19 December 2026

The installed core remains 0.3.79-dev / recovery v82. Core 0.3.80-dev /
recovery v83 removes duplicate companion staging and reuses transaction-scoped
verification. Physical performance remains unverified. Public installation
stays disabled.

[Performance record and package identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/project-wide-performance-v83.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50500727408)

Earlier instructions and measurements below are historical.

## v82 physical acceptance — 19 December 2026

Installed Core 0.3.79-dev / recovery v82. Scoped native checks passed, Options 15/16 were installed disabled, and synthetic Git history passed. Core and companion operations exceeded their time limits. Cloud pairing and managed service operation remain pending.

[Acceptance report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v82-physical-acceptance.md)

## v82 offline development - 19 December 2026

Core 0.3.79-dev / recovery v82 is the consolidated offline candidate.
Installed v80 remains unchanged. Options 15 and 16 now have managed
OctoEverywhere and Mobileraker lifecycles. Physical service, cloud pairing,
notifications and timing acceptance remain pending. Public installation
is disabled. Native Moonraker and Klipper are preserved.

[CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50478996035) passed 688 tests on both Python versions, with one optional skip.

[Functional review](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v82-functional-review.md)

# Development changelog

## Earlier verified status — 19 December 2026

Core 0.3.77-dev / recovery v80 is installed after one scoped acceptance.
Core 0.3.78-dev / recovery v81 is offline only. Public installation remains
disabled. Fluidd 4408, Mainsail 4409, native Moonraker 7125 and JPEG snapshots
passed scoped checks. Timelapse panels and settings passed; recording awaits
a normal authorized print. Core, startup and Option 14 timing limits failed.

Git and age ran in private Entware. Synthetic encrypted recovery passed
independent decryption and selective review. Git history exposed a missing
random device, corrected in the offline candidate. Options 15 and 16 passed
emulated dependency checks, while managed lifecycle and native authentication
remain unverified. HelixScreen desktop setup passed in isolation; graphical
launch and native touchscreen integration remain unverified.

[Physical report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-physical-acceptance.md) · [Offline correction](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v81-functional-review.md) · [CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50434804509)

Earlier instructions below are historical and do not authorize deployment.

## Current scope — 18 December 2026

Core 0.3.73-dev / recovery v76 remains installed. Core 0.3.77-dev /
recovery v80 is an offline candidate. [Functional review](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-functional-review.md) and
[CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50349185199) document the verified scope. Public installation remains disabled.

Option 17 adds selected readable GitHub history and separately selected
age-encrypted recovery. Option 19 remains independent. Option 13 provides
an independent desktop installer. Options 15 and 16 remain blocked pending
a complete target-compatible dependency set and runtime acceptance.
Earlier instructions below are historical.

## Current scope — 18 December 2026

Core 0.3.73-dev / recovery v76 remains installed. The
[0.3.76-dev / v79 review](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v79-functional-review.md)
is offline only. [CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50333023097)
passed 669 tests on both Python versions. No new physical acceptance or public
installer release occurred.

Option 17 now provides opt-in private GitHub history for reconstructed,
allowlisted numeric settings only. Option 19 remains an independent full private
archive; Option 20 reviews selected files. Options 13, 15 and 16 remain limited
or blocked. Option 09 was retired with owner consent.

Earlier instructions below are historical.

## Current scope — 18 December 2026

Core 0.3.73-dev / recovery v76 remains installed. The consolidated
[0.3.75-dev / v78 review](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v78-functional-completion.md)
is offline only. [CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50317475544)
passed 656 tests on both Python versions. No new physical acceptance or public
installer release occurred. No additional menu entries were retired.

Earlier status below is historical.

## Earlier v76 development status (historical)

**Public installation and executable releases remain disabled.** Core
0.3.73-dev / recovery v76 passed scoped functional checks. Full Fluidd uses
4408, Full Mainsail 4409 and native Moonraker 7125. Native Fluidd returns on
4408 when Full Fluidd is disabled or removed. Camera Support is separate.

The update took 88.707 s and standalone SSH launch 1.265 s, exceeding the
30 s and 1 s limits. Both Timelapse panels and saved automatic settings passed
scoped checks. Recording and export await a normal authorized print.

The offline v77 candidate prepares private selective restore reviews. Native
application remains locked. [Physical report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v76-physical-acceptance.md)
and [candidate details](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v77-selective-restore-review.md)
describe the scope. [Live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/).


### Historical record

## 3 December 2026

- Fixed a Pages deployment artifact discovery issue: rerun attempt 2 could not find the uploaded `github-pages` artifact. The workflow removes only earlier same-run `github-pages` artifacts and then uses the official Pages uploader/deployer; fresh run [47193270807](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus/actions/runs/47193270807) passed. This is documentation infrastructure, not product acceptance.
- Fixed the missing Option 04 Mainsail menu dispatch in the next development core (0.3.8-dev). It now enters the existing independently owned install/lifecycle path on port 4409. No printer contact or installation has occurred; target preflight and acceptance remain pending owner approval.
- Actions run [47186300940](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47186300940) passed 293/293 tests on Python 3.9.25 and 3.15.2 with Node.js and no skips. Offline CI is not physical acceptance.
- Implemented offline integration of a reversible Full Fluidd presentation on 4408, including reference-bound metadata, lifecycle and recovery restoration.
- Corrected canonical tree digest ordering and explicit HTTP client import.
- Added development-only CI for offline regression on Python 3.9.25 and 3.15.2.
- Focused route/lifecycle suite: 154/154 passed. Local WSL full suites ran 291 tests on Python 3.9.25 and 3.15.2 (289 passed, 2 Node-dependent skips because Node is absent in WSL). GitHub Actions run [47177703347](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47177703347) passed all 291 tests on both runtimes with Node.js 26.13.1; two synthetic port/coexistence regressions passed 2/2.
- Public installation and executable release remain disabled; physical frontend acceptance remains pending or blocked.
- See the [live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/changelog/) for the broader dated project history.
