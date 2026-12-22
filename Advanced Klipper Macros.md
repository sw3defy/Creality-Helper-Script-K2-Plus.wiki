# Advanced Klipper Macros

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
