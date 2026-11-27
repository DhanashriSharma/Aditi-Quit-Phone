# Reference App Teardown: minimalist phone (Android)

| | |
|---|---|
| Captured | 26 Nov 2026, live walkthrough over USB (adb screenshots + UI hierarchy dumps) |
| Test device | Motorola edge 60 fusion, Android 17, 1220 x 2712 px, 450 dpi (1 dp = 2.81 px), app font size setting "Large" |
| App version | 2.0.1v242, free tier, fresh onboarding |
| Raw captures | Kept locally in `reference/` (git-ignored). Never commit them: they contain third-party content and personal phone data |
| Rule | This file documents behavior, flows and layout so we can match them. All copy below is paraphrased. We write our own text, icons and images |

Companion docs: [RESEARCH.md](RESEARCH.md) (market research, feature plan, Play policy).

---

## 1. Under the hood

| Area | Their implementation | Our plan |
|---|---|---|
| UI toolkit | Mix: classic Views (home and app list in a ViewPager, RecyclerView lists) plus Jetpack Compose for newer screens (color theme, screen time, overlay cards) | .NET MAUI pages; overlays as native Android views (see ARCHITECTURE.md) |
| Entry points | `MainActivity` (HOME launcher) and `MainActivityNoHome` (usable without being the launcher) | Same two entry points |
| Blocking, reminders, short-video block, double-tap lock | One AccessibilityService | Same |
| Notification filter | NotificationListenerService | Same |
| Overlays (time prompt, progress bar, time-over card) | Display over other apps | Same |
| Device admin | Declared receiver (likely legacy lock method) | Not needed (use accessibility lock action) |
| Analytics and tracking | Firebase Analytics, Crashlytics, Remote Config, Mixpanel, Advertising ID, Install Referrer | None |
| Backend | Retrofit + OkHttp to own server (email accounts) | Config API (ASP.NET Core + MySQL), no personal data in v1 |
| Billing | Google Play Billing, paywall, trials | None, everything free |
| Reusable open-source libraries seen | Vico (charts), slide-to-act (slide to confirm), Compose color picker, Flexbox (chip wrapping) | Kotlin libraries, not usable from MAUI; we use .NET equivalents (TECHNOLOGY.md) |

Permissions they request: query all packages, usage stats, overlay, notification post, foreground service (special use), ignore battery optimizations, write secure settings (monochrome, granted via PC), write settings, set wallpaper, expand status bar, request delete packages, set alarm, vibrate, wake lock, internet, billing, ad ID, ad attribution, install referrer.

---

## 2. Navigation map

```
Home (page 1)  <-- swipe -->  App list (page 2)
                                 |
                                 +-- settings tray (bottom right) --> Screen time
                                 |                                 --> Settings
                                 +-- long-press app --> App menu --> Block / Rename / Folder / ...

Over other apps (overlays):
  open tracked app --> [Launch delay] --> Time prompt --> Floating progress bar
                   --> Time over card --> Extend (delay) | Take me out | Block app
  open blocked app --> Blocked screen
```

Pressing Home returns to whichever page was last shown (it does not force page 1).

---

## 3. Home screen

| Element | Behavior | Layout (approx.) |
|---|---|---|
| Battery ring | Circle around the clock; white arc length = battery level, grey (#666666) remainder | 170 dp diameter, top center |
| Clock | Tap opens the alarm clock app (app is configurable) | Centered inside ring, about 44 sp |
| Date | Under the clock | About 16 sp |
| Favorites | Vertical text list, left aligned. Tap opens the app. Long-press does not open a menu (likely drag to reorder, to confirm) | 15 dp side margin, 57 dp rows, lower half of screen |
| Phone shortcut | Bottom-left icon. App is configurable, can be hidden | 44 dp, 15 dp margin |
| Camera shortcut | Bottom-right icon. App is configurable, can be hidden | 44 dp, 15 dp margin |
| Tips banner | 9-step tutorial card (section 10) | Full width card under the clock |
| Long-press empty area | Nothing | |

Gestures on home:

| Gesture | Default | Configurable |
|---|---|---|
| Swipe left | Open app list | No |
| Swipe down | Open notification shade | On/off |
| Swipe up | Fire system search; user picks a search app | Any app, or off |
| Double-tap | Lock screen | On/off |

Clock formats: `HH:mm` (default), `h:mm a`, `HH:mm:ss`, `h:mm:ss a`.
Date formats (7): long weekday + ordinal day + month (default), device format, weekday + month day, short month day, day short month, weekday only, ISO `yyyy-MM-dd`.

---

## 4. App list (page 2)

| Element | Behavior |
|---|---|
| Search field | Underline style field at top with a search icon button. Typing filters live. Enter opens the first match |
| Auto-open keyboard | Setting, default off |
| Recently installed | Section at the top listing newly installed apps |
| App rows | Text only, alphabetical, 57 dp rows, 15 dp margin |
| A to Z index | Right edge, shows only letters that have apps, plus a top entry for the recent section |
| Settings tray | Gear button with a small chevron, bottom right. First tap expands a tray with Screen time and Settings buttons |
| Long-press app | Opens the app menu (section 5) |
| Hidden apps | Not listed; managed in Settings > Home screen > Hidden apps |
| Background permission banner | On Android 15+, a card asks to allow running in the background (battery optimization exemption) |

---

## 5. App menu (long-press an app)

Dialog with the app name as title, then:

| Item | Behavior |
|---|---|
| In-app time reminder | Switch, per app |
| Add to favorites | Adds to home list |
| Block | Opens Block screen (section 6) |
| Rename | Dialog: text field, RESTORE NAME, SAVE |
| Hide | Hides from list |
| Move to folder | Dialog: folder list, or empty-state hint + NEW FOLDER (name typed inline) |
| Uninstall | System uninstall |
| App info | System app info |

---

## 6. Blocking

### 6.1 Block one app

| Part | Detail |
|---|---|
| Header | Back arrow, centered title "Block [app]", thin white divider |
| Usage line | Time spent on this app in the last 7 days, suggests blocking instead of uninstalling |
| Duration | Discrete slider, 11 steps: 1h, 2h, 4h, 8h, 12h, 24h (default), 48h, 3d, 7d, 14d, 30d. Large label shows current choice |
| Confirm | Slide-to-confirm bar ("slide to block"), not a tap button |
| Link | Pill button to Blocking schedules |
| Suggestions | "Other apps you may want to block", outlined pill chips with app name + 7-day screen time, sorted by usage |

### 6.2 Block now (several apps)

Same screen, title "Block now", total 7-day time for the preselected apps, preselected chips (distracting apps), same slider and suggestions.

### 6.3 Blocked screen (opening a blocked app)

Full screen: short exclamation title, a message reminding the user they chose this block for a reason, "Blocked until [time]", CLOSE. **No early unblock.**

### 6.4 Blocking schedules

| Part | Detail |
|---|---|
| List | Cards with time range, name, on/off switch. Two presets, both off: a morning block (06:30 to 09:00) and an evening block (22:15 to 01:00). Plus button for new schedule |
| Editor header | Editable name (pencil button), overflow menu with Delete |
| Time picker | 12-hour circular dial, draggable start and end handles, highlighted arc between them, start/end times in the center |
| Bottom sheet | Day chips M T W T F S S, "notify me 10 min before start" switch, "Block these apps" (filled white chips with remove x), "Choose apps" (outlined chips sorted by 7-day usage) with a search toggle |
| Actions | CANCEL (outlined) and SAVE (filled white) |

---

## 7. In-app time reminder (the core loop)

### 7.1 Settings

| Setting | Default |
|---|---|
| In-app time reminder active | On |
| Precision mode (accessibility consent, section 8.3) | Off |
| Floating progress bar | On |
| Mindful launch delay | Off |
| When time is over | Mindful extension delay (other choices: Exit and block for N min, Only remind) |
| Apply to following apps | Per-app switches. Default on for distracting apps (social, video, games); others off |

### 7.2 Flow when a tracked app opens

| Step | What the user sees |
|---|---|
| 1. Launch delay (if on) | Overlay card: "are you sure you want to open [app]?". Time options are blurred behind a circular countdown (about 20 to 25 s). Only CLOSE works until it ends |
| 2. Time prompt | Overlay card over the app: app name, question "how much time now?", three cards 5 / 10 / 15 MIN, expand arrow, CLOSE (exits the app) |
| 2b. Expanded | "Custom time" stepper (minus, editable number, plus; default 60), open-with-custom button, "More settings" link |
| 3. Session | Floating progress bar: thin pill outline just under the status bar, white fill grows left to right |
| 4a. Time over (Mindful extension delay) | Card: Extend (small outlined), TAKE ME OUT OF HERE (primary white), Block [app] (outlined), big "Time remaining" value, time spent today and last 7 days |
| 4b. After Extend | "More time" options blurred behind the countdown (between about 10 and 24 s), then 5 / last custom / 15 MIN |
| 4c. Exit and block for N min | No card. App is closed straight to the launcher and blocked for N minutes |
| Take me out | Returns to the launcher |

---

## 8. Other features

### 8.1 Notification filter

| Part | Detail |
|---|---|
| Screen | Title "Notifications", two tabs: FILTERED NOTIFICATIONS and SETTINGS |
| Without access | Intro on why notifications are harmful + "Enable notification access" button |
| Settings tab | Master switch; hint that ongoing notifications are never filtered; "Allow notifications from" list with per-app switches |
| Defaults | Useful apps allowed (authenticator, calendar, camera, clock, contacts, mail, banking, meetings); distracting apps filtered |

### 8.2 Block opening short videos

Requires Precision mode. Master switch + per-app switches for supported apps that are installed (YouTube, Instagram, Facebook, Snapchat). When the user navigates to a short-video feed, the app bounces them back and shows a toast.

### 8.3 Precision mode

First open shows a consent screen explaining what accessibility data is used and that it stays on device, with AGREE / DECLINE. After agreeing: a switch and a list of reasons to enable it (reliability on Android 14+, reminders not showing, false reminders from notifications, website blocking marked "coming soon"). **This is the Play "prominent disclosure" pattern we must also implement.**

### 8.4 Monochrome mode

Intro explains color drives engagement; works per app once activated. Activation needs a permission granted from a PC (about 10 minutes); the app only offers to email the instructions. Our improvement: in-app guided setup and Shizuku support (RESEARCH.md P2).

### 8.5 Screen time

| Section | Detail |
|---|---|
| Usage trends | Change vs past 24h and since install, Daily dropdown, tabs Total / Productivity / Other apps, smooth area line chart with dashed grid and a dashed projection for today |
| Most used apps | Total time today (large), tabs Today / 7d / 30d, grayscale donut chart + legend with times |
| Productivity vs other apps | Percentage split, Today / 7d / 30d |
| Recommended actions | Cards suggesting schedules, block when time is up, notification filter, launch delay |

### 8.6 Display

| Setting | Options |
|---|---|
| Color theme | 8 presets: #000000 (default), #FFFFFF, #264653, #3ECCBB, #8EE1D7, #E9C46A, #F4A261, #E76F51. Plus E-Ink color, Use system theme, Custom theme (light or dark text, color wheel, hex input, brightness slider), SAVE |
| Font size | Small, Medium, Large, Extra large |
| Font | 10 options: Default, Monospace, Condensed, Light, Medium, Thin, Goldman, Architect, Orbitron, OpenDyslexic |
| Matching lock screen background | Enabled / Disabled (default) |

### 8.7 Settings structure

Top level: In-app time reminder, Block now, Blocking schedules, Notification filter, Monochrome mode, Block opening short videos, Home screen (expand), Display (expand), Gestures (expand), More (expand), Recommend to a friend, Device settings, Get full version.

| Group | Items |
|---|---|
| Home screen | Phone dialer shortcut, Camera shortcut, Alarm clock app shortcut, Time format, Date format, Charging animation (default on), Hidden apps, Automatically open keyboard (default off) |
| Display | Color theme, Font size, Font, Matching lock screen background |
| Gestures | Swipe up to open search, Swipe down to see notifications, Double-tap to lock |
| More | My payments, Contact support via email, FAQ (web page), Log in (email account), About (version + licenses), Exit (confirmation dialog), Community link |

App chooser dialog (used by phone, camera, alarm, swipe-up): title "Choose app", "Recommended apps" first, then all apps, plus a "visible on home screen" switch.

Option dialogs: black background, white rounded outline, title with divider, radio list.

---

## 9. Monetization in the original (all removed in ours)

| Plan (India, Nov 2026) | Price | Trial |
|---|---|---|
| 1 month | ₹130 | 7 days |
| 12 months (marked popular) | ₹920 (shown against ₹1,560) | 7 days |
| Lifetime | ₹1,800 | 7 days, refund note |

Paywall flow: step 1 calculates "money lost" from screen hours x an hourly wage x 30 days; step 2 shows plans, a usage-reduction claim and "Start free trial". My payments shows "free version" and restore purchases. Exact free-tier limits are not visible on day one (reviews mention caps on favorites, renamed and hidden apps, and colors). **Ours: no paywall. We can reuse the positive side of the idea: show time saved, not money lost.**

---

## 10. Onboarding tips (9 steps, in a banner)

| # | Topic | Advances by |
|---|---|---|
| 1 | Ring shows battery | Next |
| 2 | Tap clock for alarms and timers | Next |
| 3 | Swipe down for notifications | Doing the gesture |
| 4 | Swipe up for search | Doing the gesture |
| 5 | Swipe left for all apps, then: think of the app, type its name, press Enter | Doing it |
| 6 | Add first favorite, chosen carefully | Long-press an app + Add to favorites |
| 7 | Hide an app you want to use less | Next |
| 8 | Block an app for up to 30 days | Next |
| 9 | Suggest keeping the phone on silent | Finish |

During step 6 the list auto-scrolls slowly to draw attention.

---

## 11. Visual design tokens (measured)

| Token | Value |
|---|---|
| Background | #000000 |
| Primary text | #FFFFFF |
| Secondary text | #979797 to #A3A3A3 |
| Card / sheet surface | #141414 (outer), #292929 (inner, bottom sheets) |
| Card outline | #737373, about 1 dp |
| Chip / day chip fill | #525252 |
| Chart grid | #3F3F3F, dashed |
| Inactive ring / dots | #666666 / #A3A3A3 |
| Primary button | White fill, black text, fully rounded |
| Secondary button | Black fill, white 1 dp outline, fully rounded |
| Top bar | 40 dp, back arrow left, centered title, 1 dp white divider below |
| List rows | App rows 57 dp; settings rows 47 dp, text inset 30 dp |
| Side margin | 15 dp |
| Chips | 36 dp tall, fully rounded |
| Overlay cards | Black, thin light outline, large corner radius (about 40 dp), dimmed app behind |

Typography is the system sans (Roboto on test device) unless a font is chosen. All values were measured at the "Large" font size setting.

---

## 12. What this changes in our plan

| Finding | Action |
|---|---|
| Default lists (reminders, schedules, block suggestions, notification allowlist) appear category based | Use Android app categories (social, video, game vs productivity, maps, finance) for smart defaults |
| Precision mode screen is their prominent disclosure | Build the same consent pattern before enabling accessibility features |
| Short-video blocking depends on other apps' UI | Isolate per-app detectors, add version checks, plan ongoing maintenance |
| Heavy tracking stack (Firebase, Mixpanel, ad ID) | Confirms our "no data collected" differentiator |
| Monochrome needs a PC and an emailed guide | In-app guided setup; optional Shizuku path |
| Blocks cannot be lifted early | Keep strict by default; our P1 "emergency unlock with friction" stays opt-in |
| Settings grouped into expandable sections | Keep the structure; add search in settings (RESEARCH.md pain points) |

---

## 13. Not yet verified

| Item | How to verify |
|---|---|
| "Only remind" time-over behavior | Repeat the 1-minute test with that option |
| Favorites reorder by drag | Long-press and drag on home |
| Folder view on app list and home | Create a test folder |
| Hide action feedback | Hide and unhide a test app |
| Exact countdown lengths | Screen-record both delays |
| "More settings" link in the time prompt | Tap it |
| Free-tier limits after the first days | Observe over a week, or check reviews |
| Monochrome per-app UI | Needs PC permission grant (not approved during this session) |
