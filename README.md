<div align="center">

# BlackWhat for Android (Rust-Powered WhatsApp Lite)

**Klien WhatsApp Versi Lite yang Ditulis Ulang dengan Engine Native Rust & Antarmuka Liquid Glass**

[![License](https://img.shields.io/badge/License-Apache_2.0-21C063?style=for-the-badge)](LICENSE)
[![Security](https://img.shields.io/badge/Security-E2EE_%26_SHA--256_Verified-0F5132?style=for-the-badge)](SECURITY.md)
[![Platform](https://img.shields.io/badge/Platform-Android_7.0%2B-21C063?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ClayAnonim/BlackWhatIos/releases/latest)
[![Architecture](https://img.shields.io/badge/ABI-arm64--v8a_%7C_armeabi--v7a-141B20?style=for-the-badge)](https://github.com/ClayAnonim/BlackWhatIos/releases)
[![Core](https://img.shields.io/badge/Core-Native_Rust_Lite-0F5132?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/ClayAnonim/BlackWhatIos/releases)

> **Tentang Proyek:** **BlackWhat** adalah klien WhatsApp versi **Lite** yang saya tulis ulang menggunakan core native **Rust** (`whatsapp-rust`) agar jauh lebih ringan, hemat RAM/baterai, dan responsif di Android (mendukung **64-bit `arm64-v8a`** dan **32-bit `armeabi-v7a`**), tanpa bloatware serta tetap E2EE langsung tanpa VPS perantara.  
> Repositori ini merupakan **kanal distribusi rilis resmi (APK-only)**. Kode sumber inti dan *signing keystore* dikelola terisolasi di repositori build privat demi menjaga keamanan protokol dan keaslian tanda tangan APK.

</div>

---

## Unduh Aplikasi (APK Resmi)

| Saluran | Deskripsi | Tautan |
| :--- | :--- | :--- |
| **Stabil** | Rilis utama versi Lite yang sudah teruji penuh untuk pemakaian harian | [Unduh Rilis Stabil Terbaru](https://github.com/ClayAnonim/BlackWhatIos/releases/latest) |
| **Beta** | Pratinjau fitur & penyempurnaan *Liquid Glass* terbaru sebelum rilis Stabil | [Lihat Rilis Beta](https://github.com/ClayAnonim/BlackWhatIos/releases/tag/beta-latest) |

- Mendukung perangkat **ARM64 (64-bit)** dan **ARMv7 (32-bit)** dalam satu APK ringan tanpa *bloatware*.
- Pembaruan otomatis (**BlackWhat Update**) memverifikasi versi serta *fingerprint* SHA-256 sertifikat rilis langsung dari native `.so` sebelum menginstal.

---

## Cara Kerja Arsitektur (WhatsApp Lite in Rust)

BlackWhat memindahkan mesin protokol berat ke kode native **Rust** yang dikompilasi ke pustaka `.so`, berpadu langsung dengan antarmuka **Jetpack Compose Liquid Glass** tanpa server perantara (VPS/proxy):

```mermaid
flowchart LR
    UI["Antarmuka Jetpack Compose<br/>(Liquid Glass Lite 60/120 FPS)"] -->|"Zero-Copy JNI Bridge"| CORE["Native Core (.so)<br/>Rust Protocol + VoIP + Update Guard"]
    CORE -->|"Enkripsi Noise & Signal E2EE"| NET["Koneksi Langsung<br/>Tanpa VPS / Server Pihak Ketiga"]
    CORE -->|"Penyimpanan Hemat RAM"| DB["Database & Cache Lokal<br/>Terisolasi di Perangkat"]
```

1. **Ringan & Hemat Sumber Daya (Lite Core):** Tanpa proses latar belakang berat atau modul iklan/telemetri; tetap lancar pada perangkat kelas menengah maupun HP 32-bit lama.
2. **Lapisan UI Native (Jetpack Compose + Liquid Glass):** Seluruh navigasi, animasi *spring*, *progressive top blur*, dan ruang chat berjalan mulus 60/120 FPS.
3. **Engine Native Rust (`arm64-v8a` & `armeabi-v7a`):** Menangani enkripsi *end-to-end*, sesi, sinkronisasi pesan/media, serta panggilan suara/video VoIP secara langsung.
4. **Update APK Terverifikasi:** Engine pembaruan di dalam `.so` mengecek rilis resmi dan mencocokkan tanda tangan kriptografis APK sebelum memicu pemasangan Android.

---

## Keamanan & Integritas Rilis

Detail lengkap kebijakan keamanan & cara lapor kerentanan tersedia di **[SECURITY.md](SECURITY.md)**.

| Lapisan Perlindungan | Penjelasan Teknis |
| :--- | :--- |
| **Enkripsi End-to-End (E2EE)** | Kunci sesi dan kriptografi Noise/Signal dieksekusi langsung secara lokal di perangkat oleh core native Rust—tidak pernah dikirim ke server perantara. |
| **Zero Relay / Tanpa VPS** | Tidak ada server backend tambahan milik developer yang membaca, menampung, atau meneruskan isi pesan dan kontak Anda. |
| **Proteksi Tanda Tangan APK (Anti-Tamper)** | Setiap rilis di-build terisolasi dengan verifikasi *fingerprint* sertifikat **SHA-256** ganda (di CI & di dalam modul update native `.so`). Android serta *BlackWhat Update* akan menolak APK palsu yang tanda tangannya berbeda. |
| **Update Vault di Dalam `.so`** | Logika pengecekan rilis dan verifikasi integritas diikat langsung pada library native `.so`, bukan sekadar konfigurasi terbuka di lapisan Kotlin. |
| **Isolasi Kunci Rilis** | Keystore produksi tidak pernah disimpan di repositori publik, tidak pernah disertakan dalam rilis, dan dihapus otomatis setelah penandatanganan biner selesai. |

---

## Tampilan Inti Aplikasi

Berikut pratinjau komponen antarmuka asli **BlackWhat** *(Mode Gelap Liquid Glass, aksen `#21C063`)*:

### 1. Home & Floating Liquid Glass Tab Bar + Ruang Chat (Chat Room)

<div align="center">
  <img src="assets/ui-home-tabbar.svg" width="340" alt="BlackWhat Home Tab Bar Liquid Glass"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/ui-chat-room.svg" width="340" alt="BlackWhat Chat Room Liquid Glass"/>
</div>

<details>
<summary><b>Rincian Elemen Tampilan Home & Chat Room</b></summary>

- **Floating Liquid Glass Tab Bar (Home):** Memuat 4 tab utama — **Chats**, **Updates**, **Communities**, dan **Calls** — dalam kapsul kaca mengambang dengan indikator aktif hijau zamrud (`#21C063`) dan lencana jumlah belum dibaca.
- **Top Bar Dinamis Home:** Tombol cepat kaca terpisah untuk **Search**, **Camera**, **New Chat (`+`)**, dan **Menu (`...`)**, disertai chip penyaring (*All*, *Unread*, *Favorites*, *Groups*).
- **Header Ruang Chat (Liquid Glass Chrome):** Tombol kembali kaca mengambang dengan penghitung chat belum dibaca (`< 3`), kapsul info kontak/status **online • E2EE**, grup tombol panggilan terpadu (**Video Call | Voice Call**), serta tombol opsi.
- **Area Pesan & Composer Mengambang:** Mendukung kutipan balasan (*reply quote*), pesan suara (*voice note*) dengan bilah gelombang interaktif, status centang baca real-time, serta kolom ketik kaca mengambang lengkap dengan lampiran, emoji, kamera, dan rekam suara cepat.

</details>

---

### 2. Layar Selamat Datang (`Welcome to BlackWhat`) & Dialog `BlackWhat Update`

<div align="center">
  <img src="assets/ui-welcome-update.svg" width="700" alt="BlackWhat Welcome and Update Dialog"/>
</div>

- **Welcome Screen:** Menampilkan judul **Welcome to BlackWhat**, pemilih bahasa cepat, serta tombol lanjut sebelum menautkan nomor telepon.
- **BlackWhat Update Sheet:** Muncul otomatis saat tersedia rilis resmi yang cocok tanda tangannya, dilengkapi kapsul versi, ukuran file, badge saluran berwarna (**Stabil** hijau / **Beta** kuning keemasan), tab kategori perubahan (*What's New*, *UI Fixes*, *Bug Fixes*), dan progres unduhan terverifikasi.

---

## Lisensi & Penafian

- **Lisensi Repositori:** Diterbitkan di bawah [Apache License 2.0](LICENSE). Dokumentasi dan aset repositori publik ini mengikuti ketentuan lisensi tersebut, sedangkan kode sumber inti serta kunci penandatanganan rilis dikelola secara privat untuk menjaga keamanan build resmi.
- **Penafian (*Disclaimer*):** **BlackWhat** adalah proyek klien alternatif mandiri versi Lite berbasis **Rust** dan **tidak berafiliasi, disponsori, atau didukung** oleh WhatsApp LLC maupun Meta Platforms, Inc.
