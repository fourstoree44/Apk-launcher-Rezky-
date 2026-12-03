# Rezky Launcher 1.2

Basis tetap Hoisly (GPL-3.0-or-later). Developer edisi ini: **Rezky**. Kredit upstream tetap ada di
Tentang → Open source dan di LICENSE / header sumber (wajib GPL, jangan dihapus).

## Baru di 1.2
- **Shizuku & "Setelan terbatas"**: Setelan → Umum → kartu Shizuku punya tombol
  *Perbaiki Setelan terbatas dan beri semua izin*. Dengan Shizuku berjalan dan diizinkan, tombol ini
  menjalankan `appops set <paket> ACCESS_RESTRICTED_SETTINGS allow`, lalu memberi WRITE_SECURE_SETTINGS,
  izin runtime, DND, akses notifikasi (Control Center + Island) dan mengaktifkan layanan aksesibilitas
  Control Center + Island, tanpa membuka Setelan Android.
- **Perbaiki otomatis lewat Shizuku** (opsional, mati default): saat launcher dibuka dan izin tercabut,
  diberikan lagi diam-diam.
- Tanpa Shizuku: tombol ke Info aplikasi (menu ⋮ → Izinkan setelan terbatas) dan buka/pasang Shizuku.
- **Dynamic Island lebih tahan banting**: pemilihan kamera dari semua cutout (punch-hole tengah/pojok,
  waterdrop, notch, dual kamera), fallback ke cutout display bila insets kosong, fallback ke tengah
  status bar untuk HP tanpa cutout, kalibrasi manual baru **Geser horizontal** (±80 dp), rentang
  **Vertical offset** diperlebar (-24..48 dp).
- **Anti patah-patah**: `BackdropSampler` (status bar) tidak lagi menyalin screenshot layar penuh ke
  bitmap software; hanya strip status bar yang disalin, dan sampling dibatasi tiap 1,2 detik
  (sebelumnya 0,4 detik). Build rilis memakai R8 (lebih cepat dari debug).
- Versi **1.2** (versionCode 13200). Paket tetap `com.rezky.hoisly`.
- Workflow GitHub `release.yml` ditulis ulang: tidak lagi memaksa sidik jari kunci upstream; memakai
  secrets `HOISLY_KEYSTORE_*` bila ada, jika tidak memakai `signing/rezky-release.p12`.

## Belum teruji
Dikerjakan tanpa Android SDK/Gradle/perangkat. Belum dikompilasi dan belum diuji di HP. Cek hasil job
**CI** (build + 325 tes + lint) di GitHub sebelum memakai APK.
