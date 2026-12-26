# GBLSS Bund Murad Manghopir — Android school management app

**School:** GBLSS Bund Murad Manghopir, Karachi West, Sindh  
**SEMIS:** 408180385  
**Phone:** 03452287549  
**Email:** GBLSS_Bund_Murad@gmail.com  
**Android package:** `pk.edu.gblss.bundmurad`

## App features in this starter version
- Staff sign-in with Firebase email/password
- Cloud Firestore records for students, attendance, examinations, teachers and announcements
- English, Urdu and Sindhi dashboard labels
- Add and view records; deletion is intended for administrators

## Build the APK automatically
This project includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`. After the project is uploaded to a GitHub repository:
1. Open the repository's **Actions** tab.
2. Select **Build GBLSS Android APK**.
3. Press **Run workflow** (or push to the `main` branch).
4. When the run finishes, open it and download the artifact named **GBLSS-Bund-Murad-APK**. It contains `app-release.apk`.

The workflow creates the Android platform folder, configures the supplied Firebase Android file, and builds the APK using Flutter.

## Firebase setup required before staff can sign in
The Firebase project configuration file is included as `android-google-services.json`.
1. In Firebase Console, open **Authentication → Sign-in method** and enable **Email/Password**.
2. Under **Authentication → Users**, create the first administrator account using an email address and password you control.
3. Open **Firestore Database → Data** and create a collection named `users`.
4. Create a document whose document ID is the administrator's exact Firebase Authentication UID. Add:
   - `active` — Boolean — `true`
   - `role` — String — `admin`
5. In **Firestore → Rules**, publish the rules from `firestore.rules` in this project.
6. Create each additional staff account in Authentication, then create `users/{uid}` with `active: true` and role `teacher` or `data_entry`.

Do not send passwords to anyone. Do not enter real student information until you have tested access using separate admin and staff accounts. This starter app has not undergone a formal security or production-readiness audit.

## Local build alternative
With Flutter and Android Studio installed, run `flutter create . --platforms=android --org pk.edu.gblss`, copy `android-google-services.json` to `android/app/google-services.json`, configure the Google Services Gradle plugin and matching application ID `pk.edu.gblss.bundmurad`, then run `flutter pub get` and `flutter build apk --release`.
