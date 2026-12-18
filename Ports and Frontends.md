# Ports and frontend architecture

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
