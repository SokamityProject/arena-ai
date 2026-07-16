# WebView APK

Aplikasi Android WebView sederhana yang di-build otomatis lewat **GitHub Actions** — tidak perlu Android Studio.

## Cara pakai

1. **Ganti URL** di `app/src/main/java/com/example/webviewapp/MainActivity.java`:
   ```java
   private static final String START_URL = "https://www.example.com";
   ```
2. **Ganti nama aplikasi** di `app/src/main/res/values/strings.xml` (opsional).
3. **Ganti applicationId** di `app/build.gradle` (opsional, misal `com.namakamu.app`).
4. Push ke GitHub → build jalan otomatis.

## Mengambil APK hasil build

- Buka tab **Actions** di repo GitHub → pilih run terakhir → download artifact **app-release**.
- Atau push tag (misal `git tag v1.0 && git push --tags`) → APK otomatis muncul di halaman **Releases**.

## Catatan

- APK di-sign dengan debug key sehingga bisa langsung di-install (aktifkan "Install unknown apps" di HP).
- Untuk rilis ke Play Store, perlu keystore sendiri (bisa disimpan sebagai GitHub Secrets).
- minSdk 26 (Android 8.0+), targetSdk 34.

## Fitur

- WebView full screen dengan JavaScript & DOM storage aktif
- Pull-to-refresh (tarik ke bawah untuk reload)
- Tombol back menavigasi mundur history web
- State tersimpan saat rotasi layar
