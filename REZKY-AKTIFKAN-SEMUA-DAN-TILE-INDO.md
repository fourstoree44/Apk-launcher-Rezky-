# Patch: "Aktifkan semua" otomatis ke Shizuku + tile khas Rezky (bahasa Indonesia)

## Tombol "Aktifkan semua" (Control Center > Setup)
Alur sekali ketuk:
1. Shizuku sudah diizinkan -> langsung grant semua: Setelan Terbatas (ACCESS_RESTRICTED_SETTINGS), Aksesibilitas
   (shade + Island), Akses Notifikasi, Ubah setelan sistem, Jangan Ganggu, Lokasi/Bluetooth, WRITE_SECURE_SETTINGS,
   overlay, jalan di latar belakang dan whitelist hemat baterai.
2. Shizuku jalan tapi belum diizinkan -> munculkan dialog izin Shizuku, lalu lanjut otomatis.
3. Shizuku belum jalan -> buka aplikasi Shizuku. Begitu user Start dan balik (atau binder Shizuku masuk), dialog izin
   muncul dan semua izin diaktifkan otomatis.
4. Shizuku belum terpasang -> buka halaman unduh, sambil jalan langkah manual. Langkah manual sekarang juga
   membuka Info aplikasi dulu untuk "Izinkan setelan terbatas" sebelum Aksesibilitas / Akses Notifikasi.
Item "Secure settings" dan "Shizuku" di layar yang sama juga ikut bisa diketuk.

## Tile baru (Edit tiles > tersedia), semua berbahasa Indonesia
| Tile | Fungsi |
|------|--------|
| Jadwal sholat (`sholat`) | Sholat berikutnya + jam, dihitung offline (Kemenag: Subuh 20, Isya 18, Ashar Syafi'i, ihtiyath 2 menit). Pakai lokasi terakhir, default Jakarta. Ketuk = semua waktu hari ini. |
| RAM (`ram`) | Label % RAM terpakai. Ketuk = bersihkan proses latar belakang (Shizuku), tampil berapa MB lega. |
| Kecepatan internet (`netspeed`) | Kecepatan unduh+unggah saat ini. Ketuk = ukur ulang. |
| Animasi cepat (`animasi`) | Semua animasi sistem 0,5x, ketuk lagi balik 1x. |
| Tampilkan sentuhan (`sentuhan`) | Titik sentuhan di layar (cocok buat rekam layar). |
| Debug nirkabel (`adbwifi`) | Toggle debugging nirkabel (buat nyalain Shizuku tanpa kabel). |
| Kunci layar (`kunci`) | Kunci layar lewat aksesibilitas. |
| Menu daya (`daya`) | Buka menu power. |

File baru: `controlcenter/TilesIndo.kt`, `controlcenter/PrayerTimes.kt`, `test/.../PrayerTimesTest.kt`.
File diubah: `ControlCenterSetupActivity.kt`, `AutoSetup.kt`, `TileLayout.kt`, `TilesExtra.kt`.

## v1.4: Island dan panel
- **Dynamic Island** sekarang ditaruh tepat di bawah lubang kamera (seperti iPhone yang island-nya di bawah lensa),
  bisa digeser lewat slider "Top offset" (jangkauan -24..80 dp) dan "X offset". Posisi kamera yang dilaporkan ROM
  jauh dari tengah layar (>10% lebar) diabaikan, island dipusatkan di layar (kasus Tecno yang island-nya nyasar ke kanan).
- **Control Center** sekarang bisa dibuka dengan **tarik turun dari status bar** (portrait, saat HP tidak terkunci),
  menggantikan panel bawaan HP. Kode lama hanya punya strip ketuk, jadi tarik turun selalu membuka panel bawaan.
  Bisa dimatikan di Pengaturan Control Center ("Tarik turun dari status bar"). Di layar kunci panel bawaan tetap dipakai.
- Versi 1.4.

## v1.5: fitur dari IOS27Launcher v11 (ditulis ulang untuk Compose, bukan copy-paste)
- **Island lebih sempit:** lebar default 118 dp (dulu 164), jangkauan 90..220 dp. Duduk di bawah lubang kamera.
- **Kartu Hotspot:** pengumuman 4 detik saat hotspot nyala/mati, lalu kapsul kecil dengan timer selama hotspot nyala.
- **Kartu Jam + Baterai:** ketuk kapsul kosong (Always show) untuk lihat jam dan persen baterai 4 detik.
- **Sembunyi di game/landscape:** `IslandGameGuard`, app kategori GAME atau layar landscape menyembunyikan island.
- **Geser gaya iOS:** geser turun dari kanan status bar membuka Control Center penuh, dari kiri/tengah membuka notifikasi.
- **Panel bawaan HP ditutup otomatis** kalau sempat terbuka (gestur dua jari dll), lalu panel Rezky dibuka. Tidak aktif di layar kunci.
- Edit mode tile (tahan-geser, "−", tile lebar) dan slider vertikal sudah ada di Rezky, jadi tidak diduplikasi.
- Tile Hotspot sekarang langsung nyala/mati.
Tes baru: IslandHotspotClockTest, IslandBelowCameraTest, PrayerTimesTest.

## v1.6
- **Island nyasar ke kanan: akar masalah ketemu dan diperbaiki.** Jendela island selebar layar, tapi isinya di-align `TopEnd`
  (sisa patch titik oranye). Sekarang `TopCenter`, jadi kapsul di tengah kamera dan jendela sentuhnya pas di bawahnya (bisa diklik).
- **Tarik turun status bar:** flag jendela disamakan dengan strip yang terbukti jalan (NOT_TOUCH_MODAL, gravity TOP|START, x=0,y=0).
- **Warna merek Rezky (langkah awal rombak tampilan):** aksen cyan -> ember (#FF7A45), saklar hijau -> amber (#FFB02E),
  kaca navy -> wine-ink, ubin biru pengaturan dan Control Center -> ember.
- Kredit Hoisly (GPL-3.0-or-later) tetap ada di Tentang dan Lisensi. Jangan dihapus.
