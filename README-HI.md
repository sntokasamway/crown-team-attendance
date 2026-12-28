# Crown Team Attendance — Android APK Build

## GitHub se APK banane ka tarika (Vivo X200 se)

1. GitHub app ya Chrome me https://github.com kholkar sign in karein.
2. `+` → **New repository** chunen.
3. Repository name: `crown-team-attendance`
4. **Public** ya **Private** chun sakte hain; phir **Create repository**.
5. Is ZIP ko extract karke iske saare files/folders repository ke root me upload karein.
   - GitHub website par repository kholen → **Add file** → **Upload files**.
   - ZIP ko seedha upload na karein; pehle extract karke andar ke files upload karein.
6. Upload/commit ke baad **Actions** tab kholen.
7. `Build Crown Team Attendance APK` workflow chunen; zarurat ho to **Run workflow** dabayen.
8. Build complete hone par workflow run kholen → **Artifacts** → `Crown-Team-Attendance-APK` download karein.
9. ZIP artifact ko phone me extract karein. `app-debug.apk` par tap karke install karein.

## Current build scope
- Android WebView wrapper around the current interactive prototype.
- Local device storage for prototype data.
- Android system print dialog for the report/PDF flow.
- Manifest declares INTERNET only; no contacts, location, camera, microphone, phone or SMS permissions.
- This build does **not yet implement Supabase login/cloud synchronization**. The previously created Supabase backend is not connected to this prototype yet.
- This is a debug APK for testing, not a production-signed release. Keep the GitHub repository private if you prefer not to publish the source.

## Technical
- Android Gradle Plugin 8.7.3
- Java 17
- compileSdk 35, minSdk 23
