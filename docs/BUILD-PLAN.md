# Quit Phone: Build Plan

| | |
|---|---|
| Version | 1.0 (draft for sign-off) |
| Date | 27 Nov 2026 |
| Start | Monday 30 Nov 2026 |
| Target | Production rollout from Monday 5 Apr 2027 |
| Related | [ARCHITECTURE.md](ARCHITECTURE.md), [TECHNOLOGY.md](TECHNOLOGY.md), [TEARDOWN.md](TEARDOWN.md) (parity reference), [RESEARCH.md](RESEARCH.md) (extra features) |

---

## 1. Assumptions

| Item | Assumption (change dates if different) |
|---|---|
| Team | 2 MAUI developers, 1 backend developer (half time), 1 QA (half time from Phase 2), Dhanashri as product owner and UX lead, Vikas as reviewer |
| Sprints | 2 weeks, demo to Vikas at the end of each sprint |
| Holidays | 25 Dec, 1 Jan, 26 Jan have buffer built into the phases around them |
| Play Console account | Personal account. This adds a mandatory closed test (12 testers, 14 days). An organization account skips it but needs a D-U-N-S number (can take up to 30 days) |
| Scope | Full parity (TEARDOWN.md) + the P1 extras from RESEARCH.md section 6. P2 items are after launch |

---

## 2. Timeline

| Phase | Weeks | Dates | Outcome |
|---|---|---|---|
| 0. Foundations and spikes | W1 to W2 | 30 Nov to 11 Dec | Risky Android features proven in MAUI; go/no-go decision |
| 1. Launcher core | W3 to W5 | 14 Dec to 1 Jan | Usable text launcher: home, app list, favorites, settings shell |
| 2. Detection and time reminder loop | W6 to W8 | 4 Jan to 22 Jan | Core loop working: delay, prompt, progress bar, time-over |
| 3. Blocking and schedules | W9 to W10 | 25 Jan to 5 Feb | Block, Block now, blocked screen, schedules, strict mode, open limits |
| 4. Filters and device features | W11 to W12 | 8 Feb to 19 Feb | Notification filter + digest, short videos, consent, monochrome, gestures |
| 5. Stats, onboarding, extras | W13 to W14 | 22 Feb to 5 Mar | Screen time, tips, backup, languages, P1 extras complete |
| Backend track (parallel) | W3 to W10 | 14 Dec to 5 Feb | Config API + MySQL live, integrated in Phase 4 |
| 6. Hardening and store prep | W15 to W16 | 8 Mar to 19 Mar | Device matrix passed, budgets met, store listing and declarations final |
| 7. Closed testing (runs alongside Phase 6) | W15 to W18 | 8 Mar to 2 Apr | 12+ testers for 14+ continuous days (8 Mar to 22 Mar), then production access request and Google review |
| 8. Production rollout | W19 onward | from 5 Apr 2027 | Staged rollout 10%, 50%, 100% |

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section App
    Foundations and spikes   :p0, 2026-11-30, 12d
    Launcher core            :p1, 2026-12-14, 19d
    Detection and reminders  :p2, 2027-01-04, 19d
    Blocking and schedules   :p3, 2027-01-25, 12d
    Filters and device       :p4, 2027-02-08, 12d
    Stats onboarding extras  :p5, 2027-02-22, 12d
    Hardening and store prep :p6, 2027-03-08, 12d
    Closed testing and review :p7, 2027-03-08, 26d
    Production rollout       :milestone, 2027-04-05, 0d
    section Backend
    Config API and MySQL     :b1, 2026-12-14, 54d
```

---

## 3. Phase details

### Phase 0: Foundations and spikes (30 Nov to 11 Dec)

Setup tasks:

| Task | Owner |
|---|---|
| Final app name and package ID (cannot change after first Play upload) | Dhanashri |
| Play Console account type decision (personal or organization) and registration | Dhanashri |
| Solution skeleton as in ARCHITECTURE.md 5.2, CI pipeline, branch protection | Dev 1 |
| Design tokens, own color palette and fonts, key screens in Figma | Dhanashri |
| Privacy policy draft (needed for Play listing) | Dhanashri |
| Test devices collected (see section 5) | QA |

Spikes (each one is a small throwaway app or branch with a pass/fail check):

| # | Spike | Pass criteria |
|---|---|---|
| S1 | MAUI 11 app as default home launcher | Release build cold start under 1.5 s on a mid-range phone; Home key returns under 300 ms; no flicker; memory under 150 MB |
| S2 | AccessibilityService written in C# | Detects every app switch within 300 ms; survives Release trimming; restarts after process kill |
| S3 | Overlay card from the service | Card with buttons and a text field shows over another app, accepts input, closes cleanly |
| S4 | NotificationListenerService in C# | Reads, cancels and stores notifications; ongoing notifications untouched |
| S5 | Two-page swipe root (home and app list) | Smooth 60 fps swipe with a 300-app list |
| S6 | Charts and custom drawing on .NET 11 | LiveCharts2 or GraphicsView renders the stats screen smoothly |
| S7 | Release package checks | AAB builds with targetSdk 36, passes 16 KB page size check, size under 40 MB |

**Go/no-go gate (11 Dec):** if S1, S2 or S3 fails, we apply the escape hatch from TECHNOLOGY.md section 3 (Kotlin library for platform services, MAUI for UI) and re-plan Phase 2 by one week.

### Phase 1: Launcher core (14 Dec to 1 Jan)

| Scope | Reference |
|---|---|
| Home: clock, date, battery ring, favorites, phone and camera shortcuts | TEARDOWN 3 |
| App list: live search, Enter opens first match, recently installed, A to Z index | TEARDOWN 4 |
| App menu: favorites, rename, hide, folders, uninstall, app info | TEARDOWN 5 |
| Settings shell with all groups; Home screen and Display groups working (formats, themes, fonts, font size) | TEARDOWN 8.6, 8.7 |
| Default launcher request flow and non-launcher mode | ARCHITECTURE 5.3 |
| Local database, repositories, `.resx` strings from day one | ARCHITECTURE 5.7 |

Exit criteria: a tester can use it as their daily launcher for a full day without crashes; performance budgets from S1 still hold.

### Phase 2: Detection and time reminder loop (4 Jan to 22 Jan)

| Scope | Reference |
|---|---|
| Accessibility service, SessionCoordinator, RulesEngine, session state machine | ARCHITECTURE 5.4 |
| Overlays: launch delay, time prompt (5 / 10 / 15 / custom), floating progress bar, time-over card with Extend delay | TEARDOWN 7 |
| "When time is over" options: extension delay, exit and block for N min, only remind | TEARDOWN 7.1 |
| In-app time reminder settings + per-app list with category defaults | ARCHITECTURE 5.8 |
| Our extra: intention prompt during launch delay | RESEARCH 6 (P1) |
| Prominent disclosure screen before accessibility is enabled | TEARDOWN 8.3 |

Exit criteria: every row of the TEARDOWN 7.2 flow table reproduced on 3 devices; session survives a forced process kill; RulesEngine unit test coverage above 90%.

### Phase 3: Blocking and schedules (25 Jan to 5 Feb)

| Scope | Reference |
|---|---|
| Block one app or a folder: 11-step slider, slide to confirm, usage line, suggestions | TEARDOWN 6.1 |
| Block now (multi-app) | TEARDOWN 6.2 |
| Blocked screen | TEARDOWN 6.3 |
| Blocking schedules: list, circular dial editor, days, notify-before, app chips | TEARDOWN 6.4 |
| Our extras: daily open limits, strict mode with friction-based emergency unlock | RESEARCH 6 (P1) |

Exit criteria: blocks and schedules enforced correctly across midnight, timezone change and reboot (unit + device tests).

### Phase 4: Filters and device features (8 Feb to 19 Feb)

| Scope | Reference |
|---|---|
| Notification filter: tabs, allowlist with category defaults, filtered list | TEARDOWN 8.1 |
| Our extra: notification digest at chosen times | RESEARCH 6 (P1) |
| Short-video blocking for YouTube, Instagram, Facebook, Snapchat with server rules | TEARDOWN 8.2, ARCHITECTURE D7 |
| Gestures: swipe up app, swipe down shade, double-tap lock | TEARDOWN 3 |
| Monochrome mode with an in-app guided setup (instead of emailed instructions) | TEARDOWN 8.4 |
| Config API integration (fetch, cache, fallback) | ARCHITECTURE 6.1 |

Exit criteria: short-video detection works on the current versions of all 4 apps; the app works with the server switched off.

### Phase 5: Stats, onboarding, extras (22 Feb to 5 Mar)

| Scope | Reference |
|---|---|
| Screen time screen: trends, most used apps, productivity split, recommended actions | TEARDOWN 8.5 |
| Our extra: "time saved" view instead of the original's "money lost" paywall framing | TEARDOWN 9 |
| Onboarding tips (9 steps, interactive where needed), written in our own words | TEARDOWN 10 |
| Our extras: today's focus line on home, backup and restore to a file | RESEARCH 6 (P1) |
| Hindi and Marathi translations | RESEARCH 6 (P1) |
| Background permission guidance per phone brand | ARCHITECTURE 5.3 |
| Play Console: app created, app content declarations drafted, closed track and tester list ready, 20 testers recruited | Section 3, Phase 7 |

Exit criteria: feature freeze and release candidate ready to upload on 8 Mar. Parity checklist (section 4) at 100% for in-scope items.

### Backend track (14 Dec to 5 Feb, half-time developer)

| Weeks | Scope |
|---|---|
| W3 to W4 | API skeleton, Docker, MySQL schema v1, DbUp migrations, CI |
| W5 to W6 | Config, detector-rules and content endpoints with ETag caching |
| W7 to W8 | Admin endpoints (API key + IP allowlist), seed data, integration tests with Testcontainers |
| W9 to W10 | Hosting setup, backups, uptime check, production deploy |

Exit criteria: API live in an India region, MySQL not publicly reachable, restore from backup tested once.

### Phase 6: Hardening and store prep (8 Mar to 19 Mar)

| Area | Tasks |
|---|---|
| Quality | Full device matrix run, battery test (24 h), memory and startup budgets, accessibility (TalkBack) pass |
| Security | CodeQL clean, dependency scan clean, no secrets in repo or app |
| Store | Listing text and screenshots (our own design), feature graphic, privacy policy URL live |
| Declarations | Data safety ("No data collected"), Accessibility API declaration + demo video, QUERY_ALL_PACKAGES declaration, battery optimization justification, content rating, target audience |
| Release | Signed AAB, Play App Signing enrolled, version 1.0.0 |

### Phase 7: Closed testing (8 Mar to 2 Apr, alongside Phase 6)

| Date | Step |
|---|---|
| 8 Mar | Release candidate on the closed track; all testers opted in the same day |
| 8 Mar to 22 Mar | 14 continuous days of testing; Phase 6 fixes shipped to the closed track |
| 23 Mar | Apply for production access with a summary of testing |
| 23 Mar to 2 Apr | Google review (buffer of about 10 days) |

| Rule | Plan |
|---|---|
| Minimum | 12 testers opted in continuously for 14 days (personal accounts created after 13 Nov 2023) |
| Buffer | Recruit 20 testers so drop-outs do not reset the count |
| Feedback | In-app "send feedback" (creates an email the tester chooses to send) |
| Fixes | Ship updates to the closed track; never remove testers |

### Phase 8: Production rollout (from 5 Apr 2027)

Staged rollout 10%, then 50% after 3 days without crash spikes, then 100%. Watch Play Console vitals (ANR, crashes) daily for the first two weeks.

---

## 4. Parity checklist (tracked every sprint)

Each row of TEARDOWN.md becomes a ticket. Status is reviewed at every sprint demo.

| Area | Source | Phase |
|---|---|---|
| Home screen and gestures | TEARDOWN 3 | 1, 4 |
| App list and app menu | TEARDOWN 4, 5 | 1 |
| Time reminder loop | TEARDOWN 7 | 2 |
| Blocking and schedules | TEARDOWN 6 | 3 |
| Notification filter, short videos, precision consent, monochrome | TEARDOWN 8.1 to 8.4 | 2, 4 |
| Settings groups and options | TEARDOWN 8.6, 8.7 | 1 to 5 |
| Screen time and onboarding | TEARDOWN 8.5, 10 | 5 |
| P1 extras | RESEARCH 6 | 2 to 5 |

---

## 5. Testing strategy

| Level | What | When |
|---|---|---|
| Unit | RulesEngine, session state machine, schedule math, category defaults, config parsing | Every commit (CI) |
| Integration | SQLite repositories; API + MySQL via Testcontainers | Every commit (CI) |
| Device | Scripted flows from TEARDOWN.md on the device matrix | Every sprint |
| Exploratory | Daily use as main launcher by the team | From Phase 1 |
| Parity review | Side-by-side with the reference app | End of Phases 1 to 5 |

Device matrix (India market focus):

| Brand / skin | Android versions | Why |
|---|---|---|
| Motorola (near-stock) | 17 | Already available |
| Samsung (One UI) | 14, 15 | Largest share |
| Xiaomi / Redmi (HyperOS) | 14, 15 | Aggressive background limits |
| Vivo / iQOO (Funtouch OS) | 14 | Aggressive background limits |
| Oppo / Realme (ColorOS) | 13, 15 | Aggressive background limits |
| OnePlus (OxygenOS) | 15 | Popular |
| Pixel (emulator acceptable) | 16 | Reference behavior |
| Any device | 8.0 (API 26) | Minimum supported version |

---

## 6. Definition of done (every ticket)

| Check | |
|---|---|
| Code reviewed on a feature branch, merged with `--no-ff` | |
| Unit tests for any logic; CI green | |
| Tested on at least 2 physical devices | |
| All text in `.resx`; TalkBack labels set | |
| No new analyzer warnings | |
| Docs updated if behavior differs from TEARDOWN.md | |

---

## 7. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Play rejects the accessibility use | Medium | High | Prominent disclosure, clear declaration, demo video, follow the reference app's pattern; usage-stats fallback mode ready |
| MAUI 11 startup or memory misses budget | Medium | High | Spike S1 gate; text-only UI; Kotlin escape hatch for platform layer |
| CoreCLR runtime issues (new in .NET 11) | Medium | Medium | Stay on latest MAUI 11 servicing; report issues early |
| OEMs kill the service in the background | High | High | Battery exemption, per-brand guidance screens, device matrix testing |
| YouTube or Instagram UI changes break short-video detection | High | Medium | Server-updatable rules (D7), monthly check |
| Closed test resets due to tester drop-outs | Medium | Medium | Recruit 20, not 12 |
| Team new to Android internals | Medium | Medium | Spikes in Phase 0, pair programming on platform code |
| Scope creep from extras | Medium | Medium | P2 items frozen until after launch |
| Backend delays | Low | Low | App works without the server; integrate in Phase 4 |

---

## 8. Decisions needed before Phase 0 ends

| # | Decision | Owner | Needed by |
|---|---|---|---|
| 1 | Final app name and package ID | Dhanashri | 4 Dec |
| 2 | Play Console account: personal or organization | Dhanashri | 4 Dec |
| 3 | Hosting provider for API + MySQL (TECHNOLOGY.md section 9) | Dhanashri + Vikas | 11 Dec |
| 4 | Team members and allocation (affects all dates) | Dhanashri | 4 Dec |
| 5 | Repo visibility (currently public) | Dhanashri | 4 Dec |
