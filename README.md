# Study Planner - Lecture 12

Download StudyPlanner-Lab12.zip, extract it, and open StudyPlannerLab12 in Android Studio. Use JDK 21 and Android SDK 37.1. Sync Gradle, select an API 33+ emulator, and Run app.

## Features
- Room task storage and Clear done retained from Lecture 10.
- Airplane-mode focus banner with a dynamically registered receiver and DisposableEffect cleanup.
- Notification permission request and Study reminders notification channel.
- Unique daily WorkManager reminder with KEEP and battery-not-low constraint.
- Remind me schedules a one-time reminder after a minimum 10-second delay.
- Reminders count unfinished tasks using Room; no new notification when all tasks are done.
- Charging banner challenge, including the current charging state on first display.

Application ID: sa.edu.iau.cshj.studyplannerlab12. Kotlin namespace remains sa.edu.iau.cshj.studyplannerlab8 to preserve the base source structure. This app installs separately from Lecture 10.

## Verification
Debug build and unit tests passed. Device tests verify Room persistence, completion updates, clearing completed tasks, and unfinished counts of 3, 1, and 0. Interactive notification and airplane-mode checks should be performed with the checklist below.

## Emulator checklist
1. Allow notification permission and add an unfinished task.
2. Toggle airplane mode in Quick Settings: the focus banner appears/disappears.
3. Tap Remind me and swipe the app away from Recents (do not Force stop). Wait at least 10 seconds and inspect the notification shade.
4. Mark every task done, dismiss any old notification, and repeat: no new reminder should appear.
5. Open App Inspection > Background Task Inspector to see daily_reminder ENQUEUED and one-time work SUCCEEDED.
6. Change the emulator charger connection to test the charging banner.

WorkManager timing is approximate. Device restart preserves scheduled work; force-stop prevents background work until the app is opened again.

See AI_USAGE.md for assistance disclosure.
