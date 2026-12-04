# Home Speed Test — Test Plan

Status: Draft v0.2 (2026-12-03) — open questions 1–4 answered. Questions 5–7 still open. Review and sign off before implementation starts.

## 1. Scope

Three deliverables, all Swift / SwiftUI only:

| Component | Platform | Role |
|---|---|---|
| **SpeedTest Server** | macOS (home Mac) | Menu bar app that listens for test sessions, advertises itself on the LAN, and serves latency/download/upload/UDP tests |
| **SpeedTest Client (Mac)** | macOS | Finds the server, runs tests, records which network segment it was on, stores and charts results |
| **SpeedTest Client (iPhone)** | iOS | Same as the Mac client, from a shared Swift package |

**What the system must measure** (each one is a test target):
1. Latency (idle RTT): min / median / p95
2. Jitter (spread in RTT)
3. Download throughput (server → client)
4. Upload throughput (client → server)
5. Latency under load (responsiveness / bufferbloat)
6. Packet loss (UDP)
7. Network segment identity: interface type, Wi-Fi vs Ethernet, SSID where allowed, local IP/subnet, VPN present

**Out of scope for v1:** testing over the internet (outside the LAN), multi-user server auth, Android/Windows clients.

## 2. Proposed architecture to be validated by tests

The tests below assume these choices. Each is marked as a **decision to verify** (Project rule 4) and gets a record in `build.md` once confirmed.

| # | Decision | Current-method rationale (Project rule 5) | Verified by |
|---|---|---|---|
| D1 | Networking with **Network.framework** (`NWListener`, `NWConnection`, `NWBrowser`). No BSD sockets, no CFStream/NSStream | Apple's recommended low-level transport API | T-INT-*, T-PERF-* |
| D2 | Discovery with **Bonjour** (`_speedtest._tcp`) via `NWListener.service` / `NWBrowser` | Native, no manual IP entry needed | T-DISC-* |
| D3 | **Swift 6 language mode, strict concurrency**; actors for the server session manager and the result store | Current Swift concurrency model | Builds with zero concurrency warnings |
| D4 | Small custom binary protocol on TCP (control + bulk data) plus UDP for loss/jitter | Keeps traffic minimal and measurable | T-UNIT-PROTO-* |
| D5 | Parallel streams (default 4, configurable 1–16) for throughput | One TCP stream often can't fill Wi-Fi 6/7 or 2.5/10 GbE | T-PERF-02 |
| D6 | Network info via **`NWPathMonitor`**; SSID via `NEHotspotNetwork.fetchCurrent()` (iOS) and CoreWLAN (macOS) | Current APIs; SSID requires permissions (see T-PRIV) | T-SEG-* |
| D7 | Results stored with **SwiftData**; charts with **Swift Charts** | Current persistence/charting | T-DATA-* |
| D8 | Server UI as **`MenuBarExtra`**; launch at login via **`SMAppService`**; the Mac may sleep when idle, but sleep is blocked during an active test via `ProcessInfo.beginActivity` | Replaces old LaunchAgent plist / login item methods | T-SRV-* |
| D9 | Testing with **Swift Testing** (`@Test`, `#expect`, parameterized tests) for unit/integration; **XCUITest** for UI only | Swift Testing is the current framework; XCTest is still needed for UI and performance metrics | Whole plan |
| D10 | Shared code in a local **Swift package** (`SpeedTestKit`) used by all three apps | One protocol/measurement code path to test | T-UNIT-* |

## 3. Test levels

### 3.1 Unit tests (Swift Testing, run on every build, no network)

| ID | Area | What's checked | Pass criteria |
|---|---|---|---|
| T-UNIT-PROTO-01 | Message encode/decode | Every message type round-trips | Bytes identical, all types parameterized |
| T-UNIT-PROTO-02 | Malformed input | Truncated, oversized, unknown type, wrong version | Clean typed error, no crash or hang |
| T-UNIT-PROTO-03 | Version negotiation | Client/server version mismatch | Clear "incompatible version" result |
| T-UNIT-MATH-01 | Throughput calc | Known bytes/time → Mbps (decimal, 10^6) | Exact to 0.01 Mbps |
| T-UNIT-MATH-02 | Warm-up exclusion | TCP slow-start window dropped from average | First N s (default 2 s) excluded |
| T-UNIT-MATH-03 | Latency stats | min / median / p95 / jitter from fixed sample sets | Matches hand-calculated values |
| T-UNIT-MATH-04 | Packet loss | Sequence numbers with gaps, duplicates, reordering | Loss % correct; reorder ≠ loss |
| T-UNIT-SEG-01 | Segment classification | Mocked path data → Wi-Fi / Ethernet / cellular / VPN / unknown | Correct label |
| T-UNIT-DATA-01 | Result model | Save, fetch, delete, migrate | SwiftData in-memory container passes |

Target: ≥ 85% line coverage on `SpeedTestKit`.

### 3.2 Integration tests (loopback on the dev Mac, Swift Testing)

| ID | Test | Pass criteria |
|---|---|---|
| T-INT-01 | Server starts on a free port; client connects via `127.0.0.1` | Handshake < 100 ms |
| T-INT-02 | Full test cycle (latency → download → upload → UDP) | All results returned, no errors |
| T-INT-03 | Client cancels mid-test | Server frees resources within 1 s; no leaked connections |
| T-INT-04 | Server stops mid-test | Client shows a clear error and doesn't hang (timeout ≤ 5 s) |
| T-INT-05 | Two clients at once | Policy holds (v1: second client queued or refused with a clear message) |
| T-INT-06 | Loopback throughput sanity | Loopback ≫ 1 Gbps — proves the app isn't the bottleneck |

### 3.3 Discovery tests

| ID | Test | Pass criteria |
|---|---|---|
| T-DISC-01 | Server advertises `_speedtest._tcp` | Visible in `dns-sd -B _speedtest._tcp` |
| T-DISC-02 | Mac client finds server on same subnet | Listed within 3 s |
| T-DISC-03 | iPhone finds server on same subnet | Listed within 3 s after Local Network permission is granted |
| T-DISC-04 | Manual host/IP entry (fallback if Bonjour fails) | Manual entry works; saved hosts remembered |
| T-DISC-05 | Server IP changes (DHCP renew) | Client re-resolves; no stale IP |

### 3.4 Permissions & privacy

| ID | Test | Pass criteria |
|---|---|---|
| T-PRIV-01 | iOS Local Network prompt | `NSLocalNetworkUsageDescription` + `NSBonjourServices` present; prompt shown once; denial gives a helpful screen with link to Settings |
| T-PRIV-02 | macOS Local Network prompt (macOS 15+) | Same as above for the Mac client |
| T-PRIV-03 | Server sandbox | `com.apple.security.network.server` entitlement; macOS firewall prompt handled |
| T-PRIV-04 | SSID access | iOS: Access Wi-Fi Information entitlement + location permission; macOS: Location Services. Denial → "SSID unavailable" while the test still runs |
| T-PRIV-05 | No data leaves the LAN | Packet capture during a test shows traffic only to the server |

### 3.5 Accuracy tests (the core of the product)

Reference tools: **iperf3** (throughput), **ping** (latency), **Network Link Conditioner** (from Xcode Additional Tools) to impose known limits.

| ID | Condition | Reference | Pass criteria |
|---|---|---|---|
| T-ACC-01 | Wired 1 GbE Mac client ↔ server | iperf3 `-P 4`, 30 s, 5 runs | Median within ±5% of iperf3 |
| T-ACC-02 | Wired, Link Conditioner capped 100 Mbps down / 20 up | Known cap | Within ±5% of cap |
| T-ACC-03 | Link Conditioner +50 ms delay | Known delay | Median RTT within ±2 ms of expected |
| T-ACC-04 | Link Conditioner 1% / 5% loss | Known loss | UDP loss within ±0.5 pp |
| T-ACC-05 | Idle LAN latency vs `ping` | ping 100 packets | Median within ±1 ms |
| T-ACC-06 | Repeatability | 10 back-to-back runs, wired | Coefficient of variation < 3% |
| T-ACC-07 | Latency under load | Compare idle vs loaded RTT | Loaded RTT reported; increase visible when Link Conditioner adds queueing |

### 3.6 Network segment matrix (system tests on real hardware)

The home has **one network segment** (single LAN/subnet; no VLANs or guest network). "Segment" testing therefore means testing the different ways a client joins that one network, and from different locations in the house.

| Connection | Mac client | iPhone client | Expected label |
|---|---|---|---|
| Wired Ethernet, same switch as server | ✔ | n/a (or USB-C Ethernet) | Ethernet |
| Wi-Fi 5 GHz / 6 GHz, near AP | ✔ | ✔ | Wi-Fi + SSID |
| Wi-Fi 2.4 GHz (if the router exposes it) | ✔ | ✔ | Wi-Fi + SSID |
| Wi-Fi at the far end of the house | ✔ | ✔ | Wi-Fi + SSID |
| VPN active on client (if one is used) | ✔ | ✔ | VPN flagged; test still reaches LAN or shows clear error |
| Cellular only | n/a | ✔ | Cellular — "not on home network" message (v1) |
| Wi-Fi drops / reconnects during a test | ✔ | ✔ | Path change detected; test marked "interrupted" |

Each result can carry an optional user-entered **location tag** (e.g., "Office", "Kitchen") so results from the same segment can be compared by room.

For each run record: segment label, interface, SSID, local IP, all 7 metrics, timestamp, device, OS version.

### 3.7 Performance & resource tests

| ID | Test | Pass criteria |
|---|---|---|
| T-PERF-01 | Server CPU during 1 Gbps test | < 25% of one core (Apple silicon) |
| T-PERF-02 | Stream count sweep 1/2/4/8/16 | Find the default that saturates the link; record in build.md |
| T-PERF-03 | 2.5/10 GbE (if hardware available) | App reaches ≥ 90% of iperf3 |
| T-PERF-04 | iPhone memory during test | No growth across 20 runs (Instruments Allocations) |
| T-PERF-05 | iPhone thermal/battery | 10 consecutive tests don't trigger thermal throttling warnings |
| T-PERF-06 | App launch | Client usable < 1 s warm launch |

### 3.8 Server reliability (soak)

| ID | Test | Pass criteria |
|---|---|---|
| T-SRV-01 | Runs 7 days in menu bar | No crash, no memory growth > 50 MB |
| T-SRV-02 | Mac sleeps when idle | No sleep during an active test; after wake the listener and Bonjour advert come back without restart; client shows "server asleep" if unreachable. Check whether macOS "Wake for network access" lets Bonjour wake it, and record the result |
| T-SRV-03 | Launch at login (`SMAppService`) | Starts after reboot without user action |
| T-SRV-04 | Network interface change on server (Wi-Fi ↔ Ethernet) | Listener re-advertises; clients rediscover |
| T-SRV-05 | 500 back-to-back client sessions | No leaked file descriptors or connections |

### 3.9 Security (home-grade)

| ID | Test | Pass criteria |
|---|---|---|
| T-SEC-01 | Garbage/fuzzed bytes to server port | No crash; connection closed |
| T-SEC-02 | Client requests absurd test size/duration | Server enforces limits (e.g., max 60 s, max 16 streams) |
| T-SEC-03 | Optional pairing code / shared secret (decision pending) | Unpaired clients refused if enabled |

### 3.10 UI tests (XCUITest + manual)

| ID | Test | Pass criteria |
|---|---|---|
| T-UI-01 | Run test from main screen | Live gauge updates; final results shown |
| T-UI-02 | History list & detail | Results persist across relaunch; filter by segment |
| T-UI-03 | Charts | Swift Charts show throughput over time per segment |
| T-UI-04 | Export | CSV export via `ShareLink` opens in Numbers |
| T-UI-05 | Accessibility | VoiceOver labels on all controls; Dynamic Type to largest size; passes Xcode Accessibility Inspector audit |
| T-UI-06 | Dark mode, iPhone small/large screens, Mac window resize | No clipping |
| T-UI-07 | Server menu bar | Shows status, connected client, last result, start/stop, quit |

## 4. Test environment

- **Server Mac:** wired Ethernet (confirmed). Record model, macOS version, port speed.
- **Clients:** dev Mac + iPhone; record models and OS versions.
- **Tools:** Xcode (current release), Instruments, Network Link Conditioner, iperf3 (Homebrew), `dns-sd`, Wireshark or `tcpdump` for T-PRIV-05.
- **Minimum OS targets (agreed 2026-12-03):** macOS 15 / iOS 18 or newer, so current APIs (Swift Testing, SwiftData, latest SwiftUI) can be used without fallbacks.

## 5. Process

1. **Before code:** this plan reviewed; open questions (Section 7) answered; decisions D1–D10 logged in `build.md`.
2. **Per feature:** write Swift Testing tests first for `SpeedTestKit`, then implement.
3. **Every commit:** unit + integration tests pass locally (`swift test` / `xcodebuild test`); pushed to GitHub and local clone (Project rule 2). Optional: GitHub Actions on a macOS runner for unit tests.
4. **Per milestone:** run accuracy suite (3.5) and segment matrix (3.6); results saved to `docs/test-results/YYYY-MM-DD.md`.
5. **Release gate (v1):** all unit/integration green; T-ACC-01 to 06 pass; every real segment in 3.6 tested on both clients; 7-day soak passes.

## 6. Milestones mapped to tests

| Milestone | Deliverable | Must pass |
|---|---|---|
| M1 | `SpeedTestKit` protocol + math | T-UNIT-* |
| M2 | Server + Mac client on loopback | T-INT-*, T-DISC-01/02 |
| M3 | iPhone client | T-DISC-03, T-PRIV-* |
| M4 | Accuracy tuning | T-ACC-*, T-PERF-02 |
| M5 | History, charts, export | T-DATA-*, T-UI-* |
| M6 | Hardening | T-SRV-*, T-SEC-*, segment matrix |

## 7. Questions

### Answered 2026-12-03
1. Network segments at home: **one** (single LAN).
2. Server Mac: **wired**; allowed to sleep when idle (blocked only during a test — confirm).
3. Minimum OS: **macOS 15 / iOS 18+**.
4. GitHub repo name: **Local_Speed_Test** (visibility to confirm; assumed private).

### Still open
5. Should clients ever test from outside the home (e.g., over Tailscale), or LAN only for v1? (Assumed LAN only.)
6. Pairing code (T-SEC-03), or is the LAN trusted? (Assumed trusted; no pairing in v1.)
7. Should results sync between iPhone and Mac (CloudKit via SwiftData), or stay on each device? (Assumed on-device only in v1.)
