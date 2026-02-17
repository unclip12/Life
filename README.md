# Life App (Flutter)

A personal all-in-one app that grows over time: wallet tracking, reminders, prayer tracker, health/workout, link manager, home item locator, shopping list, and more.

## 1) Product vision
Build one private, customizable Flutter app for day-to-day life management.

Core principle:
- Start with a stable foundation.
- Ship small features fast.
- Keep every module independent so we can keep adding over months.

## 2) Why Flutter for this app
- One codebase for Android + iOS.
- Strong animation/rendering support for premium visual UX.
- Fast iteration with hot reload.
- Large plugin ecosystem (notifications, local DB, location, maps, etc.).

## 3) Free / low-cost development & testing options

### Local development (free)
1. Install Flutter SDK.
2. Android Studio (Android emulator + SDK tools).
3. Xcode (for iOS simulator/macOS only).
4. VS Code or Android Studio for coding.

### Android testing (free)
- Android Emulator on your machine.
- Physical Android phone via USB debugging.
- GitHub Actions for static checks/tests.

### iOS testing (mostly free)
- iOS Simulator on macOS (free).
- Physical iPhone testing through Xcode with free Apple ID (limited provisioning).

### Cloud device testing options
- Firebase Test Lab (paid after limited usage; good later).
- BrowserStack / Sauce Labs (generally paid/trial).

## 4) Recommended architecture (scalable for many modules)

### App layers
- `presentation/` (screens, widgets)
- `application/` (use-cases / orchestration)
- `domain/` (entities, business rules)
- `data/` (repositories, local/remote data sources)

### State management
- Riverpod (recommended) for predictable, testable modules.

### Storage
- Start offline-first:
  - Isar or Drift for structured local data.
  - SharedPreferences for tiny settings.

### Notifications
- `flutter_local_notifications` for reminders.
- `workmanager`/background scheduling as needed.

### Security
- `flutter_secure_storage` for secrets/tokens.
- Optional app lock (PIN/biometric) later.

## 5) Proposed module roadmap

### Phase 0: Foundation (week 1)
- App shell, navigation, theme, module registry.
- Local database setup and backup/export strategy.
- Basic settings screen.

### Phase 1: High-value daily tools (week 1-2)
1. Quick Notes / Inbox
2. Reminder system (time-based first)
3. Link manager (save links + tags + search)
4. Shopping list

### Phase 2: Personal tracking (week 3-4)
1. Wallet tracker (expenses, lent/borrowed, simple reports)
2. Home item locator (where things are stored)
3. Habit/weight tracker (lightweight health module)

### Phase 3: Contextual intelligence (week 5+)
1. Location-based reminders (geofencing)
2. Prayer/Ramadan tracker
3. Dashboards and smart summaries

## 6) Data model approach
Every module has:
- Items/entities
- Tags/categories
- Created/updated timestamps
- Optional attachments
- Search index fields

Cross-module concepts:
- `Tag`
- `ReminderRule`
- `Attachment`
- `AuditLog` (optional)

## 7) How we will work together (ongoing)
1. You send one feature request at a time.
2. I propose UX + data model + implementation plan.
3. I implement in small PRs.
4. We test on Android emulator + iOS simulator.
5. Iterate and improve.

## 8) What only you may need to do occasionally
- Configure Apple developer signing in Xcode.
- Add platform secrets/API keys in GitHub or local env.
- Run app on your physical devices for final UX validation.

## 9) First implementation target (start here)
Build MVP with 4 modules:
1. Reminder
2. Link Manager
3. Wallet (basic)
4. Item Locator

Reason:
- Immediate daily value
- Low dependency
- Builds reusable platform pieces for later modules

## 10) Definition of done for each new feature
- UI implemented and navigable
- Data stored locally
- Validation and empty states handled
- Basic tests added
- Works on Android emulator and iOS simulator
- Short release note added
