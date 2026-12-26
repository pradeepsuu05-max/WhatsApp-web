# My WhatsApp Web — Build, Install & Test Guide

This Android app uses Kotlin, Jetpack Compose, Material 3, CameraX + ZXing QR inspection, DataStore preferences, and a hardened HTTPS-only `WebView` pointing directly to `https://web.whatsapp.com/`.

## Security & Official API Scope

- Uses **only official WhatsApp-supported linking interfaces** (`https://web.whatsapp.com/` and `https://wa.me/`).
- **Never** collects WhatsApp passwords, SMS messages, or OTP verification codes.
- **Never** generates fake pairing codes or simulates a connected chat list when no real session exists.
- Session cookies stay strictly local to the device (`android:allowBackup="false"` and excluded in `backup_rules.xml` / `data_extraction_rules.xml`).
- Media/file attachments use Android's zero-permission **Photo Picker** / **Document Picker** (`PickVisualMedia` / `OpenDocument`) — no broad storage permissions required.

> **Important limitation:** WhatsApp does not publish an open third-party API for personal accounts to read chats or mint QR/pairing codes programmatically. This app therefore connects through the genuine official `web.whatsapp.com` flow and provides a local camera QR inspector for checking WhatsApp QR payloads safely.

## Build the APK

### Option 1: Android Studio
1. Open this project folder in Android Studio (JDK 17+).
2. Wait for Gradle sync to complete.
3. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find the debug APK at:
   `app/build/outputs/apk/debug/app-debug.apk`

### Option 2: Command Line
```bash
./gradlew :app:assembleDebug
```

### Signed Release APK
Set your keystore environment variables and run:
```bash
export KEYSTORE_PATH=/path/to/my-upload-key.jks
export STORE_PASSWORD=your_store_password
export KEY_PASSWORD=your_key_password
./gradlew :app:assembleRelease
```
Output: `app/build/outputs/apk/release/app-release.apk`

## Install & Update on an Android Phone

1. Transfer the `.apk` file to your Android phone (or install directly over USB):
   ```bash
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```
2. On the phone, allow **Install unknown apps** for your file manager when prompted and tap **Install**.
3. To update later, install a newer APK signed with the **same keystore** — your preferences update cleanly without uninstalling.

## Testing Both Linking Options

### Option A: Link with QR Code
1. Tap **Open Official QR** on the Link tab to load the real desktop `web.whatsapp.com` QR screen.
2. On your primary phone, open **WhatsApp → Linked Devices → Link a Device** and scan the QR code shown.
3. Alternatively, tap **Scan with Camera** to grant camera permission and inspect an existing WhatsApp Web QR code or `wa.me` link locally (masks sensitive keys and never fakes a login).

### Option B: Link with Phone Number
1. Tap **Link with Phone Number**, select your country, and enter your phone number.
2. Tap **Open Official Pairing Flow** to open `web.whatsapp.com` with your formatted number copied one tap away.
3. Inside WhatsApp Web, tap **Link with phone number**, paste your number, and wait for WhatsApp to display your **genuine 8-character pairing code**.
4. Enter that code in **WhatsApp → Linked Devices → Link a Device → Link with phone number instead**.

### Unlink & Clear Session
- Open **Settings → Disconnect & Clear Local Session** (or the unlink icon in the Web tab toolbar) to wipe all WebView cookies, WebStorage, cache, and local phone draft.
- For full revocation, also log out from **WhatsApp → Linked Devices** on your primary phone.
