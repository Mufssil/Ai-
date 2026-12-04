# Aria — Emotion AI Companion (React + Capacitor + Firebase + Gemini Live)

```
aria/
├─ index.html · vite.config.js · capacitor.config.json · package.json · .env.example
├─ firestore.rules                      # per-user security rules
├─ public/
│  ├─ avatar.jpg                        # ← put your angel avatar here (square, ≥800px)
│  └─ mic-worklet.js                    # AudioWorklet: mic → 16 kHz PCM frames
├─ src/
│  ├─ main.jsx · App.jsx · styles.css
│  ├─ hooks/useCompanion.js             # session brain: wake word, Live WS, silence timers, tools, memory save
│  ├─ lib/
│  │  ├─ firebase.js                    # Google sign-in (native + web), Firestore
│  │  ├─ secureKey.js                   # BYOK storage (Android Keystore / non-extractable WebCrypto)
│  │  ├─ gemini.js                      # key validation test-ping + Live WebSocket client
│  │  ├─ audio.js                       # Mic capture + gapless Player + analyser
│  │  ├─ wakeword.js                    # name-based wake word
│  │  ├─ prompt.js                      # system instruction (vibe, whisper, memories)
│  │  ├─ tools.js · native.js           # Gemini function calling → Capacitor plugin
│  │  └─ memory.js                      # Firestore profile/memories/sessions + extraction
│  └─ components/ Onboarding · Main · VoiceScreen · Visualizer · ChatView · Settings
└─ android-native/                      # copy into android/ after `npx cap add android`
   ├─ PhoneControlsPlugin.java          # torch · WhatsApp · call · contacts
   ├─ MainActivity.java
   └─ AndroidManifest-additions.xml
```

## 1. Firebase setup (≈10 min)
1. https://console.firebase.google.com → **Add project**.
2. **Build → Authentication → Sign-in method → Google → Enable.**
3. **Build → Firestore Database → Create** (production mode), then paste `firestore.rules` into the **Rules** tab → Publish.
4. **Project settings → Your apps → Web app (</>)** → copy the config into `.env` (see `.env.example`).
5. **Add Android app** with package name `com.aria.companion`. Add your SHA-1 (step 3 of the APK section) and download `google-services.json`.
6. Authentication → Settings → **Authorized domains**: add `localhost` (web dev).

Firestore layout (all under the signed-in UID):
```
users/{uid}                 companion{name,vibe}, settings{wake,countryCode}, displayName
users/{uid}/memories/{key}  text, category, importance(1-5), updatedAt     ← injected into every new session
users/{uid}/sessions/{id}   summary, mood, at                              ← last 3 injected
users/{uid}/moods/{id}      mood, at
```
The Gemini key is **never** written to Firestore; it lives only in device secure storage (so a new device asks for it once).

## 2. Run on web
```bash
npm install
cp .env.example .env     # fill in
npm run dev              # use Chrome; allow the microphone
```

## 3. Build the Android APK
```bash
# 1. Android Studio (Koala+), JDK 17+, Node 20+ installed
npm install
npx cap add android
npm run android:sync

# 2. Native bridge
cp android-native/PhoneControlsPlugin.java android/app/src/main/java/com/aria/companion/
cp android-native/MainActivity.java        android/app/src/main/java/com/aria/companion/   # overwrite
#    then paste android-native/AndroidManifest-additions.xml into android/app/src/main/AndroidManifest.xml
cp /path/to/google-services.json android/app/

# 3. Get your debug SHA-1 and add it in Firebase (Project settings → Android app)
cd android && ./gradlew signingReport      # copy the SHA1 of variant "debug"; Google Sign-In fails without it

# 4. In android/app/build.gradle make sure the bottom has:  apply plugin: 'com.google.gms.google-services'
#    and android/build.gradle has:  classpath 'com.google.gms:google-services:4.4.2'

# 5. Build
cd .. && npm run apk:debug
# → android/app/build/outputs/apk/debug/app-debug.apk   (adb install -r app-debug.apk, or send it to the phone)
```
Release APK/AAB: Android Studio → **Build → Generate Signed Bundle / APK**, create a keystore, add the **release** SHA-1 to Firebase too.
Set `minSdkVersion` ≥ 23 in `android/variables.gradle`.

## 4. Notes & limits
- **Wake word** uses the OS speech recognizer in a restart loop: fine in the foreground, battery-hungry, may click/beep on some phones, and stops when the app is backgrounded. For true always-on use, swap `wakeword.js` for an on-device keyword spotter (e.g. Picovoice Porcupine custom keyword) — same `startWakeWord(name, onWake)` contract.
- **Model name** is auto-discovered from your key (`bidiGenerateContent` + `native-audio`), so model retirements don't break the app. Affective dialog and whisper behaviour require a native-audio model.
- **WhatsApp** can't be auto-sent by Android; she opens the chat with the message pre-filled and you tap send. **Calls** dial immediately once CALL_PHONE is granted (change `ACTION_CALL` to `ACTION_DIAL` in the plugin if you want a confirm tap).
- **Quota**: audio streams continuously while awake; the 30 s auto-sleep and the 8 s check-in limit that. Free-tier Live sessions have rate/time limits.
- BYOK means the key is in the WebView's memory and in the WebSocket URL; use a key restricted to the Generative Language API in Google AI Studio / Cloud Console.
