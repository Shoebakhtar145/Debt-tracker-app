# Money & Debt Tracker — Android APK Project

This package wraps your app (`www/index.html`) with **Capacitor** so you can build a standalone `.apk`.

## Option A: Build in the Cloud (No Android Studio Needed)
1. Create a free repository on GitHub and upload all files from this folder.
2. Open the **Actions** tab on GitHub and run **Build Android APK**.
3. Download the **MoneyDebt-APK** artifact (`app-debug.apk`) and install it on your Android phone.

## Option B: Build Locally on Your Computer
Requires Node.js and Android Studio installed:
```bash
npm install
npx cap add android
npx cap open android
```
In Android Studio, click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
