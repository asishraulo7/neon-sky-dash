# Neon Sky Dash — Google Play Store Build Guide

## 1. Accounts Needed
- **Google Play Console** (play.google.com/console) — $25 one-time registration fee.
- **Google AdMob** (admob.google.com) — Free. Create an Android app and 3 Ad Units: Banner, Interstitial, and Rewarded.

## 2. Add Your AdMob IDs
1. Open `www/index.html` and replace the 3 test IDs in `ADMOB_IDS` (`banner`, `interstitial`, `rewarded`) with your real AdMob Ad Unit IDs.

## 3. Build the Android Project (on your PC/Mac with Node.js + Android Studio)
```bash
npm install
npx cap add android
npx cap sync android
```
Then open `android/app/src/main/AndroidManifest.xml` and add your **AdMob App ID** inside `<application>`:
```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY"/>
```

## 4. Export Signed `.aab` & Publish
1. Run `npx cap open android` to launch Android Studio.
2. Click **Build > Generate Signed Bundle / APK > Android App Bundle (.aab)**.
3. Upload the `.aab` to **Google Play Console** (new personal accounts require a 14-day closed test with 12 testers before Production release).
