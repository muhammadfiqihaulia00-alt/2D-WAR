# 2D WAR for Android

Game fighting 2D berbasis HTML5 yang dibungkus dalam Android WebView. Build APK debug dijalankan otomatis melalui GitHub Actions.

## Build

Buka tab **Actions** → **Build 2D WAR APK**. Setelah workflow selesai, unduh artifact **2D-WAR-debug-apk**.

HTML game disimpan dalam `game/parts/` dan digabungkan menjadi `app/src/main/assets/index.html` saat proses build.
