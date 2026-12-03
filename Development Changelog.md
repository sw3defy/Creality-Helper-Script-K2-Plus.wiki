# Development changelog

## 3 December 2026

- Implemented offline integration of a reversible Full Fluidd presentation on 4408, including reference-bound metadata, lifecycle and recovery restoration.
- Corrected canonical tree digest ordering and explicit HTTP client import.
- Added development-only CI for offline regression on Python 3.9.25 and 3.15.2.
- Focused route/lifecycle suite: 154/154 passed. Local WSL full suites ran 291 tests on Python 3.9.25 and 3.15.2 (289 passed, 2 Node-dependent skips because Node is absent in WSL). GitHub Actions run [47177703347](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47177703347) passed all 291 tests on both runtimes with Node.js 26.13.1; two synthetic port/coexistence regressions passed 2/2.
- Public installation and executable release remain disabled; physical frontend acceptance remains pending or blocked.
- See the [live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/changelog/) for the broader dated project history.