# TaskForce HRMS Dashboard

**A Flutter web admin dashboard for the TaskForce HR system: manage staff, review photo/GPS attendance, handle e-leave requests, publish announcements and events, and export attendance reports to Excel.**

![Flutter](https://img.shields.io/badge/Flutter-Web-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20Hosting-FFCA28?logo=firebase&logoColor=black)
![State](https://img.shields.io/badge/State-BLoC%20%2F%20Cubit-5C6BC0)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/TaskForce-HRMS-Dashboard)

This is the **administrator side** of the TaskForce HR system. It reads and writes the same Firebase project as the employee mobile app, [TaskForce_HRMS](https://github.com/Syf-Almjd/TaskForce_HRMS).

> **Credits.** The responsive dashboard shell (side menu, header, layout helpers, `responsive.dart`) was started from the open-source *Flutter Responsive Admin Panel or Dashboard* template by Abu Anwar (MIT), whose license is kept in [LICENSE](LICENSE). The HR functionality, Firebase integration and state management on top of it are this project's own.

## What it does

- **Admin sign-in** with Firebase Auth (a single configured admin account).
- **Dashboard**: staff statistics cards, a list of all staff, and a chart of announcement and event post counts.
- **Staff management**: add, modify and delete staff accounts, and view or change the **staff registration key** that employees must enter in the mobile app.
- **Staff attendance**: latest check-ins per staff member, per-person attendance history, and **Excel (.xlsx) report export** (last 30 records or full history) generated in the browser.
- **Staff e-leave**: review leave requests and per-person history.
- **Announcements and events**: create, edit and delete posts shown in the mobile app.
- **Responsive layout** for desktop, tablet and phone widths.

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter (web build; also contains Android/iOS/desktop scaffolding) |
| State management | `flutter_bloc` (Cubits / Blocs) and `provider` (menu controller) |
| Backend | Firebase Auth, Cloud Firestore, Firebase Hosting (`cloud_functions`, `firebase_storage` declared) |
| Charts and reports | `fl_chart`, `excel` |
| UI | `google_fonts`, `flutter_svg`, `table_calendar`, `toastification`, `flutter_web_seo` |
| Security helpers | `dart_secure` (the author's package) |

## Architecture

```mermaid
flowchart LR
    Admin(["Admin (browser)"]) --> UI["Flutter web UI<br/>SideBar + SideBarTabs"]
    UI --> Cubits["Cubits / Blocs<br/>RemoteData, LocalData, Tabs, Navi"]
    Cubits --> Auth["Firebase Auth"]
    Cubits --> FS[("Cloud Firestore")]
    Cubits --> Excel["excel package<br/>report export"]
    Mobile["TaskForce_HRMS mobile app"] --> FS
    Host["Firebase Hosting<br/>build/web"] -.serves.-> UI
```

Firestore paths used (from `lib/config/utils/managers/app_constants.dart`):

| Data | Path |
|---|---|
| Staff profiles | `Users/PPKstaff/members/{uid}` |
| Registration key | `Users/PPKstaff` field `staffKey` |
| Admin profile | `Admins/PPKAdmin` |
| Attendance | `/Tabs/attendance/PPKstaff/...` |
| E-leave | `/Tabs/eleave/PPKstaff/...` |
| Announcements / Events | `/Tabs/announcement/PPKstaff`, `/Tabs/events/PPKstaff` |

## Project structure

```
lib/
├── main.dart                      # Firebase init, providers, MaterialApp
├── responsive.dart                # mobile / tablet / desktop helpers
├── config/                        # theme, constants, colors, localization ARB files
├── data/
│   ├── local/                     # LocalDataCubit (SharedPreferences)
│   └── remote/                    # RemoteDataCubit (Firebase), firebase_options.dart
├── domain/                        # models, auth gate, menu controller
└── presentation/
    ├── Cubits/                    # navigation and tab cubits
    └── Modules/
        ├── Authentication/        # admin login
        ├── SideBar/               # shell and side menu
        └── SideBarTabs/           # Dashboard, StaffAttendance, StaffEleave,
                                   # ManageStaff, Announcement, Events, Profile
firebase.json / .firebaserc        # Hosting configuration
```

## Getting started

**Prerequisites:** Flutter SDK (stable, Dart 3), Chrome, and a Firebase project with Auth (e-mail/password), Firestore and Hosting.

```bash
git clone https://github.com/Syf-Almjd/TaskForce-HRMS-Dashboard.git
cd TaskForce-HRMS-Dashboard
flutter pub get
flutter run -d chrome
```

Production build and deploy:

```bash
flutter build web
firebase deploy --only hosting
```

### Setup: use your own Firebase project

`lib/data/remote/firebase_options.dart` contains the original Firebase **client** configuration (public identifiers, not server secrets). To run against your own project:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Then update `.firebaserc` / `firebase.json` hosting targets to your own site, create an admin user in Firebase Auth, and set the admin e-mail constant `adminEmail` in `lib/config/utils/managers/app_constants.dart`. Restrict data access with Firestore Security Rules (not included in this repository).

## Status

Working portfolio project (2024), built for a single organisation (`PPKstaff` is hard-coded in the Firestore paths). Notes on the current state of the code:

- The Excel export uses `dart:html`, so it works on the web build only.
- `pubspec.yaml` still carries the template's old SDK constraint (`>=2.12.0 <3.0.0`); `pubspec.lock` was resolved with Dart 3.2 / Flutter 3.16.
- `firebase.json` declares two `hosting` blocks, and `.github/workflows/run_web.yml` is the template's GitHub Pages workflow (it targets `master` and the template's base href), so it is not a working CI for this project.
- No automated tests beyond the Flutter template stub.

## Author

**Saif Almajd** - full-stack / Flutter / AI engineer. GitHub: [@Syf-Almjd](https://github.com/Syf-Almjd)

Licensed under the MIT License (see [LICENSE](LICENSE)).
