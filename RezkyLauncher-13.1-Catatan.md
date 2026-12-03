# Rezky Launcher 13.1

**Basis lengkap Hoisly, bukan demo minimal.** Modifikasi dan branding: **Rezky**. Kredit upstream Muhammadkarrel / repository karelavanza82-eng/infooo tetap dipertahankan sesuai GPL-3.0-or-later.

## Yang berubah
- Mode nyaman aktif secara default. Frosted menggantikan liquid selama mode ini aktif; tilt, wallpaper parallax dan animasi idle dekoratif Settings dihentikan. Pilihan efek asli tetap ada saat mode dimatikan. Pengaturan ada di **Setelan → Umum**.
- Home tidak direkam ke layer tambahan saat progres blur nol. Lapisan untuk overlay tetap direkam ketika diperlukan.
- Batas cache bitmap ikon 32 MiB, maksimum dua pekerjaan render ikon bersamaan, deduplikasi permintaan ikon dan koreksi retensi cache paket ikon. Ini **bukan** klaim total pemakaian RAM aplikasi.
- Prefetch App Library diperkecil; Home, folder, pencarian, galeri widget, editor tata letak, Control Center/preset/ekspansi dan Island dari basis lengkap tidak sengaja dipangkas untuk optimasi ini.
- Panel volume dalam launcher: **media, dering, notifikasi, alarm**. Buka melalui tile volume di Settings atau tombol Tune di atas slider volume CC. Perubahan diterapkan saat slider dilepas. Panel bukan pengganti panel tombol volume global Android. HiOS dapat menghubungkan dering dan notifikasi; DND tetap dihormati.
- Status akses menjelaskan perbedaan Shizuku berjalan, izin launcher dan aksesibilitas Android. Tidak ada pemberian izin otomatis atau pematian proteksi Android.
- Header Settings diperkecil dan dekorasi besar dikurangi. Nama versi biasa **13.1**, bukan nama alpha.

## Cara pasang & cek
1. Jangan hapus launcher bawaan. Simpan cadangan konfigurasi penting terlebih dulu.
2. APK memakai paket **com.rezky.hoisly**, kode versi **13100**, sertifikat debug sama dengan versi lengkap 13 sebelumnya. Ini tidak memperbarui paket v12 atau demo Mandiri karena identitasnya berbeda. Jika Android menolak update, catat pesannya; jangan langsung uninstall dan menghapus data.
3. Pilih Rezky sebagai Home jika diinginkan. Mode nyaman sudah aktif.
4. Uji Home, App Library, galeri widget, Settings, lalu CC. Bila masih patah, rekam layar yang bermasalah serta nama panelnya; tes unit tidak mengukur jank perangkat.
5. Buka Setelan → Umum untuk status Shizuku. Izin package lama yang berbeda tidak otomatis berpindah. “Setelan terbatas” adalah proteksi Android terpisah dari Shizuku.

## Batas yang masih berlaku
- **Belum diuji pada HP fisik atau emulator.** Belum ada angka FPS, frame-time, baterai, RAM runtime atau bukti bebas crash.
- Upaya optimasi tidak sama dengan jaminan kelancaran di TECNO Spark 10 4 GB / HiOS.
- Data/hotspot bergantung API, akses istimewa dan OEM. Tidak diklaim sudah pasti seamless atau sama persis video. Basis fitur konektivitas dipertahankan; masalah OEM belum terbukti selesai.
- Lockscreen kustom bukan pengganti keamanan keyguard. Android tetap menangani PIN dan biometrik; Apple Face ID dan sensor sidik jari layar tidak dapat ditambahkan lewat APK. Lockscreen kustom tetap opsional/off secara default. Jangan memakai tampilan kustom sebagai satu-satunya perlindungan.
- Keinginan semua gesture, widget bebas, kamera-return dan tampilan sama persis referensi belum dapat dinyatakan lolos pada perangkat.
- APK ini **debug/test build**, bukan rilis produksi meskipun nama versi tanpa alpha. Full Android lint belum selesai; tidak ada klaim lint bersih.

## Bukti build
- assembleDebug: berhasil.
- testDebugUnitTest: **323 tes, 0 gagal, 0 error, 0 dilewati** (308 baseline + 15 aturan regresi baru).
- apksigner: valid, skema v2; sertifikat cocok versi lengkap sebelumnya.
- Manifest APK diperiksa: VolumeMixerActivity terdaftar dan **non-exported**.
- Android minimum 12 / API31, target API37.
- Ukuran: **23.314.155 byte** (~23,3 MB).
- SHA-256 APK: `dda2232f2c1cd981dfb6268ac1d1f6f6c99c7e0d7ee700ab17b480e6a49786bc`.
- Sertifikat SHA-256: `516eb81c521342344bba6e10daa33fff3bbe3928b59d6333981abd1288c17d3e`.
- Source commit: `6a161623eefe01600341f855d634b1825cba374d`.

## Website dan lisensi
Website ditujukan untuk **unduhan APK saja**, tanpa source ZIP. Arsip corresponding source disiapkan **terpisah di workspace**, bukan diunggah ke website/Drive. Lisensi dan petunjuk build ada di arsip. Jika APK diteruskan ke orang lain, penuhi kewajiban penyediaan corresponding source GPL; jangan menghapus kredit upstream. Catatan ini bukan perubahan lisensi.
