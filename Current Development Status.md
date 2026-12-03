# Current development status — 3 December 2026

**Public installation and executable releases are disabled.** Historical installer instructions do not authorize deployment.

The next development core is 0.3.8-dev. Offline review found the Option 04 Mainsail item was displayed but not dispatched; the menu now invokes the existing Mainsail lifecycle on port 4409. Actions run [47186300940](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47186300940) passed 293/293 regressions on Python 3.9.25 and 3.15.2 with Node.js and no skips. These are offline results only; no printer contact or install occurred. Physical Mainsail service acceptance and separate Camera Option 05 acceptance remain pending. Historical physical tests do not accept the current frontend implementation.

The Web Wiki Pages workflow retains the required `github-pages` artifact name and uses overwrite on reruns after a duplicate-artifact failure. Current run [47191668883](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus/actions/runs/47191668883) completed successfully; live page checks returned HTTP 200.

A previous Home-Z operation caused unexpected rearward movement and motor grinding before a native resistance fault. Cause remains unresolved and physical motion testing is suspended.

The open development PR #7 is historical and is not being merged as a production release. The active development branch is [`development/stock-first`](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/tree/development/stock-first).
