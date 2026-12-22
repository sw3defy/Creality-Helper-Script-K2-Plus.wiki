# Native Configuration Restore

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
