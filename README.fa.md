<div dir="rtl" align="right">

[English](README.md) | [فارسی](README.fa.md)

# Dicee

[![Flutter](https://img.shields.io/badge/Flutter-3.47%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.4.4-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

یک اپلیکیشن ساده و سبک تاس‌انداز دو‌تایی ساخته‌شده با فلاتر. کافی است روی هرکدام از تاس‌ها بزنید تا هر دو تاس هم‌زمان چرخانده شوند و دو عدد تصادفی جدید بین ۱ تا ۶ نمایش داده شود.

## تصاویر برنامه

| آیکون برنامه | صفحه شروع (Splash) | حالت اولیه | پس از انداختن تاس |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/logo.png" width="200" alt="آیکون اپلیکیشن Dicee روی صفحه اصلی اندروید"/> | <img src="screenshots/splash_screen.png" width="200" alt="صفحه Splash اپلیکیشن Dicee"/> | <img src="screenshots/main_screen.png" width="200" alt="صفحه اصلی در حالت شروع با هر دو تاس روی عدد یک"/> | <img src="screenshots/main_screen(1).png" width="200" alt="صفحه اصلی پس از لمس تاس‌ها با نمایش اعداد دو و سه"/> |

یک ویدیوی کوتاه از کارکرد برنامه هم در مخزن قرار دارد: [مشاهده ویدیوی کوتاه دمو](screenshots/A_short_video_of_the_application.mp4).

## ویژگی‌های اصلی

- **انداختن هم‌زمان دو تاس با لمس:** دو تاس کنار هم نمایش داده می‌شوند و با زدن روی تاس چپ یا راست، هر دو تاس به‌صورت هم‌زمان تغییر می‌کنند.
- **تولید عدد تصادفی:** با استفاده از `Random().nextInt(6) + 1` از کتابخانه `dart:math`، برای هر تاس به‌صورت مستقل عددی بین ۱ تا ۶ تولید می‌شود.
- **چیدمان واکنش‌گرا:** استفاده از `Row` و ویجت‌های `Expanded` باعث می‌شود اندازه هر دو تاس در عرض‌های مختلف صفحه متناسب باقی بماند.
- **آیکون و Splash Screen اختصاصی:** آیکون لانچر و صفحه شروع اختصاصی برای اندروید و iOS تنظیم شده است.
- **ساختار چندپلتفرمی:** پوشه‌های میزبان برای اجرای پروژه روی Android، iOS و Web در مخزن وجود دارد.

## تکنولوژی‌ها و معماری پروژه

از آنجا که Dicee یک برنامه تک‌صفحه‌ای و متمرکز است، کل کد منطقی و رابط کاربری بدون پیچیدگی اضافه در فایل `lib/main.dart` نوشته شده است.

### ساختار پوشه‌ها

<div dir="ltr" align="left">

```text
Dicee/
├── lib/
│   └── main.dart              # نقطه ورود برنامه، Scaffold اصلی و ویجت DicePage
├── images/
│   ├── dice1.png              # تصاویر شش وجه تاس
│   ├── dice2.png
│   ├── dice3.png
│   ├── dice4.png
│   ├── dice5.png
│   └── dice6.png
├── screenshots/               # اسکرین‌شات‌ها و ویدیوی کوتاه دمو
├── android/                   # پروژه اندروید با Gradle 9.5.0 و AGP 9.3.1 و Kotlin 2.4.20
├── ios/                       # پروژه iOS
├── web/                       # فایل‌های نسخه وب
├── analysis_options.yaml      # تنظیمات Analyzer و قوانین Lint
└── pubspec.yaml               # وابستگی‌ها و معرفی فایل‌های Asset
```

</div>

### مدیریت وضعیت (State Management)

- مدیریت وضعیت با ابزار داخلی خود فلاتر یعنی `StatefulWidget` (`DicePage`) و متد `setState()` انجام می‌شود.
- کلاس `_DicePageState` دو متغیر عددی `leftDiceNumber` و `rightDiceNumber` (با مقدار اولیه `1`) نگه می‌دارد و با فراخوانی `changeDiceFace()` هر دو مقدار داخل `setState()` به‌روزرسانی می‌شوند تا ویجت‌های `Image.asset` تصویر جدید (`images/diceN.png`) را رندر کنند.

### پکیج‌ها و وابستگی‌های اصلی (`pubspec.yaml`)

- **`material_ui`** — ویجت‌ها و تم‌های Material Design (مانند `MaterialApp`، `Scaffold`، `AppBar` و `TextButton`).
- **`cupertino_icons`** — مجموعه آیکون‌های سبک iOS.
- **`dart:math`** — کتابخانه استاندارد دارت برای تولید اعداد تصادفی تاس.
- **`flutter_lints`** *(وابستگی توسعه)* — مجموعه قوانین پیشنهادی Lint برای دارت و فلاتر که در `analysis_options.yaml` فعال شده است.

## راه‌اندازی و اجرا

### پیش‌نیازها

- نصب بودن Flutter SDK (نسخه `3.47.0` یا جدیدتر؛ تست‌شده روی نسخه `3.50.0`)
- Dart SDK با نسخه `>=3.4.4 <4.0.0`
- Android Studio، Xcode یا مرورگر Chrome متناسب با پلتفرم هدف
- برای بیلد اندروید: JDK نسخه ۱۷ یا بالاتر (تست‌شده با JBR داخلی Android Studio / Java 25)

### مراحل نصب و اجرا

۱. مخزن را کلون کنید:

<div dir="ltr" align="left">

```bash
git clone https://github.com/mehrshadkhv/Dicee.git
cd Dicee
```

</div>

۲. وابستگی‌های پروژه را دریافت کنید:

<div dir="ltr" align="left">

```bash
flutter pub get
```

</div>

۳. پروژه را روی شبیه‌ساز، دستگاه متصل یا مرورگر اجرا کنید:

<div dir="ltr" align="left">

```bash
flutter run
```

</div>

> این پروژه وابستگی تولید کد (مانند `build_runner`) ندارد و بلافاصله پس از `flutter pub get` آماده اجراست.

## لایسنس

این پروژه تحت لایسنس MIT منتشر شده است. برای جزئیات بیشتر فایل [LICENSE](LICENSE) را ببینید.

</div>
