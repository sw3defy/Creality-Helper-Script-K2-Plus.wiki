# Stock First — current project status

Last updated: 3 December 2026.

**Public installation and executable releases are disabled.** Historical installer and feature instructions are not current deployment guidance.


Offline verification on 3 December: GitHub Actions run [47177703347](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47177703347) passed all 291 regressions on Python 3.9.25 and 3.15.2 with Node.js 26.13.1. This does not constitute physical feature acceptance.

## Architecture requirements

| Component | Required port | Status |
|---|---:|---|
| Full Fluidd | 4408 | Reversible presentation implemented and offline tested; physical target acceptance pending. |
| Full Mainsail | 4409 | Required architecture; physical service acceptance pending. |
| Native Creality Moonraker | 7125 | Remains authoritative. |
| Native Fluidd | Original route on 4408 when Full Fluidd is disabled or removed | No separate native Fluidd port. |
| Camera integration | Option 05, separate | Not bundled with frontend options; acceptance remains pending. |

Creality Print must retain its original native communication paths. Native touchscreen, CFS, firmware, macros, configuration, calibration, services, and motor protection retain priority. No native nginx, firmware, script, macro, service, or configuration edits are permitted to make an add-on work.

## Evidence and limits

The current Full Fluidd route lifecycle has passed offline regression checks using synthetic references and private Linux mount namespaces. This does not establish behavior on K2 nginx, OpenWrt overlays, procd, the target filesystem, or the physical printer. Historical hardware acceptance is not acceptance of current frontend code.

A prior Home-Z operation caused unexpected rearward movement and motor grinding before a native resistance fault. The cause remains unresolved; physical motion testing is suspended.

## Project documentation

- [[Current Development Status]]
- [[Ports and Frontends]]
- [[Stock Reference Library]]
- [[Stock Integrity Checker]]
- [[Recovery and Complete Uninstall]]
- [[Development Changelog]]

## Documentation

- [Current live development Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)
- [Development branch and permanent knowledge](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/tree/development/stock-first)
- [Historical instructions and reports](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/changelog/) — use dated history as evidence, not current deployment instructions.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**