<div align="center">

<img src="assets/brand/app_icon_1024.png" width="120" alt="Zekr app icon" />

# Zekr (ذِكْر)

**A fully offline Islamic companion app: Uthmani Mushaf reader, daily Azkar, electronic Sebha, and scheduled reminders.**

Built with Flutter, Clean Architecture and BLoC/Cubit.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![BLoC](https://img.shields.io/badge/State-BLoC%20%2F%20Cubit-1A4D3A?style=for-the-badge)
![Hive](https://img.shields.io/badge/Storage-Hive-FFA000?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-C5A059?style=for-the-badge)
![Platform](https://img.shields.io/badge/Android%20%7C%20iOS-3DDC84?style=for-the-badge&logo=android&logoColor=white)

<br/>

<img src="docs/screenshots/banner.png" alt="Zekr app screenshots" width="100%" />

</div>

---

## Overview

Zekr is a mobile app for daily worship. It puts the Quran, the daily Azkar, a digital tasbeeh counter and prayer-on-the-Prophet reminders in one place, and everything works without an internet connection.

The Quran is shown as the original Uthmani Mushaf pages (604 pages), and the interface supports Arabic and English with full RTL handling.

The project is also a practical example of Clean Architecture in Flutter: every feature is split into `data`, `domain` and `presentation` layers, with Cubits for state and repositories behind abstract contracts.

## Features

### Quran
- Uthmani Mushaf reading experience, page by page
- Navigate by **Surah index**, **Juz** or **page number**
- Save a bookmark and jump back to it anytime
- Tafseer bottom sheet
- Khatm dua and the virtue of reading the Quran
- Change the page background, plus a **dark Mushaf mode** for night reading

### Azkar
- Four categories: **Morning**, **Evening**, **After prayer** and **Before sleep**
- Tap-to-count cards with a progress bar for each zekr
- Virtue (fadl) note shown under each zekr

### Sebha
- Electronic tasbeeh with a large tap area
- Choose the dhikr from a list
- Target counter and round counter
- One-tap reset

### Reminders and settings
- Daily morning and evening Azkar notifications with a custom time for each
- Periodic **salawat on the Prophet** reminder with an adjustable interval
- Language switch (Arabic / English)
- Light and dark theme
- Notifications are scheduled locally, so they work without a connection

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/quran-reader.png" width="220" /><br/><sub><b>Mushaf reader</b></sub></td>
    <td align="center"><img src="docs/screenshots/quran-drawer.png" width="220" /><br/><sub><b>Navigation and tools</b></sub></td>
    <td align="center"><img src="docs/screenshots/azkar-categories.png" width="220" /><br/><sub><b>Azkar categories</b></sub></td>
    <td align="center"><img src="docs/screenshots/azkar-evening.png" width="220" /><br/><sub><b>Evening Azkar</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/sebha.png" width="220" /><br/><sub><b>Electronic Sebha</b></sub></td>
    <td align="center"><img src="docs/screenshots/settings-light.png" width="220" /><br/><sub><b>Settings</b></sub></td>
    <td align="center"><img src="docs/screenshots/settings-reminders.png" width="220" /><br/><sub><b>Reminders</b></sub></td>
    <td></td>
  </tr>
</table>

## Tech stack

| Area | Choice |
|------|--------|
| Framework | Flutter (Dart `^3.12`) |
| State management | `flutter_bloc` (Cubit), `equatable` |
| Local storage | `hive`, `hive_flutter`, `shared_preferences` |
| Notifications | `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| Localization | `flutter_localizations`, `intl` (Arabic / English, RTL) |
| Tooling | `flutter_launcher_icons`, `flutter_native_splash`, `flutter_lints` |

## Architecture

The app follows Clean Architecture. Each feature owns its three layers, and the domain layer is plain Dart with no Flutter imports.

```
lib/
├── core/                      # Shared infrastructure
│   ├── constants/             # Storage keys, notification IDs, defaults
│   ├── errors/                # Typed AppException hierarchy
│   ├── localization/          # AR / EN strings and delegate
│   ├── services/
│   │   ├── local_storage/     # Hive + SharedPreferences behind an abstraction
│   │   ├── notifications/     # Local notification scheduling
│   │   └── brightness/
│   ├── theme/                 # Material 3 light / dark theme and colors
│   └── utils/                 # Quran metadata (surah, juz, page maps)
├── features/
│   ├── quran/                 # data / domain / presentation
│   ├── azkar/                 # data / domain / presentation
│   ├── sebha/                 # data / domain / presentation
│   ├── notifications/         # presentation
│   ├── settings/              # presentation
│   └── home/                  # presentation (bottom navigation shell)
└── main.dart
```

| Layer | Responsibility |
|-------|----------------|
| **Presentation** | Pages, widgets, Cubits and States. UI only |
| **Domain** | Entities and repository contracts. Pure Dart |
| **Data** | Local data sources, models and repository implementations |

## Performance

The Mushaf is 605 page images, so asset size matters. They were converted from PNG to lossless WebP with a grayscale and alpha pipeline, with no visible quality loss:

| | Before | After |
|---|---|---|
| Quran page assets | 235.72 MB (PNG) | **113.26 MB (WebP)** |
| Reduction | | **about 52%** |

More details are in [OPTIMIZATION_REPORT.md](OPTIMIZATION_REPORT.md).

## Getting started

**Requirements:** Flutter SDK with Dart `^3.12`, and Android Studio or Xcode for device builds.

```bash
# Clone
git clone https://github.com/negro703/zekr.git
cd zekr

# Install dependencies
flutter pub get

# Run on a connected device or emulator
flutter run

# Build a release APK
flutter build apk --release
```

Regenerate the launcher icon and splash screen after changing the brand assets:

```bash
dart run flutter_launcher_icons
dart run flutter_native_splash:create
```

## Testing

```bash
flutter analyze
flutter test
```

The test suite covers the Quran, Azkar, Sebha and Notifications Cubits, the Quran repository and the reader page.

## Brand

| Role | Color | Hex |
|------|-------|-----|
| Primary | Deep Islamic Green | `#1A4D3A` |
| Secondary | Brushed Gold | `#C5A059` |

See [assets/brand/BRAND_IDENTITY.md](assets/brand/BRAND_IDENTITY.md) for the full identity.

## Author

**Ahmed Abdelfattah**, Mobile App Engineer
[GitHub](https://github.com/negro703) · [LinkedIn](https://www.linkedin.com/in/ahmedabdelfattah703)

---

<div align="center">

*May Allah accept it. Do not forget to remember Him.*

</div>
