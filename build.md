# build.md — Home Speed Test

Project log. Every change is recorded here before or with the commit (Project rule 1).

## Project rules
1. Nothing gets done without updating this file.
2. All code is published to the project's GitHub repo and the local clone.
3. Swift / SwiftUI only.
4. All code decisions are verified and documented here.
5. Prefer current Apple developer methods over older approaches.

## Log

### 2026-12-03 — Test plan drafted (no code yet)
- Added `docs/TEST_PLAN.md` covering unit, integration, discovery, permissions, accuracy, segment matrix, performance, soak, security, and UI tests.
- Proposed decisions D1–D10 (Network.framework, Bonjour, Swift 6 strict concurrency, custom TCP/UDP protocol, parallel streams, NWPathMonitor, SwiftData + Swift Charts, MenuBarExtra + SMAppService, Swift Testing, shared SwiftPM package). **Status: proposed — not yet verified.**
- GitHub repo: not created yet at this point.
- Next: answer open questions in Test Plan §7, then confirm decisions and start M1 (`SpeedTestKit`).

### 2026-12-03 — Test plan v0.2, repo set up
- Answers recorded: one network segment; server Mac wired and may sleep when idle; minimum macOS 15 / iOS 18; repo name `Local_Speed_Test`.
- Test plan updated: segment matrix narrowed to one LAN with connection types + location tags; server-sleep test (T-SRV-02) rewritten; D8 updated.
- Local git repo initialized (branch `main`), with `.gitignore` and `README.md`.
- GitHub remote: **pending** — repo `Local_Speed_Test` must be created on GitHub, then `git remote add origin` + `git push -u origin main`.

### 2026-12-06 — GitHub remote live
- Remote: https://github.com/toddcole13/Local_Speed_Test (branch `main`), pushed by Todd from his Mac.
- Workflow (Project rule 2): Claude commits to the local clone; Todd pushes from Terminal or Xcode (Source Control → Push). Claude can't push: the org's GitHub connector is off, and Claude's shell on the Mac can only clone or fetch from GitHub, not push.
- Update (same day): Claude GitHub MCP Connector app installed on `toddcole13` with access to `Local_Speed_Test`. New workflow: Claude pushes changes to GitHub through the GitHub connector, then syncs the local clone to `origin/main`, so GitHub and the local clone always match. Todd can still push by hand.

## Decisions
| ID | Decision | Status | Verified on | Evidence |
|---|---|---|---|---|
| D1–D10 | See docs/TEST_PLAN.md §2 | Proposed | — | — |
| D11 | Minimum OS macOS 15 / iOS 18 | Agreed (user) | 2026-12-03 | User answer, Test Plan §7 |
| D12 | Server Mac may sleep when idle; sleep blocked only during tests | Agreed (user), to verify by T-SRV-02 | 2026-12-03 | User answer |
