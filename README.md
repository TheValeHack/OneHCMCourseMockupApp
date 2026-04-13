# OneHCM Course Flutter

Aplikasi mobile Flutter yang menampilkan platform OneHCMCourse melalui WebView.

## Prasyarat

- Flutter SDK ≥ 3.0.0
- Android Studio / Xcode
- Server OneHCMCourse berjalan di port 3000

## Cara Menjalankan

### 1. Install dependencies
```bash
flutter pub get
```

### 2. Jalankan server OneHCMCourse terlebih dahulu
```bash
cd ../OneHCMCourse
npm run dev
```

### 3. Jalankan aplikasi Flutter
```bash
flutter run
```

## Konfigurasi URL

URL target WebView dikonfigurasi di `lib/main.dart`:

```dart
static const String _baseUrl = 'http://10.0.2.2:3000';
```

| Skenario | URL |
|---|---|
| Android Emulator | `http://10.0.2.2:3000` (default) |
| iOS Simulator | `http://localhost:3000` |
| Device Fisik | `http://<IP_KOMPUTER>:3000` |

> **Catatan:** Untuk device fisik, ganti `10.0.2.2` dengan IP lokal komputer Anda (contoh: `192.168.1.10`).

## Fitur

- 🌐 WebView fullscreen OneHCMCourse
- ⬅️ Navigasi back/forward/home/refresh
- 📶 Deteksi koneksi offline
- ❌ Halaman error jika server tidak dapat dijangkau
- 📊 Progress bar loading
- 🔄 Dukungan gestur back Android
