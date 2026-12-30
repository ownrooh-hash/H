# HILAL ROYAL EDITION 3.0

## Run
Serve this folder (`python3 -m http.server`) and open http://localhost:8000. GPS and compass need localhost or HTTPS.

## APIs (no key)
- Prayer times: api.aladhan.com/v1/timings and /calendar
- Quran text and audio (Alafasy): api.alquran.cloud/v1/surah

## Android APK (Capacitor)
1. Copy index.html, css, js and assets into `www/`.
2. `npm i @capacitor/core @capacitor/cli @capacitor/android`
3. `npx cap init Hilal com.example.hilal --web-dir=www && npx cap add android && npx cap open android`
4. In AndroidManifest.xml add ACCESS_FINE_LOCATION and ACCESS_COARSE_LOCATION.
5. للأذان في الخلفية: `npm i @capacitor/local-notifications && npx cap sync android`، ثم انسخ `assets/adhan.mp3` إلى `android/app/src/main/res/raw/adhan.mp3`، وأضف في AndroidManifest.xml الإذن `android.permission.USE_EXACT_ALARM` و`SCHEDULE_EXACT_ALARM`، واسمح للتطبيق بالعمل دون تقييد البطارية.
6. Build > Build APK in Android Studio. Test dialogs, file picker, GPS and compass on a real phone.

## Status
Written, not yet tested on a device or against the live APIs: clock, Hijri date, prayer times and monthly table, 19 Iraqi cities and GPS, Quran reading, bookmark and audio, Qibla, Tasbih, in-app Adhan, settings.
Background Adhan: coded with Capacitor Local Notifications (7 days ahead), needs step 5, untested.
Not built yet: Kurdish and English, Juz/page navigation, Adhkar, Hadith, daily verse, 99 Names, Islamic calendar and occasions, Ramadan mode, favorites, sharing, prayer progress.
