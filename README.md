# AI Trading Assistant (Floating Overlay + Bangla Voice)

An Android app featuring a **floating circular neon overlay widget** that sits on top of trading apps, analyzes candlestick charts using **Gemini Vision AI** (or local Demo mode), announces signals in **Bangla voice (TTS)**, and answers follow-up questions in Bangla via **Speech Recognition**.

> **Note:** AI chart analysis is probabilistic and for educational/analytical assistance only. No trading bot can guarantee wins.

## How to Build the `.apk`

### Option 1: GitHub Actions (No PC / Android Studio Needed)
1. Create a new repository on GitHub and upload all files from this folder.
2. Go to the **Actions** tab in your GitHub repo and run **Build Debug APK** (or push to `main`).
3. Once finished, download **app-debug** from **Artifacts**, extract it, and install `app-debug.apk` on your Android phone.

### Option 2: Android Studio (PC)
1. Open this folder in **Android Studio** (Ladybug or newer recommended).
2. Let Gradle sync.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Find the APK in `app/build/outputs/apk/debug/app-debug.apk`.

## Setup on Phone
1. Open the app and grant **Display over other apps** and **Microphone** permissions.
2. (Optional) Paste your **Gemini API Key** for live AI screen analysis, or keep **Demo Mode** ON to test the floating widget and Bangla voice Q&A right away.
3. Tap **Start Floating Assistant** and open your trading chart app.
