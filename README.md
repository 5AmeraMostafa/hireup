# HireUp

HireUp is a job-search app for job seekers and employers, built so that people with disabilities can actually use it. Most job platforms are not built that way: a candidate states their disability type and the accessibility features they need, sees only the jobs that declare those features, and applies with a CV and a cover letter in a few taps. Employers post jobs, and the service side adds AI mock interviews with scoring and an AI CV classifier that sorts applicants by field.

Graduation project, Department of Information Technology, EELU, 2026. Supervised by Dr. Yasmine Mahmoud and Eng. Amr Gamal.

## Screenshots

| | | | |
| --- | --- | --- | --- |
| ![](docs/screenshots/role-selection.png)<br>Role selection | ![](docs/screenshots/job-details.png)<br>Job details | ![](docs/screenshots/filter-jobs.png)<br>Filter jobs | ![](docs/screenshots/accessibility-profile.png)<br>Accessibility profile |
| ![](docs/screenshots/disability-type.png)<br>Disability type | ![](docs/screenshots/accessibility-settings.png)<br>Accessibility settings | ![](docs/screenshots/forgot-password.png)<br>Forgot password | ![](docs/screenshots/candidate-profile.png)<br>Candidate profile |

## What the app does

- Onboarding slides and a splash screen, then a choice between Organization, Employer and People of Determination
- Accounts: sign up, sign in, forgot password with an OTP code, reset and confirmation
- Disability type selection, an accessibility profile with work preference, skills, education and experience, and an "accessible workplace needed" setting
- Accessibility settings: large text, high contrast, night mode, voice reading, sound alerts
- Job preferences: roles, location and job type
- Home with featured and popular jobs, search, and a saved-jobs list
- Job details with salary, location, description, requirements and reviews, plus an accessibility checklist: wheelchair access, elevator, accessible restrooms, quiet workspace, flexible hours
- Applying with a chosen profile and resume, a cover letter, and a file upload, then tracking the application through screening, technical, HR and offer stages
- Messages with companies and individuals, unread and archived threads, and interview threads
- Notifications for new activity, applications and interviews
- Profile menu with personal info, applications, proposals, resumes, an AI interview trainer, and settings
- Resume and portfolio upload with a portfolio link

## The team

A graduation project at the Faculty of Computers and Information Technology, EELU, built by three teams:

- **Flutter app**: Maha Ahmed, Amira Mostafa, Noha Ahmed
- **UI/UX design**: Alaa Yousri
- **Backend**: Sayed Mohamed, Kaream Osama, Rehab Emad, Nouran Emad
- **AI**: Ahmed Mohamed, Zohir Abdelatif

Supervised by Dr. Yasmine Mahmoud and Eng. Amr Gamal.

I was on the Flutter team. This repository is the Flutter application.

## Tech

- Flutter and Dart (Dart SDK 3.9), with `flutter_screenutil` for responsive sizing, `file_picker` for uploads and `dotted_border` for the upload areas
- Figma for the interface design
- Backend, built by the backend team: .NET 8, SQL Server, ASP.NET Identity and JWT
- AI service, built by the AI team: FastAPI and TensorFlow, with a CNN resume classifier

## Project structure

```
lib/
  main.dart                     app entry, screen sizing, starts at the splash screen
  onbording_screens/            splash and the three onboarding slides
  sign_in_screens/              login and registration
  forget_password_screens/      forgot password, OTP, new password, success
  firstjoptype.dart             first job type selection
  jop_preference.dart           roles, location and job type preferences
  homepage.dart                 bottom navigation, featured and popular jobs, saved jobs
  saved.dart                    saved jobs list
  Notifcations.dart             notifications
  jop_details/                  job details, apply, apply success, application tracking
  message_screens/              messages, unread, archive, interview
  profile_menu/                 profile menu, resume and portfolio
assets/images/                  illustrations, icons and logos used by the screens
android/ ios/ web/ windows/     platform projects (macos/ and linux/ too)
```

## Running it

```bash
flutter pub get
flutter run
```

You need a Flutter SDK with Dart 3.9 or newer, and an emulator or a connected device. All images the app uses are in `assets/images/` and are declared in `pubspec.yaml`, so no extra setup is needed.

## Known limitations

- This repository is the Flutter front end. There is no HTTP client and no API layer: no `http`, no `dio`, no Firebase. Screens navigate, validate and hold their state, and job, message and notification data is local sample data. Connecting it to the .NET backend and the AI service was the next step, and those services were built by the other two teams.
- Accounts, OTP and applications are local flows. They do not call a server yet.
- Some of the screens in the screenshots above are part of the project's full build and are not in this copy of the code: role selection, disability type, accessibility profile, accessibility settings and filter jobs. This repository covers onboarding, accounts, preferences, job search and details, applications, tracking, messages, notifications and profile.
- There is no state management package. Screens use `setState` and in-memory lists, so saved jobs and uploads reset when the app restarts.
- There are no automated tests in the Flutter app.
