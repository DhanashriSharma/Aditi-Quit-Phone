# Quit Phone: R&D Report (working name)

| | |
|---|---|
| Date | 26 Nov 2026 |
| Reference app | minimalist phone® Screen Time (Android, `com.qqlabs.minimalistlauncher`) |
| Goal | Match every function and the UX flow of the reference app, ship it 100% free, and add features that fix its weak spots |
| Status | Desk research and hands-on teardown complete. Screen-by-screen detail is in [TEARDOWN.md](TEARDOWN.md) |

---

## 1. Reference app snapshot

| Item | Detail |
|---|---|
| Play Store name | minimalist phone® Screen Time (the name is a registered trademark) |
| Developer on Play | Focus Experts (legal entity: Hachi Media OU, Tallinn, Estonia) |
| Package | `com.qqlabs.minimalistlauncher` (originally built by QQ42 Labs) |
| Downloads | 5M+ |
| Rating | 4.7 stars, 51.9K reviews |
| Category | Productivity, rated Everyone |
| Last updated | 13 Oct 2026 |
| Platforms | Android (launcher + blocker). iOS version is a blocker only, because iOS does not allow custom launchers |
| Business model | Freemium. Monthly, annual and one-time (lifetime) plans, all with a 7-day free trial. India Android, Nov 2026 (seen in app): ₹130/month, ₹920/year, ₹1,800 lifetime. US iOS lifetime is $59.99 |
| Data safety (Play) | Collects personal info, app activity and 2 other data types, and may share them with third parties |
| Positioning | "Dumb phone launcher", app blocker, screen time control, digital detox, ADHD-friendly setup |

---

## 2. What is paid in the original (all free in ours)

The developer does not publish an exact free vs paid split. This is pieced together from user reviews (Apr 2026) and a 2023 review.

| Paid / restricted in original | Ours |
|---|---|
| Unlimited favorite, renamed and hidden apps (free tier is capped) | Unlimited |
| Color themes and background colors | Free |
| Quick access to favorite apps after the first few days | Free, always |
| App interruptions (reminders, blocking) reduced step by step after the trial ends | Free, always |
| Paywall prompts start within a couple of days of install | No paywall, no trial, no account, no ads |

---

## 3. Feature parity checklist (must match 1:1)

| # | Feature | Behaviour in original | How we build it (Android) | Permission / policy |
|---|---|---|---|---|
| 1 | Icon-free home screen | Black screen, clock, date, battery, text list of favorite apps, phone and camera shortcuts | Activity with `HOME` intent category, Jetpack Compose UI | Must be set as default launcher (`RoleManager.ROLE_HOME`) |
| 2 | App list (drawer) | Alphabetical text-only list with search | `LauncherApps` API | `QUERY_ALL_PACKAGES` (launchers are an approved use, but Play Console declaration is required) |
| 3 | Rename apps | Custom display name per app | Local DB (Room) | None |
| 4 | Hide apps | Hidden from list, opened from a separate hidden-apps menu | Local DB | None |
| 5 | Folders | Group apps into text folders | Local DB | None |
| 6 | App shortcuts | Deep shortcuts, for example from Chrome or Maps | `LauncherApps.getShortcuts()` | Works only while we are the default launcher |
| 7 | Work profile support | Shows work profile apps | `LauncherApps` per `UserHandle` | None |
| 8 | Themes and fonts | Custom themes, fonts, background colors | Compose theming, bundled fonts + system default | None |
| 9 | App blocker | Block an app for 1h, 2h, up to 30 days | `AccessibilityService` detects the foreground app and shows our block screen | Accessibility (Play declaration, see section 8) |
| 10 | Block app folder | Block all apps in a folder at once | Same as #9 | Same as #9 |
| 11 | Exit and block | Leave an app and block it for a set time, for example 5 min | Same as #9 | Same as #9 |
| 12 | Blocking schedules | Daily routines for work, study, sleep; usable as a pomodoro timer; "stricter" mode | `AlarmManager` + #9 | Exact alarm permission on Android 12+ if exact timing is needed |
| 13 | In-app time reminder | On opening a distracting app, asks how long you want to use it (5, 10, 15 min or custom), then shows a time-over card (extend with delay, leave, or block) | Accessibility + overlay | `SYSTEM_ALERT_WINDOW` |
| 14 | Floating progress bar | Shows the remaining session time while inside the app | Overlay window | `SYSTEM_ALERT_WINDOW` |
| 15 | Mindful delay | Optional pause screen before an app opens | Interstitial activity | None |
| 16 | Block short videos | Blocks Shorts, Reels, Facebook and Snapchat short videos | Accessibility reads the view tree of those apps | Fragile: breaks when those apps update their UI. Needs ongoing maintenance |
| 17 | Website blocker ("Precision mode") | Blocks websites of blocked apps in the browser | Accessibility reads the browser URL bar | Same as #9 |
| 18 | Notification filter | Hides unimportant notifications | `NotificationListenerService` | Notification access (special access screen) |
| 19 | Grayscale / monochrome | Whole phone, or only selected apps | `Settings.Secure` color correction values | `WRITE_SECURE_SETTINGS`, granted once via ADB from a PC (the original also requires PC/Mac activation) |
| 20 | Double-tap to lock | Double-tap home screen to lock the phone | `AccessibilityService.performGlobalAction(GLOBAL_ACTION_LOCK_SCREEN)` | Android 9+ |
| 21 | Usage tracking | Time per app used for reminders and limits | `UsageStatsManager` | Usage access (special access screen) |
| 22 | Onboarding | Interactive tutorial, permission steps, set as default launcher | Compose screens | All of the above, requested one at a time with a clear reason |
| 23 | Contact support | Link in settings | Email intent | None |

---

## 4. Screens and gestures (to confirm in the hands-on teardown)

| Area | What we know so far |
|---|---|
| Home screen | Black (OLED) background, clock, date, battery level, favorite apps as text, phone and camera shortcuts, small settings gear |
| Gestures | Tap a favorite to open it. Swipe left opens the app list. Swipe down opens notifications. Double-tap locks the phone. Reviewers say swipe up and swipe down were unreliable |
| App list | Alphabetical text list with search. Per-app actions: rename, hide, block, add to folder (exact trigger, long-press or menu, to confirm) |
| Opening a distracting app | Mindful delay (optional), then "how long?" prompt, then floating progress bar, then a reminder when time is up, then an "exit and block" option |
| Onboarding | Tutorial, then permissions (notification access, display over other apps, usage access, accessibility), then set as default launcher (cannot be skipped), then pick favorites and hide/block apps |

Pixel-level layout, spacing, font sizes and every settings toggle can only be captured by installing the app on a test device. See section 10.

---

## 5. User pain points in the original and our answer

| Pain point (from reviews) | Our answer |
|---|---|
| Aggressive paywall, features removed a few days after install | Everything free, forever |
| Persistent "app is active" notification annoys users | No persistent notification (the accessibility approach does not need a foreground service) |
| Custom fonts are limited; users ask to pick installed fonts | Bundled font set + system font + font size control |
| Folders and favorites were hard to figure out | Contextual hints on first use of each feature |
| Swipe gestures were unreliable | Tested gesture handling + user-mappable gestures |
| Hard to exit or pause the launcher | Clear "take a break" option in settings, with deliberate friction |
| Reminders felt "over the top" | Adjustable intensity (gentle, standard, strict) |
| Settings menu clunky, gear icon too small | Larger tap targets, grouped and searchable settings |
| Worry that a lifetime purchase may disappear | Not applicable: no purchases |
| Privacy concerns (overlay permission, data shared with third parties) | Offline-first, zero data collection, no third-party SDKs. Play Data safety: "No data collected" |

---

## 6. Our extra features (proposed)

### P1: Ship at launch (strong differentiators, moderate effort)

| Feature | Why it matters |
|---|---|
| 100% free, no account, no ads | Main reason to switch from the original |
| Privacy-first, fully offline | Clear trust story versus the original's data sharing |
| Focus stats dashboard | Daily and weekly screen time, pickups, app opens, "time saved" versus your first week |
| Daily open limits | Example: Instagram max 5 opens a day, in addition to time limits |
| Intention prompt | Mindful delay asks "What are you opening this for?" with a short breathing animation |
| Notification digest | Filtered notifications are delivered in batches at chosen times (for example 1 PM and 7 PM) instead of being hidden |
| Today's focus on home screen | One line for your intention, or your top 3 tasks for the day |
| Strict mode with emergency unlock | Blocks cannot be removed during a schedule; emergency unlock requires typing a long sentence or waiting 60 seconds |
| Indian languages | Hindi and Marathi at launch (more later). Free + local language is a distribution edge in India |
| Backup and restore | Export and import all settings as a file, no cloud needed |

### P2: After launch

| Feature | Why it matters |
|---|---|
| Location / Wi-Fi profiles | Auto-switch between Work, Home and Gym setups |
| Focus streaks and weekly report card | Shareable image of the week; light gamification keeps users engaged |
| Bedtime wind-down | Grayscale + blocking turn on automatically at night |
| Grayscale without a PC | Optional Shizuku support so users can grant the permission on the phone itself |
| Minimal text widgets | Next calendar event, weather in one line |
| Accountability partner | Share progress with a friend (needs a backend, so later) |

---

## 7. Recommended tech stack

| Layer | Choice | Reason |
|---|---|---|
| Language / UI | Kotlin + Jetpack Compose | Launcher, accessibility, notification listener and overlays are all native Android APIs. Flutter or React Native would only add a bridge layer with no benefit, and iOS cannot run a launcher anyway |
| Min / target SDK | minSdk 26 (Android 8), targetSdk 36 | Covers almost all active devices; target the latest level Play requires (verify in Play Console before release) |
| Storage | Room (apps, folders, rules) + DataStore (preferences) | Fully offline |
| DI | Hilt | Standard, testable |
| Background | AlarmManager + WorkManager | Schedules and digests |
| Analytics / crash | None in v1 | Keeps the "No data collected" promise |
| Backend | None in v1 | Only needed for P2 accountability partner |

---

## 8. Play Store compliance risks (read before building)

| Risk | Impact | Mitigation |
|---|---|---|
| Accessibility API use (blocker, short videos, websites, double-tap lock) | Most common rejection reason for blocker apps | Play Console Accessibility declaration, prominent in-app disclosure before the permission screen, explicit user consent, and a demo video for review |
| `QUERY_ALL_PACKAGES` | Rejected without a valid reason | Declare "launcher" as the core purpose |
| Overlay permission (`SYSTEM_ALERT_WINDOW`) | Users see it as a privacy risk | Explain clearly in onboarding; use it only for the progress bar and reminders |
| Impersonation / copycat policy | Rejection, and repeated violations can suspend the developer account | Own name, icon, screenshots and text (section 9) |
| Data safety form | Must match real behaviour | With no SDKs and no network, we can honestly declare "No data collected" |

---

## 9. Branding: what we match and what we do not

| We match 1:1 | We make our own |
|---|---|
| Every function and behaviour in section 3 | App name (not "minimalist phone" or anything close) |
| Screen flow, gestures, layout patterns | App icon and logo |
| Minimal black, text-only visual style (a common style across many launchers) | Store listing text, screenshots, feature graphic |
| Settings structure | In-app wording, onboarding copy, illustrations |

Functions and layout patterns are not protected, but the name is a registered trademark, and Google Play rejects apps that look like an impersonation. This protects both the launch and the developer account.

---

## 10. Next steps

| # | Step | Owner |
|---|---|---|
| 1 | Hands-on teardown of every flow, settings page and paywall | Done (26 Nov 2026) |
| 2 | Screen-by-screen spec: [TEARDOWN.md](TEARDOWN.md) | Done; open items listed in its section 13 |
| 3 | Confirm app name, icon direction and P1 feature list | Dhanashri |
| 4 | Project scaffold (Kotlin + Compose), CI build check | Claude |
| 5 | Build order: launcher core (1 to 8, 22), then blocker (9 to 17, 20, 21), then notification filter and grayscale (18, 19), then P1 extras | Team + Claude |

---

## 11. Sources

- [Google Play listing: minimalist phone® Screen Time](https://play.google.com/store/apps/details?id=com.qqlabs.minimalistlauncher)
- [App Store listing: minimalist phone®](https://apps.apple.com/us/app/-/id6742103871)
- [Candid.Technology review (2022, updated 2023, sponsored)](https://candid.technology/minimalist-phone-review/)
- [TechRadar hands-on](https://techradar.com/phones/i-tried-minimalist-phone-to-improve-my-mindfulness-and-focus-but-just-became-frustrated-and-forgetful)
- [Android Authority: best minimalist launchers 2026](https://www.androidauthority.com/best-minimalist-android-launchers-2026-3709772/)
- [Product Hunt: minimalist phone](https://www.producthunt.com/posts/minimalist-phone)
