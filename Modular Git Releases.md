# Direct Git checkout execution - Core 0.3.93-dev / Recovery v96

The development candidate executes verified source directly from managed Git checkouts. Pinned fast-forward updates leave native files, private settings and unrelated features outside Git. The one-time migration and physical performance acceptance remain pending. Public installation remains disabled.

[Architecture and migration](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/509beee3af14fa77b6fcedf256a949fe88234b2c/docs/direct-git-execution.md) | [Development candidate](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.93-dev) | [Essential CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50761154234)

## Git checkout updates — current development

Core 0.3.90-dev / recovery v93 is installed on the project printer. The v94 development candidate is offline only. Option 27 uses pinned Git fetch and fast-forward in independent Helper Script-owned checkouts. Native files, user data and independent recovery stay outside Git. Feature code updates leave unrelated features untouched; apply runtime changes through the feature's own menu. No subsequent genuine Git update has been timed yet. Public installation remains disabled.

[Current architecture](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/6347b63421d813e0e8be57b0d2013d56cee49179/docs/modular-git-architecture.md)

Earlier status below is historical.


# Modular Git Releases

## Modular Git migration — 19 December 2026

Core 0.3.85-dev / recovery v88 is a development candidate. The owner printer remains on v87. Feature code can be managed independently through Option 27. Public installation remains disabled.

[Architecture and migration](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/02351fdf6043a6887f4558a1e2f35d87d2194f8f/docs/modular-git-architecture.md) · [Development release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.85-dev) · [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50543391821)

Earlier status below is historical.

## Using the release manager

Option 27 checks core and feature releases separately. Installing feature release code leaves running services and settings intact. Use the feature's own Update or Repair action to apply it. Removing release code preserves installed services and private data. Core updates use an isolated Git fetch when available and a verified archive otherwise.

Options 31 and 32 retain the separate stock-mode and complete-uninstall recovery paths. Native components, the approved reference and retained recovery bundles remain protected. Physical migration and performance acceptance require separate authorization.
