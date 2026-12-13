# Dhyan: Study Planner (web + Android)

One codebase, two outputs:
- `www/` is the app (plain HTML/CSS/JS). Vercel serves it as the web version.
- `android/` is the Capacitor wrapper that turns `www/` into an Android app with native reminders.

## What's new in the Android version
- Reminders are scheduled with Android's alarm system (14 days ahead), so they arrive when the app is closed or the phone restarts. They are re-planned whenever you edit tasks, tick tasks off, or open the app.
- "Mark done" button on the reminder notification.
- Haptic feedback, swipe-right-to-complete, confetti when a day is finished, animated ring/bars, glass tab bar with icons, greeting and streak chip.
- Offline font, adaptive icon, splash screen, back-button handling, and system-bar colours that follow the theme.
- Export backup uses the Android share sheet.

## Build the APK on your PC (free)
1. Install Node.js 24+ and Android Studio (it brings the JDK and Android SDK).
2. In this folder:
   ```
   npm install
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio wait for Gradle sync, then: Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Copy `android/app/build/outputs/apk/debug/app-debug.apk` to your phone and install it (allow "install unknown apps").

## Build the APK in the cloud (free, no Android Studio)
1. Push this folder to a GitHub repo (branch `main`).
2. Open the repo's Actions tab > "Build Android APK" > the finished run > download the `dhyan-apk` artifact.

## After you change the app
Edit `www/index.html`, then run `npx cap sync android` and build again (or just push to GitHub).

## Vercel (web version)
`vercel.json` already points Vercel at `www/`. Push to the same repo and redeploy. Nothing else changes.

## Moving your existing data
The app and the website keep separate storage. On the website: Settings > Export backup. In the app: Settings > Import.

## Reminder tips
- First time: Settings > Turn reminders on > allow notifications. Android may open "Alarms & reminders": allow it for exact timing.
- Use "Send test" in Settings to check it works, then close the app.
- On Xiaomi, Realme, Oppo, Vivo, OnePlus: Android app info > Battery > "No restrictions", and enable Autostart.
- Open the app at least once every two weeks so the next 14 days get scheduled.
