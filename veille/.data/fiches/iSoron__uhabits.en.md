# iSoron/uhabits

> **Android habit-tracking application**, offline and ad-free.

## The problem
Keeping a habit without visual feedback is hard, and many applications require an account.

## What it actually does
Computes a strength score per habit, handles flexible schedules, reminders and widgets.
Local SQLite storage, export as CSV or full database.
Entries can be added from applications such as Tasker.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> L["ListHabitsActivity.kt"]
  L --> CTRL["HabitCardListController.kt"]
  REM["ReminderController.kt"] --> NOT["NotificationTray.kt"]
  W["StackWidgetService.kt"] --> REPO["HabitRepository.kt"]
  OPEN["HabitsDatabaseOpener.kt"] --> DB["SQLite"]
```

## Trying it
No command documented. Install through Google Play, F-Droid or the APK from the releases.

## Cost and gotchas
Free, no in-app purchases. A manually installed APK does not update itself.

## What it is not
It is not a service synchronized across devices.
The README mentions no iOS version.

## Alternatives
No alternative named in the README.

## For you
Skip on the professional side: personal application, install it only if you want to export your own habit data as CSV.
