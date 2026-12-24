## Current status - 24 December 2026

Options 03 and 04: Full Fluidd 4408 and Full Mainsail 4409, active with prior scoped passes. Native Moonraker 7125 remains authoritative. Option 05 Camera Support 1.9.15 is active, with live video and valid JPEG snapshots verified in both full frontends.

**Public installation remains disabled.** [Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) | [Live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

---

**Historical records below:** old versions, numbering and installation instructions are retained as evidence, not current deployment instructions.

# Finalized interface - offline review

Options 03 and 04 manage Full Fluidd (4408) and Full Mainsail (4409). Option 05 manages Camera Support. Native Moonraker remains on 7125.

[22-option interface](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/interface/) | [Colored previews](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/interface-preview.html) | [Source and dispatch](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/545a01a766368e7b6e52ed929d3e046293f9cab1/docs/interface-finalization.md)

Public installation remains disabled. Earlier entries below are historical.

---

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

# Ports and frontend architecture

## Offline performance candidate - 19 December 2026

The installed core remains 0.3.79-dev / recovery v82. Core 0.3.80-dev /
recovery v83 removes duplicate companion staging and reuses transaction-scoped
verification. Physical performance remains unverified. Public installation
stays disabled.

[Performance record and package identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/project-wide-performance-v83.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50500727408)

Earlier instructions and measurements below are historical.

## Current scope — 18 December 2026

Full Fluidd uses 4408, Full Mainsail 4409 and native Moonraker 7125. Native
Fluidd returns on 4408 when Full Fluidd is disabled or removed. Camera Support
remains separate. v78 is offline only; v76 remains installed.

Earlier status below is historical.

## Current ports

Full Fluidd 4408, Full Mainsail 4409 and native Moonraker 7125 are required.
Native Fluidd returns on 4408 when Full Fluidd is disabled or removed.
The v76 update passed scoped readiness and snapshot checks.

### Historical record

| Component | Required port | Status |
|---|---:|---|
| Full Fluidd | 4408 | Reversible presentation through the native listener is implemented and offline tested; K2 target acceptance pending. |
| Full Mainsail | 4409 | Option 04 dispatch fix is in core 0.3.8-dev; target install/acceptance pending owner approval and live preflight. |
| Native Creality Moonraker | 7125 | Remains authoritative. |
| Native Fluidd | Original route on 4408 when Full Fluidd is disabled/removed | No separate native Fluidd port; restoration is mandatory. |
| Camera integration | Option 05 | Separate feature; not bundled with Fluidd or Mainsail. |

Creality Print retains its original native communication paths. Native touchscreen and CFS functions remain stock. Do not edit native nginx, firmware, scripts, macros, configuration, or services to implement a frontend.

Legacy references to Full Fluidd 8088 or native Fluidd 8090 are superseded. These ports are preserved only as historical evidence.
