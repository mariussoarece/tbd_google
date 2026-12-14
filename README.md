# ToBeDone for Android (Google Play)

Android version of the iOS app [ToBeDone](https://github.com/mariussoarece/tobedone),
written in Kotlin with Jetpack Compose (Android's equivalent of SwiftUI).

## What's in the app

Same as the iPhone version (branch `tobedone` of the iOS repo):

**Home** – date, "Hi, <name> ♥", Settings button, a **Today** card (progress, tasks due,
activities left, things to buy) and three groups, each opening its own screen:

| Group | Screen | What it does |
|---|---|---|
| PLAN | **To Do** | Tasks with title, **due date and time**, priority. Reminder at the due time. Due / Completed lists, export & import. |
| PLAN | **Monthly Expenses** | Monthly costs in your currency, with total. Export & import. |
| PLAN | **Projects** | Projects with subtasks (tick each subtask). Active / Completed lists, export & import. |
| DO | **Shopping** | Items with price and priority. Tap an item → confirm the real price → bought. Totals, completed purchases with date. |
| DO | **Grocery** | Quick list; tap to tick off; bought items below. |
| GROW | **Daily Routine** | Monthly calendar with each day's score (done / total × 10), activities per day, weekly timeline (7 days × 24 h), repeat weekly for N weeks, overlap warning. Reminder when an activity starts. |
| GROW | **Confidence** | Rate 1–10 with an optional note, 30-day chart, 7/30-day averages, best/worst, streak. Daily Routine scores are added automatically. |
| GROW | **Focus Test** | Red-dot test (tap when you blink), best/last result, progress chart, history. |

**New in 2.1**
- **Monthly Expenses** have a day of the month (1–28) and a time (default 10:00), with a reminder every month. Tap an expense to edit it.
- The **Today** card lists everything scheduled today – To Do tasks, Monthly Expenses and Daily Routine – by time, with a **Weekly view** button.
- The **weekly view** also shows To Do tasks (blue) and Monthly Expenses (orange) as a thin line with the title.
- **Home-screen widget** "ToBeDone – Today": today's items by time and a **+** that opens To Do to add a task.

**New in 2.2**
- Widget is half the screen wide (2 columns), shows today from the current hour onwards (refreshed every hour); the **+** opens the Home screen.
- **Remind me before** (2.3): when adding a To Do task or a Daily Routine activity you can pick a date & time
  for an extra reminder: "X is starting in 2 days and 30 min" / "X is starting in 45 min".
  Monthly Expenses only get the reminder on their day and time.

**New in 2.5**
- **Journaling** (Home → GROW): mood from Awesome to Worse ("How is your mood?"), text with **bold**, *italic*,
  underline and black/red colour, search through all entries, export all entries as a web page (HTML).
- **Widget** background shows a face from your Confidence level (7-day average): 8–10 big smile, 5–7 smile, 0–4 serious.
- **To Do**: a blue "Task added" message for 1 second after adding a task.
- **Today** card on Home: completed items disappear.
- **Monthly Expenses** and **Shopping**: red "Please enter a price" if the price is missing.
- **Daily Routine**: Repeat daily (up to 100 days) or Repeat weekly (up to 52 weeks) – only one at a time.
- **Rating box** after 1 and 2 months of use, with a button to the app's Play Store page.

## Screenshots

`./scripts/take-screenshots.sh` takes the Play Store screenshots on a running emulator with sample data
(the same tasks as the iPhone app's screenshots, plus Shopping and Journaling). Your own data is not used or changed.
The PNG files go to "ToBeDone Android Screenshots" on your Desktop.

**New in 2.7** (same as the iOS `tobedone` branch)
- **Hold any row to edit it**: To Do, Monthly Expenses, Projects and subtasks, Shopping, Grocery, Daily Routine.
- **Projects and subtasks** have an optional start and end date, with a notification at each while they're open.
- **Repeating activities**: Save asks *Only this one*, *This and following* (ticked-off past days stay as they were)
  or *All in the series*.
- **Monthly Expenses**: tap = paid this month, hold = edit, swipe left = Complete / Delete; a Completed section;
  totals for active expenses and "Still to pay this month"; the price can't be empty when editing.
- **Shopping**: tap opens **Final Price** ("Change it if you paid a different amount, then tap Complete").
- Hints on every list ("tap to complete, hold to edit"), short confirmations after adding and saving.
- Home: Journalling comes before Focus Test.

**New in 2.8**
- The day's **Confidence** score now counts To Do tasks and Monthly Expenses due that day, as well as
  Daily Routine activities (done ÷ total × 10).
- (2.8.2) Confidence shows your whole history up to today (no more scores for days that haven't come yet).
  A day's level is its To Do + Monthly Expenses + Daily Routine score; days without those use your own ratings.
  **Recent** lists every rating you saved yourself, with its note.
- (2.8.1) The widget keeps its three faces from 2.7 (big smile, smile, serious), from the 7-day Confidence average.

**New in 2.9**
- The widget face follows **today's** Confidence level: each level from 2 to 10 has its own face, 0–1 the serious face.
- Home shows today's Confidence level as a whole number.
- A day's level is the average of its To Do + Monthly Expenses + Daily Routine score and the ratings you save yourself.
- Confidence stats on one line: Best day, Worst day, 7‑day avg, 30‑day avg, Streak (days in a row above 0).

**New in 3.0**
- Time pickers are scroll wheels (hour and minute), with minutes in steps of 5.
- Journal moods in colour: Awesome/Excellent green, Good/Not Bad yellow, Could be better orange, Bad/Worse red.
- Daily Routine: a **Repeat** dropdown (Never, Daily, Weekly, Biweekly, Monthly, Yearly) like the iPhone app,
  with a "For" scroll wheel (Daily 100 days, Weekly 52 weeks, Biweekly 78 times, Monthly 36 months, Yearly 50 years).
- Duration is a scroll wheel: 5-minute steps up to 2 hours, then every 30 minutes up to 8 hours.

**New in 3.2**
- Settings → **Grocery name**: rename Grocery (e.g. "Market", "Pharmacy"); used on Home and in the list.
- First-time tips (once) in Monthly, Shopping and Grocery, like the iPhone app; the grocery tip only while it's called Grocery.

**Settings** – your name, theme (Default / Light / Dark), currency (same list as iOS),
daily summary notification (default 21:00) and activity-start notifications.

**First launch** – the "Caveat" page asks your name, explains the Focus Test and runs it once, then opens Home.

Export files use the same JSON format as the iPhone app, so you can move lists between the two.
All data stays on the phone (`files/tobedone.json`) and is included in Android's automatic backup.

## Project layout

```
app/src/main/java/ro/vishrama/tobedone/
  MainActivity.kt            app entry (LifeOrderingApp in Swift)
  ToBeDoneApp.kt             startup: notification channels, reschedule reminders
  data/Models.kt             TaskModel, ActivityItem, ConfidenceEntry, FocusResult, ...
  data/AppStore.kt           storage + settings (replaces SwiftData / @AppStorage)
  data/ExportImport.kt       iOS-compatible export/import files
  notifications/             due-time, daily summary and activity-start reminders
  ui/AppRoot.kt              navigation: Home → each screen
  ui/Components.kt           iOS-style building blocks (grouped lists, pickers, buttons)
  ui/screens/HomeScreen.kt   the Home screen
  ui/screens/*.kt            To Do, Monthly, Projects, Shopping, Grocery, Daily Routine,
                             Confidence, Focus Test, Settings, first-launch intro
  ui/theme/Theme.kt          iOS system colours, light/dark
play-store/icon-512.png    the 512×512 icon Play Console asks for
```

Package name / application ID: `ro.vishrama.tobedone` (same as the iOS bundle ID).
Version: `versionName 2.7.1`, `versionCode 11`. Target SDK 36 (Android 16), which Google Play
requires for new apps and updates; min SDK 26 (Android 8.0).

## 1. Open and run it

1. Install **Android Studio** (latest stable): https://developer.android.com/studio
2. *File → Open* → select this folder. Let Gradle sync (first time downloads a lot; 5–10 min).
   If it offers to upgrade the Android Gradle Plugin or Kotlin, accepting is fine.
3. Plug in an Android phone with USB debugging on, or create an emulator
   (*Device Manager → Create device*), then press **Run ▶**.

## 2. Signing (one time)

Google Play needs the app signed with your **upload key**.

1. In Android Studio: *Build → Generate Signed App Bundle / APK → Android App Bundle → Create new…*
   Save the keystore e.g. as `upload-keystore.jks` in this folder. **Back it up and keep the passwords** —
   you need the same key for every future update.
2. Create `keystore.properties` in this folder (it is git-ignored, never commit it):

   ```properties
   storeFile=upload-keystore.jks
   storePassword=YOUR_STORE_PASSWORD
   keyAlias=upload
   keyPassword=YOUR_KEY_PASSWORD
   ```

## 3. Build the release bundle

```bash
./gradlew bundleRelease          # Windows: gradlew.bat bundleRelease
```

The file to upload is `app/build/outputs/bundle/release/app-release.aab`.

For every new release, increase `versionCode` (1 → 2 → 3 …) and `versionName` in `app/build.gradle.kts`.

## 4. Publish on Google Play

1. Create a developer account at https://play.google.com/console (one-time US$25 fee, identity check).
2. *Create app* → name **ToBeDone**, App, Free.
3. Fill in **App content**: privacy policy URL (you can publish `PRIVACY.md` from this repo,
   e.g. via GitHub Pages), Ads: *No*, Data safety: *no data collected or shared*,
   content rating questionnaire, target audience.
4. **Store listing**: short + full description, the icon from `play-store/icon-512.png`,
   a 1024×500 feature graphic, and at least 2 phone screenshots (take them from the emulator).
5. *Testing → Closed testing* → upload the `.aab`.
   **New personal developer accounts must run a closed test with at least 12 testers for 14 days**
   before they can apply for Production.
6. Then *Production → Create release* → upload the `.aab` → send for review.

## Notes

- Reminders use normal (inexact) alarms, so the app does not need the restricted
  "exact alarm" permission (which Google Play only allows for alarm-clock and calendar apps).
  When the phone is idle a reminder can arrive a few minutes late.
- The iOS backup/restore screen is replaced by Android's own automatic backup plus export/import.
- The iOS project had an Apple Watch placeholder; there is no Wear OS version here.
