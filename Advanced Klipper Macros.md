## Current status - 24 December 2026

Option 07: Advanced Macros 1.1.1 is selected and both blocks are registered. RESONANCE_GRAPHS and COMPARE_BED_MESH remain absent from live Klipper; activation and use are pending. [Activation guidance](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/native-startup-activation.md).

**Public installation remains disabled.** [Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) | [Live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

---

**Historical records below:** old versions, numbering and installation instructions are retained as evidence, not current deployment instructions.

# Advanced Klipper Macros

## Current status

Advanced Macros 1.1.0 is selected. Native command discovery now uses supported read-only interfaces. Native registration and reload still require exact approval. [Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v107-remaining-acceptance.md)

---

Earlier notes

Visible Option 07 manages Resonance Graphs and Bed Mesh Comparison independently.
Both use exact reversible native registrations. A separately authorized Klipper
reload is required before the commands appear in Fluidd and Mainsail.

- `RESONANCE_GRAPHS` renders separate X/Y SVGs from retained calibration spectra.
  Use `INDEX=<number>` for a listed older measurement. Missing spectra require a
  successful, separately authorized A Better Input Calibration.
- `COMPARE_BED_MESH` lists saved profiles. Use `A=<number> B=<number>` to
  compare matching native grids. Results report extrema, locations, variation
  and RMS. No probing or active mesh changes occur.

Removing a registration preserves generated results and calibration history.
Native registration, frontend access and K2 data compatibility await physical
acceptance. Home-Z remains held. Other proposed macros are deferred.

[Source guide](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/94f5167572c3bfddeb41d2f88903c67e8b45192f/docs/advanced-klipper-macros.md)

---

## Historical notes

The following records describe earlier candidates and numbering.

# Advanced Klipper Macros

Stock First preserves native functionality. Necessary, narrowly scoped native changes may be considered when compatible, documented, reversible and covered by ownership, backup and recovery. Exact physical changes require separate approval. Motion and other safety holds remain active.

## Proposed for owner review

1. **Resonance Graphs** — visualize retained, verified X/Y measurements. Missing data should stop the command without starting a sweep.
2. **Bed Mesh Comparison** — compare existing saved profiles when the native build exposes compatible points and bounds. No probing or profile changes.

Belt comparison, fixed-frequency diagnostics, pressure advance calibration and maintenance status remain deferred. The source review explains the native overlap, dependencies and safety limits. Option 06 remains a separate offline calibration candidate.

See the [source review and proposed menu](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/8d01a1fa45b1ea93d84c8b762b24752508b6d8ca/docs/advanced-klipper-macros-review.md). No new macros or printer changes are installed by this review.
