# Kasir & Pembukuan Laundry (Capacitor + GitHub Actions APK)

Struktur proyek ini sudah siap dikompilasi otomatis menjadi file `.apk` Android lewat GitHub Actions tanpa memerlukan laptop:

1. Buat repositori baru di GitHub (misalnya `kasir-laundry-apk`).
2. Ekstrak file ZIP ini, lalu unggah seluruh isinya (`package.json`, `capacitor.config.json`, folder `www/`, dan folder `.github/`) ke repositori tersebut.
3. Buka tab **Actions** pada repositori GitHub di browser HP, pilih workflow **Build Android APK**, dan tunggu hingga centang hijau (sekitar 3–5 menit).
4. Unduh file `kasir-laundry-debug-apk` di bagian **Artifacts**, ekstrak file `.zip`-nya, lalu pasang `app-debug.apk` di HP Android.
