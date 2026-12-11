# Android Dex — Phase 1

## Isi Phase 1
- Android application shell (Java + WebView)
- Cinematic Android Dex intro
- Futuristic responsive desktop landing screen
- Basic taskbar and placeholder launch cards
- GitHub Actions workflow to compile a debug APK

## Persiapan di Termux
Install Git:
```bash
pkg update && pkg upgrade -y
pkg install git -y
```

## Build APK
Build dilakukan melalui GitHub Actions agar tidak perlu memasang Android SDK penuh di HP.

1. Buat repository GitHub baru bernama `AndroidDex`.
2. Ekstrak ZIP project ini.
3. Dari folder `AndroidDex-Phase1`, jalankan:
```bash
git init
git add .
git commit -m "Android Dex Phase 1"
git branch -M main
git remote add origin https://github.com/USERNAME/AndroidDex.git
git push -u origin main
```
Ganti `USERNAME` dengan username GitHub milikmu.
4. Buka repository GitHub → tab Actions.
5. Pilih workflow `Build Android Dex APK` → Run workflow jika belum berjalan otomatis.
6. Setelah selesai, buka hasil workflow → Artifacts → unduh `AndroidDex-debug-apk`.
7. Ekstrak artifact dan install `app-debug.apk` di HP.

## Catatan
- Ini debug APK untuk pengujian, belum APK release bertanda tangan.
- Phase 1 belum mengirim tampilan HP ke monitor/laptop.
- Koneksi Wi-Fi dan USB, Windows receiver, serta kontrol input akan dibuat pada fase berikutnya.
- Jangan mengaktifkan USB debugging untuk komputer yang tidak dipercaya.
