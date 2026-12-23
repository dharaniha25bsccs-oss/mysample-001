# Digital Detox — Implementation Plan

## 1. Goal

**Digital Detox** is an offline-first screen-time reduction app (Android + Web) for people who want to spend less time scrolling and more time offline.

- **Statement:** A screen-time reduction tool that tracks phone usage, locks distracting apps during chosen hours, and challenges users with offline activities like walking, reading, or sketching. Friends can join detox challenges together, and weekly insights compare scrolling time with mood and sleep quality.
- **Outcome:** Users reduce screen time by locking distracting apps and replacing scrolling with offline challenges. Weekly insights link phone use to mood and sleep, motivating lasting change.
- **When complete:** The user sees daily usage against a goal, toggles scheduled distraction locks, completes timed offline challenges, joins friend detox challenges with shareable codes, logs mood and sleep, and reads weekly charts connecting scrolling with mood and sleep. All data is persisted locally; no login or network is required.

---

## 2. Screens & Bottom Navigation

**Bottom Navigation Bar (5 tabs, Material 3 `NavigationBar`):**

| Tab | Icon | Screen | One-line purpose |
|---|---|---|---|
| **Home** | `dashboard` | `HomeScreen` | Today's screen time vs. daily goal, active lock banner, quick mood/sleep check-in, and featured offline challenge. |
| **Locks** | `lock_clock` | `LocksScreen` | Choose distracting apps, create scheduled lock windows, and start/stop a focus session. |
| **Challenges** | `explore` | `ChallengesScreen` | Browse offline activities (walking, reading, sketching, journaling, breathing), run a timer, and mark completions. |
| **Friends** | `group` | `FriendsScreen` | Shared detox challenges, progress rings, invite-code create/join, and encouragement nudges. |
| **Insights** | `insights` | `InsightsScreen` | 7-day scrolling time vs. mood and sleep charts, weekly takeaways, and settings access. |

**Secondary / modal views:**
- `CheckInDialog` — log today's mood (1–5), sleep hours, and sleep quality (1–5).
- `AddLockDialog` — create/edit a lock window (title, start/end time, days, apps).
- `ChallengeDetailSheet` — activity steps, countdown timer, and "Mark Complete".
- `JoinChallengeDialog` — create a friend challenge or join with an invite code.
- `SettingsSheet` — daily screen-time goal, theme mode (System / Light / Dark), and demo data reset.

---

## 3. Data Model & Offline-First Persistence

**Storage:** `shared_preferences` holding JSON-serialized collections through a single `LocalStorageService` behind an abstract repository interface. Identical behaviour on Android and Chrome Web; no backend, no login. Realistic 7-day demo data is seeded on first launch so every screen and chart is meaningful immediately; users can edit, add, delete, or reset everything.

**Models (`lib/models/`):**
- `AppUsageEntry` — `id`, `appName`, `category`, `minutesToday`, `dailyLimitMinutes`, `isDistracting`, `iconKey`
- `LockSchedule` — `id`, `title`, `startTime` (`HH:mm`), `endTime` (`HH:mm`), `daysOfWeek` (`List<int>`), `appIds` (`List<String>`), `isEnabled`
- `OfflineChallenge` — `id`, `title`, `category`, `durationMinutes`, `description`, `isCompletedToday`, `totalCompletions`, `streakDays`
- `FriendChallenge` + `FriendParticipant` — `id`, `title`, `inviteCode`, `durationDays`, `daysRemaining`, `goalDescription`, participants with `completedDays`, `avgScreenMinutes`, `isCurrentUser`
- `DailyInsightLog` — `date` (`YYYY-MM-DD`), `screenMinutes`, `scrollingMinutes`, `moodScore`, `sleepHours`, `sleepQuality`, `challengesCompleted`
- `UserPreferences` — `dailyGoalMinutes`, `themeMode` (`system` | `light` | `dark`), `userName`

**State:** A single `DetoxController extends ChangeNotifier` provided with `provider`, exposing typed getters and mutators that persist to `LocalStorageService` after every change.

**Dependencies (minimal, Web + Android safe):** `shared_preferences`, `provider`. Charts are built with custom `CustomPainter` widgets — no chart-library dependency.

---

## 4. Theme & Folder Structure (`test-application/Source-Code/lib/`)

**Material 3, light + dark:** calm sage/teal primary seed `#2F6F62`, warm terracotta accent `#D9824C`, soft mint surfaces, rounded cards, `ThemeMode` switchable from Settings.

```
test-application/Source-Code/
  pubspec.yaml
  lib/
    main.dart
    app.dart
    theme/app_theme.dart
    models/
      app_usage.dart
      lock_schedule.dart
      offline_challenge.dart
      friend_challenge.dart
      daily_log.dart
      user_preferences.dart
    services/
      local_storage.dart
      seed_data.dart
    state/detox_controller.dart
    widgets/
      app_scaffold.dart
      metric_card.dart
      progress_ring.dart
      weekly_bar_chart.dart
      mood_sleep_chart.dart
    screens/
      home_screen.dart
      locks_screen.dart
      challenges_screen.dart
      friends_screen.dart
      insights_screen.dart
    dialogs/
      check_in_dialog.dart
      add_lock_dialog.dart
      challenge_detail_sheet.dart
      join_challenge_dialog.dart
      settings_sheet.dart
  test/
    widget_test.dart
    detox_controller_test.dart
```

---

## 5. Milestones, Screenshots & Verification

Each milestone is a working, commit-ready increment. Every milestone runs `flutter analyze` (0 errors), `flutter test` (passing, real output pasted), and captures **one real full-screen Chrome screenshot** to `test-application/assets/screenshots/NN-short-name.png`.

| Milestone | Delivers | Screenshot |
|---|---|---|
| **M1** | `flutter create` scaffold, Material 3 light/dark theme, 5-tab navigation shell, all models, `LocalStorageService` + 7-day seed data, `DetoxController`, smoke widget test | `01-home.png` |
| **M2** | Home screen: screen-time ring vs. goal, app usage breakdown, active-lock status, `CheckInDialog`, featured offline challenge | `02-home-checkin.png` |
| **M3** | Locks screen: distracting-app switches, `AddLockDialog` with days/hours, active focus session toggle, enforcement notice | `03-locks.png` |
| **M4** | Challenges screen: offline activity cards, `ChallengeDetailSheet` with live timer, completion logging, streaks | `04-challenges.png` |
| **M5** | Friends screen: shared detox challenges, progress rings, `JoinChallengeDialog` (create / join by code), encouragement nudges | `05-friends.png` |
| **M6** | Insights screen: 7-day scrolling vs. mood & sleep custom charts, weekly takeaways, `SettingsSheet` (goal, theme, reset), controller unit tests | `06-insights.png` |

**Final (Step 5):** last `flutter analyze` + `flutter test`, `flutter build apk --release` and `flutter build appbundle --release`, report sizes, keylogger status check (disabled per user choice), final commit checkpoint.

---

## 6. Risks / Open Questions

1. **Chrome Web cannot enforce OS-level app locks.** Lock schedules and focus sessions are tracked locally with a clear in-app notice; real blocking on Android would require UsageStats / Device Owner APIs beyond this offline-first scope.
2. **Usage data is seeded + user-logged.** Passive screen-time tracking on Android requires `PACKAGE_USAGE_STATS` permission; on Web it is unavailable. The app provides realistic editable demo usage plus manual adjustments so insights work everywhere.
3. **Friend challenges are local.** Invite codes generate/join challenges in local storage with no server or account sync.
4. **Flutter SDK is being installed** (stable 3.50.4 into `C:\flutter`) because it was missing; if installation fails, that will be reported plainly and verification steps limited to what actually runs.
5. **Nested git repo:** `test-application/.git` points at the upstream template. To have the outer `mysample-001` repo track all files cleanly, that nested `.git` must be moved aside (with user approval) before Step 3.
