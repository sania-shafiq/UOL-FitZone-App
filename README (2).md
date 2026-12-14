# UOL FitZone

An Android app for the **UOL Sports Complex** that lets students and staff register as members, sign in, and see the complex's facilities. Built in **Java** with the **Empty Views Activity** template and Material Components.

**SAP ID:** 70146868

---

## The Problem

At the UOL Sports Complex (gym, swimming pool, cricket ground and squash courts) members currently sign a paper register at reception. Staff cannot tell who is a registered member, and members cannot see which facilities are open to them. UOL FitZone is the first version of an app that fixes this.

## Features

- **Splash screen:** the FitZone logo fades in (1.5 s), then Sign In opens after 3 s. The app has its own launcher icon.
- **Sign Up:** wave-design screen with full name, SAP ID, email, password and confirm password.
  - Rejects empty fields, a SAP ID that is not exactly 8 digits, and passwords that do not match.
  - Shows "Account created" and returns to Sign In on success.
- **Sign In:** logs in with the same email and password.
  - "Please sign up first" if no account exists yet.
  - "Invalid email or password" on a mismatch.
- **Main screen:** bottom navigation with three tabs.
  - **Home:** welcome message by name and a banner (Gym, Pool, Cricket) that changes on every tap.
  - **Facilities:** the four facilities as cards, and a badge showing **4** on the tab.
  - **Profile:** digital member card with name, email and FitZone member ID (`FZ-<SAP ID>`).
- **Lifecycle logging:** all seven Activity callbacks are logged in Logcat.

## App Flow

```
Splash --(3 s)--> Sign In --"New member? Sign Up"--> Sign Up
                     ^                                   |
                     |__ putExtra(name, SAP ID, email, password) __|
                     |
                     +--(on match, putExtra(name, SAP ID, email))--> Main Screen
                                                                     (Home | Facilities | Profile)
```

## Tasks Covered

| Task | Topic | Where to look |
|---|---|---|
| 1 | Splash screen and app icon | `SplashActivity.java`, `res/mipmap-*` |
| 2 | Sign Up with wave UI and validation | `SignUpActivity.java`, `activity_signup.xml`, `wave_top.xml`, `wave_bottom.xml` |
| 3 | Sign In with Intent data | `SignInActivity.java` |
| 4 | Java fundamentals (`Member`, ArrayList, for-each) | `Member.java`, `FacilitiesFragment.java` |
| 5 | Bottom navigation and badge | `MainActivity.java`, `res/menu/bottom_nav_menu.xml` |
| 6 | Fragment content and Bundle | `HomeFragment.java`, `FacilitiesFragment.java`, `ProfileFragment.java` |
| 7 | Activity lifecycle logging | `MainActivity.java` |

## Tech Stack

| | |
|---|---|
| Language | Java 11 |
| Min SDK / Target SDK | 24 / 34 |
| Build | Gradle 8.7, Android Gradle Plugin 8.5.2 |
| UI | Material Components 1.12.0, AppCompat, ConstraintLayout |
| Navigation | `BottomNavigationView` with Fragments |
| Icons | Material Design icons (vector drawables) |

## Project Structure

```
FitZone_70146868/
├── app/src/main/
│   ├── java/com/uol/fitzone/
│   │   ├── SplashActivity.java
│   │   ├── SignInActivity.java
│   │   ├── SignUpActivity.java
│   │   ├── MainActivity.java
│   │   ├── HomeFragment.java
│   │   ├── FacilitiesFragment.java
│   │   ├── ProfileFragment.java
│   │   ├── Member.java
│   │   └── Constants.java
│   ├── res/
│   │   ├── layout/          activity and fragment layouts
│   │   ├── drawable/        vector icons, waves, shapes
│   │   ├── drawable-nodpi/  logo and banner images
│   │   ├── menu/            bottom_nav_menu.xml
│   │   ├── mipmap-*/        launcher icons
│   │   └── values/          colors, strings, themes
│   └── AndroidManifest.xml
├── build.gradle
├── settings.gradle
└── gradle/wrapper/
```

## Getting Started

**Requirements:** Android Studio (Koala or newer), JDK 17 or newer, and an emulator or Android device (Android 7.0 / API 24 or higher).

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repository-name>.git
   ```
2. Open Android Studio and choose **File > Open**, then select the project folder.
3. Wait for Gradle sync to finish (internet is needed the first time).
4. Press **Run** and pick an emulator or device.

## Using the App

1. Open the app and wait for the splash screen.
2. Tap **New member? Sign Up**, fill in all five fields and press **Sign Up**.
3. Sign in with the same email and password.
4. Explore **Home**, **Facilities** and **Profile** from the bottom bar.

> The account is kept in memory only in this first version, so you need to sign up again after the app is fully closed. A later version can store accounts with SharedPreferences, Room or a server.

## Viewing the Lifecycle Logs (Task 7)

`MainActivity` overrides `onCreate`, `onStart`, `onResume`, `onPause`, `onStop`, `onRestart` and `onDestroy`, each logging with `Log.d("FitZone", ...)`.

1. Open **Logcat** in Android Studio.
2. Filter with `tag:FitZone`.
3. Sign in, then press Home to minimise the app and reopen it. The callbacks appear in order:

```
onCreate -> onStart -> onResume          (screen opens)
onPause  -> onStop                       (app minimised)
onRestart -> onStart -> onResume         (app opened again)
onPause  -> onStop -> onDestroy          (app closed)
```

## Screenshots

| Sign In | Home (Gym) | Home (Pool) |
|:---:|:---:|:---:|
| <img src="screenshots/signin.jpg" width="220"> | <img src="screenshots/home_gym.jpg" width="220"> | <img src="screenshots/home_pool.jpg" width="220"> |

| Home (Cricket) | Facilities | Profile |
|:---:|:---:|:---:|
| <img src="screenshots/home_cricket.jpg" width="220"> | <img src="screenshots/facilities.jpg" width="220"> | <img src="screenshots/profile.jpg" width="220"> |

## Author

**SAP ID:** 70146868
Mobile Application Development (Android, Java)

## License

This project was created for academic purposes.
