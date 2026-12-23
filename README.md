# Tasbeeh Counter — Native Android App (Kotlin)

This native Android project supports **true screen-off counting with the hardware Volume Up button** using an Android `AccessibilityService` with `flagRequestFilterKeyEvents` and a `PARTIAL_WAKE_LOCK`.

## Included Adhkar
- SubhanAllah (33)
- Alhamdulillah (33)
- Allahu Akbar (34)
- Astaghfirullah (100)
- La ilaha illallah (100)
- Salawat / Durood (100)
- SubhanAllahi wa bihamdihi (100)
- Hasbunallahu wa ni'mal wakeel (100)
- Ya Hayyu Ya Qayyum bi-rahmatika astagheeth (100)

## How to Build the APK
1. Install **Android Studio** (Koala / Ladybug or newer).
2. Extract this zip and select **Open** → choose the `TasbeehCounterAndroid` folder.
3. Let Gradle sync (it will download the listed AndroidX & Material dependencies automatically).
4. Connect your Android phone or go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Copy `app/build/outputs/apk/debug/app-debug.apk` to your phone and install it.

## How to Enable Screen-Off Volume Up Counting
1. Open **Tasbeeh Counter** on your phone.
2. Tap **Open Accessibility Settings**.
3. Go to **Downloaded apps / Installed services → Tasbeeh Volume Up Counter** and turn it **ON**.
4. Return to the app and lock/turn off your screen. Press **Volume Up** to count—you'll feel a single short vibration per count and a double vibration when a round completes.
5. **Tip:** In Android **Settings → Apps → Tasbeeh Counter → Battery**, set battery usage to **Unrestricted** so Android doesn't pause the service when the screen is off.
