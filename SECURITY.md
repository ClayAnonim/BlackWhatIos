# Security Policy — BlackWhat for Android

## Model Keamanan Utama

**BlackWhat** dibangun dengan pendekatan *zero-intermediary* (tanpa server proxy/VPS developer):

1. **Enkripsi End-to-End (E2EE) Lokal di Perangkat**  
   Seluruh kriptografi sesi dan pesan (Noise/Signal protocol) dijalankan langsung oleh engine native **Rust** (`libPikiProjeckRust.so`) di perangkat pengguna. Kunci privat tidak pernah meninggalkan perangkat.
2. **Distribusi APK Resmi & Anti-Tamper**  
   - Paket APK hanya diterbitkan resmi melalui halaman **Releases** repositori `ClayAnonim/BlackWhatIos`.
   - Sistem pembaruan **BlackWhat Update** di dalam `.so` memverifikasi *fingerprint* sertifikat **SHA-256** sebelum menginstal pembaruan agar APK palsu atau modifikasi pihak ketiga selalu ditolak Android & engine update.
3. **Isolasi Source Code & Keystore**  
   Kunci penandatanganan rilis (*production keystore*) dan alur build privat dikelola terisolasi dari repositori distribusi publik ini.

## Verifikasi Keaslian APK

Sebelum memasang APK yang diunduh secara manual:
- Pastikan tautan berasal langsung dari `https://github.com/ClayAnonim/BlackWhatIos/releases`.
- Cocokkan nilai **`SigningSha256`** yang tertera pada catatan rilis resmi dengan sertifikat penandatangan APK melalui `apksigner verify --print-certs`.

## Melaporkan Celah Keamanan

Jika Anda menemukan potensi kerentanan keamanan pada biner atau mekanisme rilis BlackWhat:
- **Jangan** mempublikasikan detail eksploitasi di *Issues* publik.
- Gunakan fitur **Private Vulnerability Reporting** pada tab **Security → Advisories → Report a vulnerability** di repositori ini.
- Sertakan versi aplikasi (`VersionName` / `VersionCode`), arsitektur perangkat (`arm64-v8a` / `armeabi-v7a`), dan langkah reproduksi singkat agar tim dapat meninjau serta merilis perbaikan secepatnya.
