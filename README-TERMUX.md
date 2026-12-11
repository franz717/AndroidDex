# Android Dex — Phase 2 Upgrade

## Fitur yang tersedia
- Cinematic intro dengan background hitam dan tulisan putih.
- Mode Dark dan Light, termasuk warna system bar Android; pilihan disimpan otomatis.
- Desktop responsive dengan taskbar, Start Menu, pencarian aplikasi, dan jam/tanggal.
- File Manager: membuka pemilih dokumen Android, memilih beberapa file, serta melihat pratinjau gambar dan file teks.
- Notes: menyimpan catatan otomatis di penyimpanan lokal aplikasi.
- Calculator: operasi dasar dan tanda kurung.
- Settings: ganti tema dan putar ulang cinematic intro.
- Connect: pemeriksaan status online/offline dan keterangan status fitur koneksi.
- GitHub Actions untuk membuat debug APK.

## Build APK dari Termux melalui GitHub Actions
Build Android SDK dilakukan di GitHub Actions, jadi Android SDK penuh tidak perlu dipasang di HP.

1. Ekstrak folder project.
2. Masuk ke folder `AndroidDex-Phase1` di Termux.
3. Jalankan:

```bash
git status
git add .
git commit -m "Android Dex Phase 2 upgrade"
git push
```

4. Buka `https://github.com/USERNAME/AndroidDex/actions`.
5. Pilih workflow **Build Android Dex APK**. Workflow berjalan otomatis setelah push ke branch `main`.
6. Buka run terbaru yang berstatus hijau, lalu unduh artifact **AndroidDex-debug-apk**.
7. Ekstrak artifact dan pasang `app-debug.apk` di Android.

## Catatan kemampuan
- File Manager hanya membaca file yang dipilih sendiri melalui pemilih dokumen Android. File tidak diunggah ke server.
- Notes disimpan lokal di WebView menggunakan localStorage. Menghapus data aplikasi dapat menghapus catatan.
- Connect saat ini memeriksa status jaringan perangkat. Wireless screen mirroring, aplikasi Windows receiver, dan jalur USB data belum diimplementasikan pada build ini.
- Build yang dihasilkan workflow adalah debug APK untuk pengujian, belum release APK bertanda tangan.
