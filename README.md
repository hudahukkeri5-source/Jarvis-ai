# Jarvis Assistant (Android)

A voice assistant for Android. Say **"Jarvis ..."** and it can:

- **Call contacts:** "Jarvis, call Mom"
- **Open apps:** "Jarvis, open WhatsApp"
- **Handle incoming calls:** it announces the caller ("Incoming call from Mom, sir"), then say
  "answer", "decline", or **"Jarvis, tell him I'm busy"** (declines and texts the caller; no wake word needed while ringing)
- **Hang up:** "Jarvis, hang up"

## Get the APK (no Android Studio needed)
1. Push this repo to GitHub.
2. Open the **Actions** tab, then the latest **Build APK** run.
3. Download the `jarvis-debug-apk` artifact, unzip it, and install `app-debug.apk` on your phone.

## Build locally
Open the folder in Android Studio and press Run, or use `gradle assembleDebug` (Gradle 8.7, JDK 17).

## First run
Tap **Start Jarvis**, grant "Display over other apps", then tap again and allow all permissions.
On Xiaomi/Oppo/Samsung phones, turn off battery optimization for the app so it keeps listening.

## Auto-answer (like the demo video)
Say **"Jarvis, if anyone calls, just answer that I'm not available, alright?"**
Jarvis replies "Understood, sir." From then on, when a call comes in he answers it, switches to
speaker and tells the caller "Sir is not available right now. He'll call you later.", then hangs up.
You can change the message ("...answer that I'm in a meeting") and turn it off with
**"Jarvis, stop auto answer"**. Subtitles of everything he says show on screen.
The caller hears Jarvis through the phone's speaker, so keep the phone's volume up and the
mic uncovered. Results vary slightly by phone model; test it with a friend.

## Interface
Black screen with the red J.A.R.V.I.S reactor: green rotating rings while listening, red/orange
with a voice spectrum while speaking or on a call, plus status boxes and subtitles.

## Speed
Uses Android's on-device speech recognizer when available, one reusable recognizer, and acts on
"answer"/"decline" the moment they're heard. Install your language's offline speech pack in
Settings > Google > Speech for the fastest response.

## Limits
- Android only (iOS blocks answering/declining calls).
- Android doesn't let apps speak into a live call, so Jarvis replies by SMS instead.
- Needs a phone with Google speech recognition; accuracy depends on it.
