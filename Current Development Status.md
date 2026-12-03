# Current development status — 3 December 2026

**Public installation and executable releases are disabled.** Historical installer instructions do not authorize deployment.

The current Full Fluidd 4408 presentation lifecycle is implemented and offline tested. A focused route/lifecycle suite passed 154/154. Local WSL full suites ran 291 tests on Python 3.9.25 and 3.15.2 (289 passed, 2 Node-dependent skips because Node is absent in WSL). GitHub Actions run 47176621643 passed all 291 tests on both Python versions with Node.js 26.13.1; two synthetic port/coexistence regressions passed 2/2. Physical target acceptance is pending. Mainsail physical service acceptance and separate Camera Option 05 acceptance are pending. Historical physical tests do not accept the current frontend implementation.

A previous Home-Z operation caused unexpected rearward movement and motor grinding before a native resistance fault. Cause remains unresolved and physical motion testing is suspended.

The open development PR #7 is historical and is not being merged as a production release. The active development branch is [`development/stock-first`](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/tree/development/stock-first).