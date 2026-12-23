# Implementation Plan — Sports Event Attendance Pass

## 1. Goal
Replace messy paper sign-in sheets at local sports club events with an offline-first digital participant check-in pass and live attendance counter. Club organizers can create an event, add registered participants, mark arrivals with a tap, and view real-time attendance counts.

---

## 2. Screens & Navigation

### Bottom Navigation Items
1. **Events** (`Icons.event`) — Event list & creation
2. **Check-In** (`Icons.how_to_reg`) — Active event participant check-in & live attendance counter
3. **Summary** (`Icons.bar_chart`) — Attendance breakdown, arrival timestamps & export/reset

### Screens (one line each)
- **Events Screen**: Lists sports club events with date, venue, and attendance ratio, plus a FAB to create a new event.
- **Create / Edit Event Dialog/Sheet**: Form to enter event name, sport/category, date, and venue.
- **Check-In Screen**: Displays the active event's live attendance counter (`checkedIn / total`), search/filter bar, and tappable participant pass cards to mark or undo arrival.
- **Add Participant Dialog/Sheet**: Form to register a participant (name, bib/jersey number, optional role/team) to the active event.
- **Summary Screen**: Shows overall attendance percentage, checked-in vs. pending lists with arrival timestamps, and quick actions (filter/reset).

---

## 3. Data Model & Offline-First Persistence

### Models
- **`SportEvent`**
  - `id` (`String`, UUID/timestamp)
  - `title` (`String`)
  - `sport` (`String`)
  - `venue` (`String`)
  - `date` (`DateTime`)
  - `createdAt` (`DateTime`)
- **`Participant`**
  - `id` (`String`)
  - `eventId` (`String`)
  - `name` (`String`)
  - `bibNumber` (`String`)
  - `teamOrRole` (`String?`)
  - `isCheckedIn` (`bool`)
  - `checkedInAt` (`DateTime?`)

### Local Persistence (Offline-First)
- Store events and participants locally as JSON using `shared_preferences` (works seamlessly across Android, Windows, and Chrome/Web without native SQLite setup issues).
- All reads/writes happen immediately in memory via a `ChangeNotifier` / `ValueNotifier` repository and persist asynchronously to `SharedPreferences`.

---

## 4. Theme & `Source-Code/lib/` Structure

### Theme
- **Material 3** (`useMaterial3: true`) with `ColorScheme.fromSeed(seedColor: Colors.teal)` for **Light** and **Dark** themes (`ThemeMode.system` with an optional toggle).
- High-contrast status badges for **Checked In** (green/teal) vs. **Pending** (amber/outline) for outdoor/sideline readability.

### Folder Structure (`Source-Code/lib/`)
```text
lib/
├── main.dart                  # App entry point, theme & navigation shell
├── models/
│   ├── sport_event.dart       # SportEvent model + JSON serialization
│   └── participant.dart       # Participant model + JSON serialization
├── data/
│   └── attendance_store.dart  # Offline-first ChangeNotifier + SharedPreferences
├── theme/
│   └── app_theme.dart         # Material 3 light & dark ThemeData
├── screens/
│   ├── events_screen.dart     # Event list & event creation trigger
│   ├── checkin_screen.dart    # Live attendance counter & participant check-in
│   └── summary_screen.dart    # Attendance stats & arrival log
└── widgets/
    ├── attendance_banner.dart # Live counter progress card
    ├── participant_tile.dart  # Tappable check-in pass card
    └── event_form_sheet.dart  # Reusable modal sheet for creating events
```

---

## 5. Milestones (M1 – M6)

| Milestone | Scope / Deliverable | Screenshot | Verification |
| :--- | :--- | :--- | :--- |
| **M1** | Initialize Flutter project in `Source-Code/`, add `shared_preferences`, set up Material 3 light/dark theme & 3-tab navigation shell. | `01-shell-navigation.png` | `flutter analyze`, `flutter test` |
| **M2** | Implement `SportEvent` & `Participant` models and `AttendanceStore` offline-first persistence with unit tests. | — | `flutter analyze`, `flutter test` |
| **M3** | Build **Events Screen** + **Create Event** sheet (create, select active event, delete event). | `02-events-list.png` | `flutter analyze`, `flutter test` |
| **M4** | Build **Check-In Screen** with live attendance counter banner, search/filter, and **Add Participant** sheet. | `03-checkin-pass.png` | `flutter analyze`, `flutter test` |
| **M5** | Implement tap-to-check-in / undo arrival with timestamps, status badges, and **Summary Screen** breakdown. | `04-summary-stats.png` | `flutter analyze`, `flutter test` |
| **M6** | Polish UI (empty states, dark mode verification, responsive layout), final widget/unit tests, and APK/Web check. | `05-dark-mode.png` | `flutter analyze`, `flutter test` |

---

## 6. Risks & Open Questions
- **Missing CLI tools in current `PATH`**: `flutter` and `adb` were not found during Step 1 audit. Flutter SDK must be available in `PATH` before running `flutter create`, `flutter analyze`, `flutter test`, or `flutter run -d chrome --web-port=8080`.
- **Chrome screenshot automation**: Capturing `assets/screenshots/NN-short-name.png` requires Chrome to be focused and maximized on the primary screen.
