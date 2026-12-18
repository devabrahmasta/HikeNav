# HikeNav

Aplikasi navigasi pendakian **offline-first** berbasis GNSS untuk Android (proyek akhir mata kuliah GPS). Dibangun menggunakan **Flutter** dan modul native Android (**Kotlin**), dengan algoritma pemrosesan spasial pure-Dart di paket [`packages/geo_core`](packages/geo_core).

---

## Fitur Utama

- **Status GNSS & Skyplot** (`apps/mobile/lib/features/gnss/`): memantau jumlah satelit terlihat/terpakai, konstelasi (GPS, GLONASS, Galileo, BeiDou, QZSS, dll.), rasio *carrier-to-noise* ($C/N_0$), akurasi horizontal, visualisasi skyplot polar, serta pemeriksaan kesiapan izin dan perangkat keras lokasi.
- **Peta Offline MBTiles** (`apps/mobile/lib/features/map/`): merender peta raster dari berkas `.mbtiles` lokal melalui `flutter_map` tanpa koneksi internet, lengkap dengan lingkaran akurasi fix dan indikator arah kompas. Jika paket wilayah belum diunduh, peta tetap berjalan di kanvas kosong dengan koordinat posisi tanpa mengunduh tile dari internet.
- **Unduh Paket Wilayah & Jalur Terverifikasi**: mengunduh paket peta (`.mbtiles`), data elevasi SRTM 1″ (`.hgt`), dan jalur GPX terverifikasi tim dari GitHub Releases (`catalog.json`), lengkap dengan pemeriksaan kapasitas penyimpanan dan validasi checksum **SHA-256**.
- **Katalog Gunung Lokal & Impor GPX** (`apps/mobile/lib/features/route/`, `apps/mobile/lib/features/explore/`): mengimpor berkas `.gpx` eksternal (`file_picker`), mengelompokkan multi-jalur per gunung secara lokal di SQLite, serta menggambar jalur pada peta.
- **Perekaman Jejak & Foreground Service** (`apps/mobile/lib/features/tracking/`, `TrackingService.kt`): merekam lintasan pendakian saat layar mati menggunakan Android `ForegroundService` bertipe `location`, mendukung jeda/lanjutkan, pemulihan sesi aktif, serta menampilkan banner pengingat hemat baterai non-intrusif ketika daya perangkat $\le 15\%$.
- **Deteksi Keluar Jalur Adaptif & Waypoint** (`packages/geo_core/`, `apps/mobile/lib/features/waypoint/`): menyaring fix GNSS berkualitas rendah (`FixGating`), menghitung jarak *cross-track* terhadap polyline rute pada proyeksi bidang lokal, memicu peringatan keluar jalur adaptif (banner, notifikasi, dan getaran), kompas arah ke jalur, serta penandaan titik/pos (*waypoint*).
- **Profil Elevasi SRTM & Estimasi Waktu (Tobler)** (`apps/mobile/lib/features/elevation/`): membaca data elevasi raster SRTM 1″ (`.hgt`) dengan interpolasi bilinear, menampilkan grafik profil elevasi 2D, total tanjakan/turunan, elevasi min/maks, dan estimasi waktu tempuh per segmen memakai *Tobler's Hiking Function*.
- **Ringkasan, Riwayat & Ekspor Data**: menampilkan ringkasan pasca-pendakian (jarak, durasi bergerak/total, peta jejak aktual, profil elevasi SRTM/GNSS, dan daftar waypoint), daftar riwayat lokal, ekspor rekaman ke format **CSV** dan **GPX**, serta **Mode Simulasi** di Pengaturan untuk menguji alur navigasi di dalam ruangan.

---

## Arsitektur & Pipeline Spasial

Repositori ini menggunakan **Dart Pub Workspace** (`pubspec.yaml`) dengan pemisahan ketergantungan satu arah:

```text
apps/mobile (Flutter UI + Kotlin Sensor Producer)
  ├── features/*  ──▶  core/* (SQLite, Platform Channel, Alert)
  └── core/*      ──▶  packages/geo_core (Pure Dart)
```

### 1. Native Android (Kotlin) ↔ Flutter Platform Channels

Modul native di `apps/mobile/android/app/src/main/kotlin/com/hikenav/hikenav_mobile/` bertindak sebagai produser data sensor menggunakan `LocationManager.GPS_PROVIDER` (non-fused, interval 2 detik), `GnssStatus`, `SensorManager`, `BatteryManager`, dan `TrackingService`:

- `com.hikenav/gnss_control` (*MethodChannel*): kontrol izin, status GPS, monitoring, dan siklus hidup `TrackingService`.
- `com.hikenav/gnss_fix_stream` (*EventChannel*): aliran fix GNSS mentah.
- `com.hikenav/gnss_status_stream` (*EventChannel*): status satelit (`GnssStatus`).
- `com.hikenav/compass_stream` & `com.hikenav/compass_reading_stream` (*EventChannel*): pembacaan azimuth dan akurasi magnetometer.
- `com.hikenav/battery_stream` (*EventChannel*): persentase baterai dan status pengisian daya.

### 2. Pipeline Algoritma Spasial (`packages/geo_core`)

- **L1 — Fix Quality Gating (`FixGating`)**: menolak lokasi mock dan fix dengan akurasi $> A_{\max} = 30\text{ m}$ atau loncatan kecepatan $> V_{\max} = 5\text{ m/s}$ (disertai mekanisme pemulihan setelah 5 penolakan kecepatan berturut-turut dengan akurasi valid).
- **L2 — Proyeksi Bidang Lokal (`LocalPlane`)**: proyeksi *Equirectangular* terhadap titik acuan rute untuk perhitungan metrik cepat di bidang datar lokal.
- **L3 — Deteksi Keluar Jalur Adaptif (`OffRouteDetector`, `NavigationMonitor`)**: ambang batas adaptif $T = \max(30\text{ m},\ 2 \times \text{akurasi})$, konfirmasi keluar jalur setelah $\ge 5$ fix berturut-turut dan durasi $\ge 15\text{ detik}$, serta histeresis kembali ke jalur pada $< 0{,}7 \cdot T$ selama 3 fix berturut-turut.
- **L4 — Elevasi & ETA (`SrtmElevationRaster`, `ElevationProfileBuilder`, `ToblerEta`)**: interpolasi bilinear raster SRTM 1″ (`.hgt`) dan perhitungan kecepatan berjalan menggunakan fungsi Tobler:

$$W = 6 \cdot e^{-3{,}5 \cdot |S + 0{,}05|}\ \text{km/jam}$$

---

## Struktur Direktori

```text
Naik-/
├── apps/
│   └── mobile/                  # Aplikasi Flutter Android & modul native Kotlin
│       ├── android/             # Konfigurasi Gradle, AndroidManifest, Kotlin channels & service
│       ├── assets/photos/       # Aset foto gunung (Wikimedia Commons) + ATTRIBUTION.md
│       ├── lib/
│       │   ├── core/            # Database SQLite, notifikasi, platform channel, simulasi, tema
│       │   └── features/        # Fitur: elevation, explore, gnss, map, navigation, onboarding, route, settings, shell, tracking, waypoint
│       └── test/                # Widget & unit test Flutter
├── packages/
│   └── geo_core/                # Paket pure-Dart (tanpa dependensi Flutter/Android/SQLite)
│       ├── lib/src/             # gating, projection, cross_track, elevation, eta, gpx, log, waypoint, simulation
│       └── test/                # Unit test algoritma & replay log CSV
├── tools/
│   └── data_prep/               # Panduan pemotongan MBTiles, unduh SRTM .hgt, & skrip generator catalog.json
├── data/
│   ├── logs/                    # Contoh log CSV GNSS untuk pengujian replay
│   └── routes/                  # Contoh rute referensi GPX (Gunung Merbabu & rute sintetis)
├── assets/
│   └── photos/                  # Foto referensi gunung & atribusi
├── docs/                        # PRD, alur UX, dan spesifikasi desain visual
└── pubspec.yaml                 # Root Dart Pub Workspace manifest
```

---

## Unduh Aplikasi & Data Contoh

### Rilis APK

Berkas APK Android (`minSdk` 29 / Android 10 ke atas) tersedia di halaman [Releases](https://github.com/devabrahmasta/Naik-/releases).

### Contoh Jalur GPX (Gunung Merbabu)

Unduh berkas `.gpx` berikut langsung di ponsel, lalu buka aplikasi HikeNav dan pilih **Impor GPX** (atau gunakan menu **Cari jalur pendakian** di Beranda untuk mengunduh jalur terverifikasi beserta paket peta & elevasi secara otomatis):

| Jalur | Panjang | Unduh |
|---|---|---|
| Merbabu via Selo | ±5,3 km | [merbabu-selo.gpx](https://github.com/devabrahmasta/Naik-/releases/download/data-merbabu-v1/merbabu-selo.gpx) |
| Merbabu via Suwanting | ±5,6 km | [merbabu-suwanting.gpx](https://github.com/devabrahmasta/Naik-/releases/download/data-merbabu-v1/merbabu-suwanting.gpx) |

### Peta & Elevasi Offline

Daftar paket peta dasar (`.mbtiles`), data elevasi SRTM (`.hgt`), dan jalur terverifikasi didistribusikan melalui rilis `data-merbabu-v1` lewat berkas statis [`catalog.json`](tools/data_prep/catalog.json). Panduan pembuatan ulang paket peta/SRTM di laptop dan verifikasi hash SHA-256 tersedia di [`tools/data_prep/README.md`](tools/data_prep/README.md).

---

## Pengembangan, Pengujian & Build

### Prasyarat

- **Dart SDK** `^3.13.5`
- **Flutter SDK** `3.x` (diuji dengan Flutter 3.47.7 channel stable)
- **Android SDK** (`minSdk` 29) dan **Java 17** untuk kompilasi Android

### Menjalankan Analisis & Pengujian

Dari direktori root repositori:

```bash
# 1. Pasang dependensi workspace
flutter pub get

# 2. Analisis statis (linter)
dart analyze packages/geo_core
flutter analyze apps/mobile

# 3. Jalankan unit test algoritma spasial & replay CSV
dart test packages/geo_core

# 4. Jalankan unit & widget test Flutter
flutter test apps/mobile
```

### Menjalankan & Membangun APK Android

Dari direktori `apps/mobile`:

```bash
# Jalankan di perangkat/emulator Android terhubung
flutter run

# Bangun APK rilis
flutter build apk --release
```

Hasil build APK akan berada di `apps/mobile/build/app/outputs/flutter-apk/app-release.apk`.

---

## Tim Pengembang

Proyek ini dikembangkan sebagai proyek akhir mata kuliah GPS oleh:

- **Deva Brahmasta**
- **Lintang**
- **Ariz**

## Lisensi & Atribusi Data

- **Data Peta & Jalur**: diturunkan dari OpenStreetMap, © OpenStreetMap contributors ([ODbL](https://opendatacommons.org/licenses/odbl/)).
- **Data Elevasi**: SRTM 1″ (*Shuttle Radar Topography Mission*, NASA / USGS) melalui AWS Terrain Tiles.
- **Foto Gunung**: Wikimedia Commons berlisensi CC BY-SA 4.0 (rincian fotografer tercantum di [`assets/photos/ATTRIBUTION.md`](assets/photos/ATTRIBUTION.md)).
