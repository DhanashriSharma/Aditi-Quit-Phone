# Quit Phone: Technology

| | |
|---|---|
| Version | 1.0 (draft for sign-off) |
| Date | 27 Nov 2026 |
| Fixed inputs | .NET MAUI (app), MySQL (database) |
| Related | [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD-PLAN.md](BUILD-PLAN.md) |

This document replaces the Kotlin stack proposed in RESEARCH.md section 7.

---

## 1. Stack at a glance

| Layer | Choice | Version | License |
|---|---|---|---|
| Mobile app framework | .NET MAUI | .NET 11 (MAUI 11) | MIT |
| App language | C# | C# 15 | |
| UI pattern | MVVM with CommunityToolkit.Mvvm | latest stable | MIT |
| UI helpers | CommunityToolkit.Maui | latest stable for .NET 11 | MIT |
| Custom drawing | Microsoft.Maui.Graphics (`GraphicsView`) | ships with MAUI | MIT |
| Charts | LiveCharts2 (fallback: GraphicsView) | latest stable | MIT |
| On-device database | SQLite via sqlite-net-pcl + SQLitePCLRaw bundle | latest stable | MIT / Apache 2.0 |
| On-device settings | MAUI Preferences | ships with MAUI | MIT |
| Android target | compileSdk 36, targetSdk 36, minSdk 26 (Android 8.0) | | |
| Backend framework | ASP.NET Core Web API | .NET 10 LTS | MIT |
| Server database | MySQL | 9.7 LTS (8.4 LTS acceptable) | GPL server (we only run it, no distribution) |
| Data access | Dapper + MySqlConnector | latest stable | Apache 2.0 / MIT |
| DB migrations | DbUp with versioned SQL scripts | latest stable | MIT |
| API logging | Serilog | latest stable | Apache 2.0 |
| Containers | Docker | | |
| CI/CD | GitHub Actions | | |
| Code scanning | GitHub CodeQL (C#), Dependabot, secret scanning | | |
| Unit tests | xUnit v3 + NSubstitute + Shouldly | latest stable | Apache 2.0 / BSD |
| Integration tests | Testcontainers for .NET (MySQL) | latest stable | MIT |
| UI automation (later) | Appium | | Apache 2.0 |

Every library must have a permissive license. Check the license again before each version upgrade.

---

## 2. Why .NET 11 and not .NET 10 for the app

| Fact | Source |
|---|---|
| .NET 11 shipped on 10 Nov 2026 (Standard Term Support, 2 years) | Microsoft .NET announcement |
| .NET 10 is the LTS release (3 years, to about Nov 2028) | .NET support policy |
| **.NET MAUI has its own policy: each MAUI version is supported only 6 months after the next one ships. MAUI 10 support ends 11 May 2027** | .NET MAUI support policy |
| MAUI 11 uses the CoreCLR runtime on Android (Mono removed for mobile) | .NET MAUI CoreCLR announcement |

Our launch is planned for April 2027 (BUILD-PLAN.md). On MAUI 10 we would be forced to migrate one month after launch. On MAUI 11 we are supported until about May 2028.

Risk: CoreCLR on Android is new, and Microsoft acknowledges startup regressions in some larger apps. Mitigation: Phase 0 spike S1 measures Release-build cold start on real devices against our 1.5 s budget before we commit (see BUILD-PLAN.md).

The **backend stays on .NET 10 LTS** (no MAUI involved, longer support). `QuitPhone.Contracts` targets net10.0 so both sides share it.

---

## 3. MAUI for this app: honest trade-offs

| Area | Strength | Risk | Mitigation |
|---|---|---|---|
| Team skills | C# across app and server, one language | Team is new to Android internals (accessibility, launcher) | Phase 0 spikes, platform code isolated in `Platforms/Android` |
| Android APIs | Full access to every Android API from C# (AccessibilityService, NotificationListener, WindowManager, UsageStats) | Fewer C# samples than Kotlin; AndroidX binding versions can lag | Translate Android docs directly; pin binding packages |
| Launcher responsiveness | AOT and trimming available in Release | Larger runtime than native; CoreCLR startup is new | Text-only UI (no icon loading), lazy pages, startup budget gate |
| Overlays from a service | Native Android views in C# are instant | MAUI pages are not reliably hosted from a service | Overlays built as native views (ARCHITECTURE.md D6) |
| App size | | Larger than a Kotlin app | Trimming, budget under 40 MB |
| Future iOS | Core and data layers reusable | iOS cannot have a launcher | iOS later as a Screen Time app, sharing Core |

**Escape hatch:** if a Phase 0 spike fails a budget, we keep MAUI for the UI and move only the platform services (accessibility, overlays) into a small Kotlin library, consumed through a .NET Android binding project. This keeps the decision reversible at low cost.

---

## 4. Where MySQL fits

| Question | Answer |
|---|---|
| Can MySQL run on the phone? | No. MySQL is a server database. Android apps use SQLite on the device |
| Can the app talk to MySQL directly? | It must not. Credentials inside an APK can be extracted by anyone. The app talks only to our API, and the API talks to MySQL |
| What goes into MySQL in v1? | Config, feature flags, short-video detection rules, content (tips, prompts), app release info. **No personal data** |
| What stays on the phone? | Everything personal: app list, favorites, blocks, schedules, usage sessions, filtered notifications |
| When would personal data reach MySQL? | Only in P2, only opt-in (account + encrypted backup, accountability partner) |

### 4.1 MySQL version

MySQL 9.7 is the current LTS (April 2026). If the chosen managed host only offers 8.4 LTS, 8.4 is acceptable: it is supported, and the upgrade path 8.4 to 9.7 is officially supported.

### 4.2 Data access choice

| Option | Status Nov 2026 | Decision |
|---|---|---|
| EF Core 10 + Pomelo provider | No EF Core 10 release yet (latest 9.0.0) | Rejected |
| EF Core 9 + Pomelo 9 | EF Core 9 went out of support on 10 Nov 2026 | Rejected |
| EF Core 10 + Oracle `MySql.EntityFrameworkCore` | Supports EF Core 10 | Acceptable alternative |
| **Dapper + MySqlConnector** | Stable, fast, async, no provider lag | **Chosen** |

Reason: the v1 schema is five small tables. Plain SQL with Dapper avoids depending on an ORM provider that is lagging, and gives full control over queries. Migrations are versioned `.sql` files run by DbUp.

---

## 5. Android platform APIs we use

| Feature | Android API |
|---|---|
| Launcher | Activity with `HOME` intent filter, `RoleManager.ROLE_HOME` request |
| App list and changes | `LauncherApps` (+ work profiles via `UserManager`), `LauncherApps.Callback` |
| App shortcuts | `LauncherApps.GetShortcuts` (works only as default launcher) |
| App categories for defaults | `ApplicationInfo.Category` |
| Foreground app detection | `AccessibilityService` (`TYPE_WINDOW_STATE_CHANGED`) |
| Overlays | `WindowManager` with `TYPE_ACCESSIBILITY_OVERLAY` |
| Lock screen | `AccessibilityService.PerformGlobalAction(GLOBAL_ACTION_LOCK_SCREEN)` |
| Open notification shade | `PerformGlobalAction(GLOBAL_ACTION_NOTIFICATIONS)` |
| Short-video detection | Accessibility node tree of supported apps + server rules |
| Notification filter | `NotificationListenerService` |
| Screen time | `UsageStatsManager.QueryEvents` |
| Monochrome | `Settings.Secure` color correction values (needs `WRITE_SECURE_SETTINGS`) |
| Wallpaper match | `WallpaperManager` |
| Schedule reminders, digest | `WorkManager` (inexact, no exact alarms) |

---

## 6. UI building blocks

| Need | Approach |
|---|---|
| Battery ring, schedule dial, countdown ring | Custom `GraphicsView` drawables |
| Slide to confirm | Custom control (pan gesture + `GraphicsView`) |
| Chips that wrap | `FlexLayout` |
| A to Z index | Custom control over `CollectionView` |
| Duration slider with fixed steps | `Slider` mapped to a step table |
| Themes | Runtime-swappable ResourceDictionary from `DesignTokens` |

### 6.1 Fonts (all must be open license, checked before shipping)

System default, Inter, Atkinson Hyperlegible, Lexend, JetBrains Mono, Roboto Condensed, OpenDyslexic. The set is deliberately different from the reference app's.

### 6.2 Color themes

We define our own preset palette (not the reference app's 8 colors). Final palette from design in Phase 1.

---

## 7. Tools and environment

| Tool | Version / note |
|---|---|
| IDE | Visual Studio 2026 (latest update with .NET 11) or JetBrains Rider |
| .NET SDK | 11.0.x (app), 10.0.x (API) |
| MAUI workload | `dotnet workload install maui-android` |
| JDK | Version required by the .NET 11 Android workload (Microsoft OpenJDK). This PC has JDK 21; confirm in Phase 0 |
| Android SDK | Platform 36, latest build tools, emulator images API 26, 30, 34, 36 |
| Physical devices | See device matrix in BUILD-PLAN.md |
| Shizuku (optional) | For testing monochrome without a PC |
| MySQL locally | Docker image `mysql:9.7` |
| API testing | Swagger UI in development only |

---

## 8. Quality gates (CI)

Every pull of a feature branch into `main` must pass:

| Gate | Tool |
|---|---|
| Build app (Release, Android) and API | `dotnet build` / `dotnet publish` |
| Unit tests | xUnit (Core, Infrastructure, API) |
| Integration tests | Testcontainers MySQL |
| Formatting and analyzers | `dotnet format --verify-no-changes`, .NET analyzers, nullable enabled, warnings as errors in Core |
| Security | CodeQL (C#), Dependabot alerts, `dotnet list package --vulnerable`, GitHub secret scanning |
| App package checks | AAB builds, targetSdk 36, 16 KB page size compatibility |

Release builds sign the AAB with a keystore stored in GitHub encrypted secrets. The upload key and the Play App Signing key are never committed.

---

## 9. Hosting for API and MySQL (decision needed)

| Option | Pros | Cons |
|---|---|---|
| Azure App Service (Linux container) + Azure Database for MySQL Flexible Server, Central India | Managed, .NET-friendly, backups built in | Higher monthly cost; confirm MySQL 9.7 availability (else 8.4) |
| AWS App Runner or ECS + Amazon RDS MySQL, Mumbai | Managed, mature MySQL | More setup for a small team |
| One VPS with Docker Compose (API + MySQL) | Cheapest | We own patching, backups, security |
| Existing Aditi infrastructure | No new vendor | Depends on ownership of the project |

Recommendation: managed container + managed MySQL in an India region. v1 traffic is tiny (one config fetch per device per day), so the smallest tiers are enough.

---

## 10. Deliberately not used

| Item | Reason |
|---|---|
| Firebase, Mixpanel, any analytics or ads SDK | Privacy promise; Play Data safety stays "No data collected" |
| Google Play Billing | App is free |
| Pomelo EF Core provider | No EF Core 10 release |
| FluentAssertions 8+ | Commercial license since v8 |
| Moq | Past SponsorLink controversy; NSubstitute instead |
| Syncfusion, Telerik controls | Commercial licensing; not needed |
| Foreground service, exact alarms | Not needed by our design; avoids extra Play declarations and a permanent notification |

---

## Sources

- [.NET 11 release announcement](https://devblogs.microsoft.com/dotnet/?p=61205)
- [.NET MAUI support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/maui)
- [.NET MAUI moves to CoreCLR in .NET 11](https://devblogs.microsoft.com/dotnet/dotnet-maui-moves-to-coreclr-in-dotnet-11/)
- [Google Play target API level requirements](https://developer.android.com/google/play/requirements/target-sdk)
- [MySQL July 2026 releases (9.7 LTS)](https://blogs.oracle.com/mysql/mysql-july-2026-ga-releases-now-available)
- [Pomelo and EF Core 10 version conflict](https://startdebugging.net/2026/10/fix-nu1608-nu1107-version-conflict-pomelo-entityframeworkcore-mysql-ef-core-10/)
- [MySql.EntityFrameworkCore on NuGet](https://www.nuget.org/packages/MySql.EntityFrameworkCore)
