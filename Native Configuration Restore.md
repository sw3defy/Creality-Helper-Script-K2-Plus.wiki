## Current status - 24 December 2026

Option 15: Config Restore 1.1.1 completed private comparison. Core 0.3.109-dev applies scoped static safety checks to approved file-only changes, without asserting CFS inactivity. An exact owner-approved supported restore and applicable safety conditions remain required. No native restore has been applied.

**Public installation remains disabled.** [Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) | [Live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

---

**Historical records below:** old versions, numbering and installation instructions are retained as evidence, not current deployment instructions.

# Native Configuration Restore

## Current status

Config Restore 1.1.1 completed one private comparison on the development printer. An absent native respond section is preserved. No native restore was applied; exact approval and live safeguards remain required. [Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v107-remaining-acceptance.md)

---

Earlier notes

Visible Option 15 compares a selected local backup with current configuration.
The supported native setting is the verified ROM value of `[respond] default_type`
in `printer.cfg`. Other content is preserved. Custom prefixes, motion, CFS,
calibration and safety settings remain outside this operation. Other files
require exact build/path/byte approval.

A confirmed restore retains previous bytes and independent rollback support.
A native reload is separately authorized. No native restore was performed in
the offline candidate.

Visible Option 02 can restore original native Moonraker Python source only
when the approved device reference and read-only ROM agree. It preserves
configuration, credentials and databases. It stops and starts only Moonraker
after confirmation, verifies readiness and retains independent rollback.
Unsupported differences stop the operation.

[Source guide](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/94f5167572c3bfddeb41d2f88903c67e8b45192f/docs/native-restoration.md)
