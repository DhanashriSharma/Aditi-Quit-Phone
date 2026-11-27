# Quit Phone: Architecture

| | |
|---|---|
| Version | 1.0 (draft for sign-off) |
| Date | 27 Nov 2026 |
| Status | Proposed. Needs approval from Dhanashri and Vikas before Phase 1 starts |
| Fixed inputs | .NET MAUI for the app, MySQL as the database |
| Related | [RESEARCH.md](RESEARCH.md) (what and why), [TEARDOWN.md](TEARDOWN.md) (reference behavior), [TECHNOLOGY.md](TECHNOLOGY.md) (stack and versions), [BUILD-PLAN.md](BUILD-PLAN.md) (phases and dates) |

---

## 1. Goals and constraints

| Goal | What it means for the architecture |
|---|---|
| Feature parity with the reference app | Every flow in TEARDOWN.md must be possible: launcher, app interception, overlays, blocking, notification filter |
| Free forever | No billing, no paywall, no account required |
| Private by design | Personal data (usage, notifications, app list) never leaves the phone in v1 |
| Works offline | Every core feature works with no internet |
| Feels instant | The home screen is the most-used screen on the phone; it must open and respond immediately |
| Battery friendly | No always-on foreground service, no polling loops |
| Google Play compliant | Accessibility, package visibility and data-safety rules respected from day one |

| Constraint | Source |
|---|---|
| .NET MAUI for the mobile app | Team decision |
| MySQL for the database | Team decision |
| Android only in v1 | iOS does not allow third-party launchers or app interception outside Apple's Screen Time framework |
| Target API 36 (Android 16) | Google Play requirement since 31 Aug 2026 |

---

## 2. Key decisions

| # | Decision | Why | Rejected alternative |
|---|---|---|---|
| D1 | **The phone stores data in SQLite. MySQL runs on our server only** | MySQL is a server database and cannot run inside an Android app. A phone app must also never hold database credentials, so it reaches MySQL only through our API | App connecting directly to MySQL (credentials would be extractable from the APK; would not work offline) |
| D2 | **Backend v1 is read-only config and content, with no personal data** | Keeps the "No data collected" promise true while giving us remote control over rules, content and app versions | Uploading usage data to MySQL (breaks the privacy promise, adds legal duties under India's DPDP Act) |
| D3 | One MAUI app with clean layering (MVVM + domain core) | Domain logic is unit-testable without a phone; UI and Android code stay thin | Logic inside pages or Android services |
| D4 | **App detection through an AccessibilityService, event driven** | Instant reaction to app switches, no foreground service, no persistent notification (a top complaint about the original) | Usage-stats polling with a foreground service (battery cost, permanent notification) |
| D5 | Rules are evaluated when an app opens, not by alarms | Schedules and blocks are checked at the moment of use, so we need no exact alarms (restricted on Android 14+) | Exact alarms to switch schedules on and off |
| D6 | **Overlays are native Android views in accessibility overlay windows** | Accessibility overlay windows need no "display over other apps" permission and appear instantly; MAUI pages cannot be reliably hosted from a background service | MAUI pages for overlays |
| D7 | Short-video detection rules can be updated from the server | YouTube and Instagram change their UI often; server rules let us fix detection without an app release | Hard-coded detectors only |
| D8 | No third-party analytics, ads or tracking SDKs | Privacy differentiator; simpler Play Data safety form | Firebase, Mixpanel (used by the original) |

Every decision is behind an interface so it can be swapped later (for example, D4 has a usage-stats fallback implementation).

---

## 3. System context

```mermaid
flowchart LR
    user(["Phone user"])
    admin(["Quit Phone team"])
    subgraph phone["Android phone"]
        app["Quit Phone app<br/>.NET MAUI"]
        os["Android OS services<br/>accessibility, notifications,<br/>usage stats, launcher apps"]
        sqlite[("SQLite<br/>on device")]
    end
    subgraph cloud["Our server"]
        api["Config API<br/>ASP.NET Core"]
        mysql[("MySQL")]
    end
    user --> app
    app <--> os
    app <--> sqlite
    app -- "HTTPS GET, anonymous,<br/>config and content only" --> api
    admin -- "admin endpoints" --> api
    api <--> mysql
```

---

## 4. Containers

| Container | Technology | Responsibility | Data it holds |
|---|---|---|---|
| Quit Phone app | .NET MAUI (.NET 11), Android target | Launcher UI, settings, interception logic, overlays, stats | Nothing on its own; uses SQLite and Preferences |
| Local database | SQLite (app-private storage) | All user data: app preferences, blocks, schedules, sessions, filtered notifications | Personal data, never uploaded in v1 |
| Preferences | MAUI Preferences (Android SharedPreferences) | Simple settings: theme, font, toggles | Settings |
| Config API | ASP.NET Core (.NET 10 LTS), Docker container | Serve config, detector rules, content, minimum supported version; admin endpoints for the team | None about users |
| Server database | MySQL 9.7 LTS | Config, detector rules, content, release info | No personal data in v1 |

---

## 5. Mobile app

### 5.1 Layers

```mermaid
flowchart TB
    subgraph app["QuitPhone.App (MAUI)"]
        ui["Presentation<br/>XAML pages + ViewModels"]
        plat["Platforms/Android<br/>AccessibilityService, NotificationListener,<br/>OverlayManager, LauncherApps, UsageStats"]
    end
    subgraph core["QuitPhone.Core (no MAUI, no Android)"]
        appsvc["Application services<br/>use cases"]
        domain["Domain<br/>entities, RulesEngine,<br/>SessionStateMachine"]
        ports["Interfaces<br/>repositories, clock, device actions"]
    end
    infra["QuitPhone.Infrastructure<br/>SQLite repositories, ConfigClient, Preferences"]
    ui --> appsvc
    plat --> appsvc
    appsvc --> domain
    appsvc --> ports
    infra -. implements .-> ports
    plat -. implements .-> ports
```

Rule: `QuitPhone.Core` references nothing from MAUI or Android. Everything that decides "should this app be blocked now?" lives there and is covered by unit tests.

### 5.2 Solution structure

```
QuitPhone.sln
src/
  QuitPhone.App/              MAUI app, net11.0-android
    Pages/  ViewModels/  Controls/  Resources/
    Platforms/Android/
      Services/               AccessibilityService, NotificationListenerService
      Overlays/               native overlay views + OverlayManager
      Launcher/               LauncherApps provider, package change listener
      Device/                 lock, notification shade, monochrome, usage stats
  QuitPhone.Core/             net11.0, domain + rules engine + interfaces
  QuitPhone.Infrastructure/   net11.0, SQLite repositories, config client
  QuitPhone.Contracts/        net10.0, API DTOs shared by app and API
  QuitPhone.Api/              net10.0, ASP.NET Core
  QuitPhone.Api.Data/         net10.0, Dapper + MySqlConnector, DbUp migrations
tests/
  QuitPhone.Core.Tests/
  QuitPhone.Infrastructure.Tests/
  QuitPhone.Api.Tests/        includes MySQL integration tests (Testcontainers)
db/migrations/                versioned .sql files
docs/
```

### 5.3 Android components

| Component | Kind | Purpose |
|---|---|---|
| `MainActivity` | MAUI host activity with `HOME` + `DEFAULT` intent filter, `singleTask` | The launcher. Hosts Home and App list pages |
| `MainActivityNoHome` | Activity alias with only the `LAUNCHER` category | Lets the app run when it is not the default home (matches the reference app) |
| `QuitPhoneAccessibilityService` | AccessibilityService | Foreground app detection, overlays, short-video detection, lock screen, open notification shade, per-app monochrome switching |
| `NotificationFilterService` | NotificationListenerService | Filter, store and later re-show notifications |
| `LauncherApps.Callback` | Registered at runtime | Keep the installed-app list fresh on install, update, remove |

Permissions and why:

| Permission | Why | Play declaration |
|---|---|---|
| `QUERY_ALL_PACKAGES` | A launcher must list every app | Yes, "launcher" use case |
| `BIND_ACCESSIBILITY_SERVICE` (service) | Core blocking and reminders | Yes, Accessibility API declaration + prominent disclosure |
| `BIND_NOTIFICATION_LISTENER_SERVICE` (service) | Notification filter | No form; user grants in Settings |
| `PACKAGE_USAGE_STATS` | Screen time stats and suggestions | User grants in Settings |
| `POST_NOTIFICATIONS` | Schedule reminders, notification digest | Runtime prompt |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Keep the service alive on aggressive OEMs (Xiaomi, Vivo, Oppo) | Justify in policy review |
| `WRITE_SECURE_SETTINGS` | Monochrome mode only; granted once via ADB or Shizuku | None (cannot be granted from the app) |
| `SYSTEM_ALERT_WINDOW` | Only for the fallback detection mode (D4); not requested in the default mode | Runtime settings screen |
| `INTERNET` | Config API | None |

Not requested (unlike the original): advertising ID, ad attribution, install referrer, billing, foreground service, exact alarms.

### 5.4 Detection and rules engine

How an app switch is handled:

```mermaid
sequenceDiagram
    participant OS as Android
    participant AS as AccessibilityService
    participant SC as SessionCoordinator
    participant RE as RulesEngine
    participant DB as SQLite
    participant OV as OverlayManager
    OS->>AS: window state changed (package)
    AS->>AS: ignore own app, launcher, keyboard, system UI
    AS->>SC: ForegroundAppChanged(package, time)
    SC->>RE: Evaluate(package, now)
    RE->>DB: blocks, schedules, limits, app rules
    RE-->>SC: Decision
    alt Blocked
        SC->>AS: go home
        SC->>OV: show Blocked screen
    else Needs launch delay or time prompt
        SC->>OV: show card over the app
    else Allowed
        SC-->>AS: nothing
    end
```

Decision priority (first match wins):

| Order | Check | Result |
|---|---|---|
| 1 | Manual block active (app or its folder) | Blocked until end time |
| 2 | Blocking schedule active now (day + time window) | Blocked until schedule end |
| 3 | "Exit and block" cooldown active | Blocked for N minutes |
| 4 | Daily open limit reached (our extra feature) | Blocked until midnight |
| 5 | Time reminder enabled for this app and no running session | Launch delay (if on), then time prompt |
| 6 | Running session exists | Continue, keep progress bar |
| 7 | Otherwise | Allow |

Session state machine (one active session at a time):

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> LaunchDelay: tracked app opened and delay on
    Idle --> Prompt: tracked app opened and delay off
    LaunchDelay --> Prompt: countdown done
    LaunchDelay --> Idle: Close
    Prompt --> Running: user picks minutes
    Prompt --> Idle: Close
    Running --> TimeOver: time used up
    Running --> Idle: user leaves app, session paused
    TimeOver --> ExtensionDelay: Extend
    ExtensionDelay --> Running: user picks more minutes
    TimeOver --> Idle: Take me out
    TimeOver --> Blocked: Block app or Exit and block
    Blocked --> Idle: block expires
```

Reliability rules:

| Risk | Handling |
|---|---|
| Process killed during a session | Session end time is saved in SQLite at start; when the service reconnects it restores the timer |
| Timer accuracy | `Handler.PostDelayed` on the service thread; checked again on every window event |
| Leaving and re-entering the app | Session stays valid until its end time (same as reference) |
| Clock or timezone change | All times stored in UTC; schedules evaluated in local time at check time |

### 5.5 Overlays

| Overlay | Window flags | Notes |
|---|---|---|
| Launch delay card | Touchable, not focusable | Countdown ring, options blurred until done |
| Time prompt card | Touchable; focusable only while typing custom minutes | 5 / 10 / 15 + custom stepper |
| Floating progress bar | Not touchable, not focusable | Thin bar under the status bar |
| Time-over card | Touchable | Extend, Take me out, Block |
| Blocked screen | Full screen, touchable | Shown over our launcher after sending the user home |
| Short-video toast | Not touchable | Shown after bouncing the user back |

All overlays are built in C# with native Android views in `Platforms/Android/Overlays`, using the same design tokens as the MAUI theme (one `DesignTokens` class in Core, mapped to Android colors and MAUI resources). Window type is `TYPE_ACCESSIBILITY_OVERLAY`; in fallback mode it is `TYPE_APPLICATION_OVERLAY`.

### 5.6 Launcher UI

| Area | Approach |
|---|---|
| Home and App list | Two horizontal pages in one root view (CarouselView or a custom swipe container, chosen in Phase 0 spike) |
| App list | `CollectionView` with text rows, live search, custom A to Z index control |
| Settings, stats, block, schedules | Shell routes pushed on top of the launcher root |
| Custom drawing | `GraphicsView` (Microsoft.Maui.Graphics) for battery ring, schedule dial, countdown ring, slide-to-confirm |
| Charts | LiveCharts2 or GraphicsView (decided in Phase 0) |
| Theming | One ResourceDictionary of tokens; theme, font and size switch at runtime |
| Gestures | Swipe and double-tap recognizers on the home surface; shade and lock go through the accessibility service |
| App icons | None; the app is text only, which keeps the launcher fast |

### 5.7 Local data model (SQLite)

```mermaid
erDiagram
    APP_PREF ||--o{ BLOCK : "can have"
    FOLDER ||--o{ APP_PREF : contains
    FOLDER ||--o{ BLOCK : "can have"
    SCHEDULE ||--o{ SCHEDULE_APP : lists
    APP_PREF ||--o{ USAGE_SESSION : records
    APP_PREF {
        string PackageName PK
        string UserHandle
        string CustomLabel
        bool IsHidden
        bool IsFavorite
        int FavoriteOrder
        int FolderId FK
        bool ReminderEnabled
        bool MonochromeEnabled
        bool NotificationsAllowed
        int DailyOpenLimit
    }
    FOLDER {
        int Id PK
        string Name
        int SortOrder
    }
    BLOCK {
        int Id PK
        string PackageName
        int FolderId
        datetime StartsAtUtc
        datetime EndsAtUtc
        string Source
    }
    SCHEDULE {
        int Id PK
        string Name
        int StartMinute
        int EndMinute
        int DaysMask
        bool NotifyBefore
        bool Enabled
    }
    SCHEDULE_APP {
        int ScheduleId FK
        string PackageName
    }
    USAGE_SESSION {
        int Id PK
        string PackageName
        datetime StartedAtUtc
        int PlannedMinutes
        datetime EndsAtUtc
        string Outcome
    }
```

Other tables: `ActiveSession` (single row, for crash recovery), `FilteredNotification` (package, title, text, posted time; purged after 7 days), `DetectorRuleCache`, `ContentCache`, `DailyUsageCache`.

Data protection on device:

| Rule | How |
|---|---|
| Stays private | Database in app-private storage |
| Not copied to Google cloud backup | Exclude the database from Android Auto Backup (data extraction rules) |
| Notification text kept short-lived | Auto purge after 7 days |
| User can take data with them | Export and import settings as a file (P1 feature) |

### 5.8 Default lists by app category

The reference app preselects distracting apps (social, video, games) and allows useful apps in the notification filter. We do the same with Android's `ApplicationInfo.Category`:

| Category | Reminder and schedule default | Notification filter default |
|---|---|---|
| Social, Video, Game, News | On | Filtered |
| Productivity, Maps, Audio (calls), others | Off | Allowed |
| Unknown category | Off | Allowed |

A server-provided package list can override wrong categories (D7 pipeline).

---

## 6. Backend (Config API + MySQL)

### 6.1 Endpoints (v1)

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/v1/config?appVersion=&locale=` | Minimum supported version, feature flags, detector rules version | None (anonymous) |
| GET | `/v1/detector-rules?since=` | Short-video detection selectors per app and app version | None |
| GET | `/v1/content?locale=` | Tips, intention prompts, onboarding text updates | None |
| GET | `/health` | Uptime checks | None |
| POST/PUT/DELETE | `/admin/...` | Team edits rules and content | API key + IP allowlist (v1) |

Client behavior: fetch at most once every 24 hours and after an app update, use `ETag` caching, and always fall back to the last cached copy plus built-in defaults. The app works fully if the server is down.

### 6.2 MySQL schema (v1)

| Table | Key columns |
|---|---|
| `app_release` | version_code, min_supported, notes, released_at |
| `feature_flag` | key, enabled, min_version, max_version |
| `detector_rule` | id, target_package, target_version_range, rule_json, active, updated_at |
| `content_item` | id, type, locale, body, active, sort_order |
| `schema_version` | managed by DbUp |

Reserved for P2 (opt-in only, not built in v1): `user_account`, `backup_blob` (encrypted on the phone before upload), `partner_link`.

### 6.3 Server rules

| Rule | Detail |
|---|---|
| No user identifiers | No device ID, no account, no install ID in requests |
| Logs | No IP storage in application logs; proxy logs kept 7 days maximum |
| Database exposure | MySQL reachable only from the API network, never public |
| Secrets | Connection strings and admin key in environment secrets, never in the repo |
| Migrations | DbUp runs versioned scripts from `db/migrations` on deploy |
| Hosting | Docker container + managed MySQL in an India region (provider decision in TECHNOLOGY.md) |

---

## 7. Cross-cutting concerns

### 7.1 Security and privacy

| Topic | Approach |
|---|---|
| Play Data safety | v1 declares "No data collected" and "No data shared" |
| Accessibility use | Prominent disclosure screen before enabling (pattern from the reference app's Precision mode), `isAccessibilityTool=false`, declaration video |
| Transport | HTTPS only, cleartext traffic disabled |
| Code safety | Release builds trimmed; no secrets in the app |
| Dependencies | Only permissive licenses; vulnerability scan in CI |

### 7.2 Performance budgets

| Metric | Budget | Measured on |
|---|---|---|
| Cold start to usable home | under 1.5 s | Release build, mid-range phone (e.g. Redmi or Moto G) |
| Home key to home visible (warm) | under 300 ms | Same |
| App switch to overlay visible | under 300 ms | Same |
| App list search response | under 50 ms per keystroke for 300 apps | Same |
| Memory (launcher idle) | under 150 MB | Same |
| Battery (service, 24 h) | under 2% | Same |
| AAB download size | under 40 MB | Play Console |

### 7.3 Localization and accessibility

| Topic | Approach |
|---|---|
| Languages | English, Hindi, Marathi at launch via `.resx` resources; no hard-coded strings |
| Text scaling | Respect system font scale on top of our font-size setting |
| Screen readers | TalkBack labels on all controls, including overlays |

### 7.4 Observability

| Where | What |
|---|---|
| Phone | Rolling local log file (7 days); "Export diagnostics" button that creates a file the user can choose to email. Nothing is sent automatically |
| Server | Structured logs, request metrics, uptime check on `/health` |

---

## 8. Future evolution

| Item | Architectural hook |
|---|---|
| iOS version | Core, Infrastructure and Contracts are platform neutral; iOS would add a Screen Time (FamilyControls) platform layer, not a launcher |
| Opt-in accounts and cloud backup (P2) | Reserved MySQL tables; client-side encryption before upload |
| Accountability partner (P2) | New API endpoints + `partner_link`; opt-in only |
| Website blocking | Extend detector rules to browsers (URL bar node) |
| Fallback detection mode | `IForegroundAppMonitor` interface already has a usage-stats implementation slot |
