# ui_with_gorouter

**A minimal multi-flow Flutter UI app demonstrating `go_router` stateful shell navigation and auth-guard redirects.**
**یک اپلیکیشن مینیمال فلاتر برای پیاده‌سازی ناوبری چندمسیره با `go_router`، شل تب‌بندی‌شده و هدایت مبتنی بر احراز هویت.**

![Flutter](https://img.shields.io/badge/Flutter-App-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.13.5-0175C2?logo=dart&logoColor=white)
![go__router](https://img.shields.io/badge/go__router-%5E18.1.3-02569B)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

## Overview

**ui_with_gorouter** is a minimal Flutter sample (`Multi-Flow App`) built with **`go_router`**. It showcases persistent bottom-navigation tabs using `StatefulShellRoute.indexedStack`, nested sub-routing, and a reactive redirect-based authentication guard driven by a `Listenable` auth service.

## Key Features

- **Declarative Routing (`MaterialApp.router`)**: Centralized `GoRouter` configuration with `initialLocation: '/'` in `lib/main.dart`.
- **Auth-Guard Redirects**: Watches `globalAuthService` via `refreshListenable` and enforces conditional redirection based on `isAuthGuardEnabled` and `isAuthenticated`:
  - Guard disabled → allows free navigation with no redirects.
  - Unauthenticated & not on `/login` → redirects to `/login`.
  - Authenticated & on `/login` → redirects to `/`.
- **Persistent Tabbed Navigation**: Uses `StatefulShellRoute.indexedStack` wrapped in `ScaffoldWithNavBar` across three branches:
  - `/` (`HomePage`) with nested route `/details` (`DetailsPage`)
  - `/explore` (`ExplorePage`)
  - `/settings` (`SettingsPage`)
- **Dedicated Login Flow**: Standalone `/login` route (`LoginPage`) outside the bottom-navigation shell.

## Tech Stack & Dependencies

Exact packages from `pubspec.yaml` (Dart SDK `^3.13.5`):

| Package | Version | Purpose |
| :--- | :---: | :--- |
| `go_router` | `^18.1.3` | Declarative routing, `StatefulShellRoute`, and auth redirects |
| `cupertino_icons` | `^1.0.8` | Default Cupertino icon set |
| `flutter` | `SDK` | Flutter framework |

**Dev dependencies:** `flutter_test` (SDK), `flutter_lints` (`^6.0.0`).

## Project Structure

```text
ui_with_gorouter/
├── lib/
│   ├── pages/
│   │   ├── details_page.dart    # Nested /details route under Home
│   │   ├── explore_page.dart    # /explore branch
│   │   ├── home_page.dart       # / branch
│   │   ├── login_page.dart      # /login route (outside shell)
│   │   └── setting_page.dart    # /settings branch (SettingsPage)
│   ├── sevices/
│   │   └── auth_service.dart    # globalAuthService (note directory typo: 'sevices')
│   ├── widgets/
│   │   └── scaffold_with_nav_bar.dart
│   └── main.dart                # GoRouter config & MaterialApp.router
├── test/
│   └── widget_test.dart
├── android/                     # MainActivity.java, Aliyun Maven mirrors
├── pubspec.lock
└── pubspec.yaml
```

## Prerequisites & Getting Started

- **Flutter SDK** compatible with Dart `^3.13.5`
- **Android SDK** & **JDK 17**

```bash
git clone https://github.com/sadranosaurusrex/ui_with_gorouter.git
cd ui_with_gorouter
flutter pub get
flutter run
```

## Notes

- **Directory spelling**: The auth service directory is intentionally kept as `lib/sevices/auth_service.dart` (missing the `r` in `services`) to match the source imports in `lib/main.dart`.
- **Android host**: Uses `MainActivity.java` (Java) and configures Aliyun Maven mirrors in `android/build.gradle.kts`, with the default `com.example.ui_with_gorouter` application ID.
- **Committed build artifacts**: The repository currently contains `test_download.jar` at the root and Gradle problem HTML reports under `android/build/reports/` and `android/gradle/build/reports/` (which also skew GitHub's language bar toward HTML).

---

<a id="persian"></a>

<div dir="rtl">

## معرفی پروژه

**ui_with_gorouter** یک اپلیکیشن نمونه و مینیمال فلاتر (`Multi-Flow App`) با پکیج **`go_router`** است. این پروژه ناوبری تب‌بندی‌شده با حفظ وضعیت هر تب (`StatefulShellRoute.indexedStack`)، مسیرهای تودرتو (Nested Routes) و مکانیزم هدایت خودکار مبتنی بر وضعیت احراز هویت (Auth Guard) را نمایش می‌دهد.

## قابلیت‌های کلیدی

- **مسیریابی اعلانی (`MaterialApp.router`)**: پیکربندی متمرکز `GoRouter` با مسیر اولیه `'/'` در `lib/main.dart`.
- **محافظ احراز هویت (Auth-Guard Redirect)**: شنود تغییرات `globalAuthService` از طریق `refreshListenable` و اعمال شرط‌های هدایت بر اساس `isAuthGuardEnabled` و `isAuthenticated`:
  - در صورت غیرفعال بودن گارد → بدون ریدایرکت.
  - کاربر واردنشده خارج از `/login` → هدایت به `/login`.
  - کاربر واردشده در صفحه `/login` → هدایت به `/`.
- **ناوبری پایین صفحه با حفظ وضعیت تب‌ها**: استفاده از `StatefulShellRoute.indexedStack` همراه با ویجت `ScaffoldWithNavBar` شامل سه شاخه:
  - `/` (`HomePage`) همراه با مسیر تودرتوی `/details` (`DetailsPage`)
  - `/explore` (`ExplorePage`)
  - `/settings` (`SettingsPage`)
- **صفحه ورود مستقل**: مسیر `/login` (`LoginPage`) خارج از نوار ناوبری پایین صفحه.

## فناوری‌ها و وابستگی‌ها

پکیج‌های دقیق مندرج در `pubspec.yaml` (نسخه Dart SDK برابر `^3.13.5`):

| پکیج | نسخه | کاربرد |
| :--- | :---: | :--- |
| `go_router` | `^18.1.3` | مسیریابی اعلانی، `StatefulShellRoute` و ریدایرکت احراز هویت |
| `cupertino_icons` | `^1.0.8` | آیکون‌های پیش‌فرض کوپرتینو |
| `flutter` | `SDK` | فریمورک فلاتر |

**وابستگی‌های توسعه (Dev):** `flutter_test` (SDK)، `flutter_lints` (`^6.0.0`).

## ساختار پروژه

<div dir="ltr">

```text
ui_with_gorouter/
├── lib/
│   ├── pages/
│   │   ├── details_page.dart    # Nested /details route under Home
│   │   ├── explore_page.dart    # /explore branch
│   │   ├── home_page.dart       # / branch
│   │   ├── login_page.dart      # /login route (outside shell)
│   │   └── setting_page.dart    # /settings branch (SettingsPage)
│   ├── sevices/
│   │   └── auth_service.dart    # globalAuthService (note directory typo: 'sevices')
│   ├── widgets/
│   │   └── scaffold_with_nav_bar.dart
│   └── main.dart                # GoRouter config & MaterialApp.router
├── test/
│   └── widget_test.dart
├── android/                     # MainActivity.java, Aliyun Maven mirrors
├── pubspec.lock
└── pubspec.yaml
```

</div>

## پیش‌نیازها و نحوه اجرا

- **Flutter SDK** سازگار با Dart `^3.13.5`
- **Android SDK** و **JDK 17**

<div dir="ltr">

```bash
git clone https://github.com/sadranosaurusrex/ui_with_gorouter.git
cd ui_with_gorouter
flutter pub get
flutter run
```

</div>

## نکات فنی

- **نام پوشه سرویس**: مسیر فایل سرویس احراز هویت در مخزن `lib/sevices/auth_service.dart` (بدون حرف `r`) است و در ساختار پروژه دقیقاً مطابق کد اصلی درج شده است.
- **میزبان اندروید**: از `MainActivity.java` (جاوا)، مخازن آینه‌ای Aliyun در `android/build.gradle.kts` و شناسه پیش‌فرض `com.example.ui_with_gorouter` استفاده می‌کند.
- **فایل‌های اضافی داخل مخزن**: فایل `test_download.jar` در ریشه مخزن و گزارش‌های HTML گریدل در `android/build/reports/` و `android/gradle/build/reports/` کامیت شده‌اند (که باعث شده در نمودار زبان‌های گیت‌هاب، HTML سهم بیشتری نشان دهد).

</div>

---

<p align="center">Built by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a></p>
