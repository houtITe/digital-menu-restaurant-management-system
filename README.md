# Restaurant Digital Menu and Order Management System

Initial workspace for a restaurant management mobile app and a customer-facing web menu.

## Architecture

- `restaurant_mobile`: Flutter Android application for Admin and Staff workflows.
- `customer_web`: Separate Flutter Web application for QR-based customer menu and ordering.
- `documentation`: Reserved for project specifications and technical notes.

## Technology stack

Flutter, Dart, Riverpod, GoRouter, Freezed annotations, JSON annotations, SharedPreferences, and Git. Firebase is reserved for a future integration phase.

## Folder structure

```text
restaurant_digital_menu/
├── restaurant_mobile/
├── customer_web/
├── documentation/
└── README.md
```

## Run the applications

```bash
cd restaurant_mobile
flutter pub get
flutter run
```

```bash
cd customer_web
flutter pub get
flutter run -d chrome
```

Build commands:

```bash
cd restaurant_mobile && flutter build apk --debug
cd customer_web && flutter build web
```
