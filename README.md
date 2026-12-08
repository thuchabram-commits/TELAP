# TELAP Android starter

A Kotlin + Jetpack Compose messaging starter using Firebase Authentication and Cloud Firestore.

## Included
- Email/password registration and sign-in
- User profile document creation
- Find another TELAP account by email
- One-to-one conversations
- Live Firestore message updates
- Dark interface

This is a starter app, not a finished Telegram replacement. It does not yet include push notifications, media uploads, voice/video calling, group chats, message encryption, account recovery UI, or abuse-reporting tools.

## Requirements
- Android Studio (current stable)
- JDK 17
- Android SDK 35
- A Firebase project

## Firebase setup
1. Create a project at https://console.firebase.google.com/
2. Add an Android app with package name `com.telap.app`.
3. Download `google-services.json` and put it in the `app/` folder (next to `build.gradle.kts`).
4. In Firebase Console > Authentication > Sign-in method, enable **Email/Password**.
5. In Firestore Database, create a database.
6. Open Firestore Rules, replace the rules with the contents of `firestore.rules`, and publish.
7. In Android Studio, open this project folder and allow Gradle sync.
8. Run on an emulator or Android phone.

## How to use
1. Create an account with an email and password (minimum 6 characters).
2. Ask another tester to create their TELAP account.
3. Tap **New chat** and enter the other person's registered email.
4. Open the conversation and send a message.

## Important security notes before public release
- The sample rules allow signed-in users to read user profile documents so email lookup works. This exposes registered email addresses to authenticated users. For a public app, replace email lookup with a trusted Cloud Function or another privacy-preserving contact discovery method.
- The client creates deterministic chat IDs. Production systems should validate chat creation and participant membership in trusted backend code.
- Do not deploy broad test-mode Firestore rules.
- Add App Check, rate limits, account deletion, reporting/blocking, moderation, privacy policy, and secure notification handling before launch.
- Standard Firestore messages are not end-to-end encrypted. Do not advertise them as private end-to-end encrypted chats.

## Build APK
In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
The debug APK is normally created under `app/build/outputs/apk/debug/`.
