# AARADHYA AI (Android)

Official public release repository for **AARADHYA AI** — a voice-first AI companion for Android.

> This repository hosts **official compiled APK releases only**. The source code is private and proprietary.

## Download Latest Release

| Field | Details |
| :--- | :--- |
| **App Name** | AARADHYA AI |
| **Package ID** | `com.AARADHYA.assistant` |
| **Latest Version** | `1.0.0` |
| **File** | `AARADHYA-AI-v1.0.0-release.apk` |
| **Size** | `3.46 MB` (`3,628,337` bytes) |
| **Requirements** | Android 8.0 (API 26) or newer |
| **Updated** | 2026-12-22 |

- **[View Latest Release](https://github.com/Abhinay977/AARADHYA-AI-Releases/releases/latest)**
- **[Direct APK Download (`v1.0.0`)](https://github.com/Abhinay977/AARADHYA-AI-Releases/releases/download/v1.0.0/AARADHYA-AI-v1.0.0-release.apk)**

---

## Features

- **Real-Time Voice & Text Companion:** Talk or type naturally in Hinglish or English.
- **Bring Your Own Gemini API Key:** Uses your own Google Gemini API key, stored encrypted on your device.
- **App & Media Control:** Open apps and control music/media playback hands-free.
- **Device Controls:** Manage flashlight, Wi-Fi, Bluetooth, brightness, and common phone settings.
- **Calls & Prime Contacts:** Save quick-access contacts for instant voice calling and call handling.
- **Messaging & WhatsApp Assistance:** Send messages and navigate chats on command.
- **Optional Screen Vision & Automation:** Explain what is on screen and perform taps, scrolls, or typing when asked.
- **Floating Orb & Background Mode:** Quick access overlay with one-tap **Stop AI / Start AI** control.

---

## Step-by-Step Setup Guide

### Step 1: Download & Install the APK

1. Open the **[Latest Release page](https://github.com/Abhinay977/AARADHYA-AI-Releases/releases/latest)** on your Android phone.
2. Tap **`AARADHYA-AI-v1.0.0-release.apk`** to download it.
3. Open the downloaded APK from your notifications or **Files / Downloads** app.
4. If Android asks, tap **Settings** and turn on **Allow from this source** (Install unknown apps) for your browser or file manager.
5. Go back and tap **Install**.
6. If Google Play Protect shows a warning for an app outside the Play Store, tap **More details** → **Install anyway** (only if you downloaded it from this official repository).
7. Tap **Open** when installation finishes.

---

### Step 2: Get Your Free Google Gemini API Key

1. Open **[Google AI Studio](https://aistudio.google.com/apikey)** in your browser (or tap **`Get a free Gemini API key at Google AI Studio ↗`** inside the app).
2. Sign in with your Google account.
3. Accept the terms if prompted.
4. Tap **Create API key**.
5. Copy the generated key (starts with `AIza...` or `AQ...`).

> Keep your API key private—do not share it publicly or post screenshots showing it.

---

### Step 3: Connect Your API Key in AARADHYA

1. On first launch, AARADHYA opens the **CONNECT GEMINI KEY** popup.
2. *(Optional)* Enter your name in **Your Name (Optional)**.
3. Under **Gemini API Key**, tap **Paste** to paste the key you copied (tap **Show** / **Hide** if you want to check it).
4. Tap **VERIFY & CONNECT**.
5. Wait for the verification message to confirm your key works and connect.

*(If you tapped **Later**, you can add or update your key anytime from **Settings → GEMINI LIVE CONFIG → Verify Key**.)*

---

### Step 4: Enable Permissions (Settings)

Open the **Settings** icon in the top bar and scroll to **BACKGROUND ASSISTANT** and **SYSTEM & PERMISSIONS**. Tap each row you want to enable:

1. **Microphone** — Allow when prompted so AARADHYA can hear your voice.
2. **Accessibility Service** *(recommended for full phone/screen/WhatsApp control)*:
   - Tap **Accessibility Service** in AARADHYA Settings.
   - Select **AARADHYA** → turn it **ON** → tap **Allow**.
   - **On Android 13 / 14 / 15, if the toggle is greyed out ("Restricted setting"):**
     1. Open phone **Settings → Apps → AARADHYA**.
     2. Tap the **⋮** (three dots) menu at the top right.
     3. Tap **Allow restricted settings** and confirm with your PIN/fingerprint.
     4. Return to **Accessibility** and turn **AARADHYA** **ON**.
3. **Background Launch Permission** *(for floating orb & using AARADHYA over other apps)*:
   - Tap **Background Launch Permission** and enable **Display over other apps** for AARADHYA.
   - Also toggle **Work in Background** **ON** if you want AARADHYA to keep working while using other apps.
4. **Battery Optimization** *(recommended so Android doesn't close AARADHYA)*:
   - Tap **Battery Optimization** and allow **Unrestricted** / ignore battery optimization.
5. **Caller ID (Call Logs & Contacts)** *(optional — for voice calling & announcing callers)*:
   - Tap **Caller ID (Call Logs & Contacts)** and allow Contacts/Phone/Call Log permissions.
6. **Modify System Settings (Brightness/Timeout)** *(optional — for brightness & screen timeout voice commands)*:
   - Tap the row and toggle **Allow modify system settings** **ON**.
7. **Do Not Disturb & Silent Mode Access** *(optional — for silent/DND voice commands)*:
   - Tap the row and grant DND access to **AARADHYA**.

---

### Step 5: Personalize AARADHYA (Optional)

Still inside **Settings**, customize the app the way you like:

- **GEMINI LIVE CONFIG:** Choose your **AI Model** and **Voice**.
- **PERSONALITY MODE:**
  - **GF Mode** — Warm, caring Hinglish
  - **Professional** — Formal, crisp English
  - **Assistant** — Balanced & friendly
- **PRIME CONTACTS:** Tap **`+ ADD PRIME CONTACT`** to save favorite contacts so you can say *"call my close friend"* or *"call my second contact"*.
- Tap the red **`SAVE SETTINGS`** button at the bottom when finished.

---

### Step 6: Start Using AARADHYA

- **Talk by voice:** Tap the **orb** or **mic** button and speak naturally in Hinglish or English.
- **Type instead:** Tap the **keyboard** icon, type your command, and tap **Send**.
- **Try quick commands:** Tap suggestion chips like **Open YouTube**, **Device status**, **Flashlight on**, or **Open WhatsApp**.
- **Stop / Restart completely:**
  - Tap **Stop AI** to fully turn off the mic and commands.
  - Tap **Start AI** to resume anytime.
  - Tap **Refresh** to reset the current session and start fresh.

---

## Troubleshooting

- **Accessibility toggle is greyed out:** Android blocks accessibility for sideloaded APKs by default. Go to **Phone Settings → Apps → AARADHYA → ⋮ → Allow restricted settings**, then try again.
- **API key fails verification:** Make sure there are no extra spaces, your internet connection is active, and you copied the full key from [Google AI Studio](https://aistudio.google.com/apikey).
- **AARADHYA stops in the background:** Turn **Work in Background** **ON**, disable **Battery Optimization** for AARADHYA, and on phones like Xiaomi/Redmi/Realme/OnePlus/Vivo/Samsung also enable **Autostart** / **Background activity** in phone app settings.
- **App won't install:** Make sure you have Android 8.0+ and allowed **Install unknown apps** for your browser or file manager.

---

## Privacy & Security

- This app uses your own **Google Gemini API key**, stored encrypted locally via **Android Keystore**.
- Android cloud backups are disabled (`allowBackup="false"`).
- Always download APKs only from the [official Releases page](https://github.com/Abhinay977/AARADHYA-AI-Releases/releases).

---

## Support

Found a bug or have a suggestion? Open an issue on the [Issues page](https://github.com/Abhinay977/AARADHYA-AI-Releases/issues).

---

## License

See the [LICENSE](LICENSE) file in this repository for full terms.

Copyright © 2026 AARADHYA. All rights reserved.
