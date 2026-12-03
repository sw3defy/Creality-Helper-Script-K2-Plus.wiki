# Development changelog

## 3 December 2026

- Fixed a Pages deployment artifact discovery issue: rerun attempt 2 could not find the uploaded `github-pages` artifact. The workflow removes only earlier same-run `github-pages` artifacts and then uses the official Pages uploader/deployer; fresh run [47193270807](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus/actions/runs/47193270807) passed. This is documentation infrastructure, not product acceptance.
- Fixed the missing Option 04 Mainsail menu dispatch in the next development core (0.3.8-dev). It now enters the existing independently owned install/lifecycle path on port 4409. No printer contact or installation has occurred; target preflight and acceptance remain pending owner approval.
- Actions run [47186300940](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47186300940) passed 293/293 tests on Python 3.9.25 and 3.15.2 with Node.js and no skips. Offline CI is not physical acceptance.
- Implemented offline integration of a reversible Full Fluidd presentation on 4408, including reference-bound metadata, lifecycle and recovery restoration.
- Corrected canonical tree digest ordering and explicit HTTP client import.
- Added development-only CI for offline regression on Python 3.9.25 and 3.15.2.
- Focused route/lifecycle suite: 154/154 passed. Local WSL full suites ran 291 tests on Python 3.9.25 and 3.15.2 (289 passed, 2 Node-dependent skips because Node is absent in WSL). GitHub Actions run [47177703347](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47177703347) passed all 291 tests on both runtimes with Node.js 26.13.1; two synthetic port/coexistence regressions passed 2/2.
- Public installation and executable release remain disabled; physical frontend acceptance remains pending or blocked.
- See the [live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/changelog/) for the broader dated project history.
