# Hostel Mess Management App

Flutter client for the Hostel Mess Management System. The application source lives in `mess_app_frontend/` and is organized by feature.

## Features represented in the source

- Authentication and profile screens
- Member and room workflows
- Menus, meal records, and mess-off scheduling
- Billing and payment screens
- Dashboard, settings, and notifications

## Technology

- Flutter and Dart (Dart SDK constraint: `^3.11.3`)
- Provider for state management
- Dio for HTTP requests
- GoRouter for navigation
- Shared Preferences and Flutter Secure Storage for local state
- Firebase Messaging and local notifications integrations

## Run locally

Install the Flutter SDK, then run:

```sh
cd mess_app_frontend
flutter pub get
flutter run
```

Configure the API endpoint and Firebase project settings for your development environment before testing authenticated or notification workflows. Never commit production credentials.

## Backend

The companion API is maintained in [messapp-backend](https://github.com/Yousif-Sahito/messapp-backend). API availability and supported targets depend on the backend configuration and the Flutter platform setup in this repository.
