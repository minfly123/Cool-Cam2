# Cool Cam 2.1 (com.piizx.coolcam)

## Cara membuat APK
1. Install Android Studio (versi terbaru).
2. File > Open > pilih folder ini (CoolCam). Tunggu Gradle sync selesai (butuh internet).
3. Colok HP (USB debugging aktif) lalu tekan Run, atau
   Build > Build Bundle(s) / APK(s) > Build APK(s).
   File APK ada di app/build/outputs/apk/debug/app-debug.apk
4. Kalau ada error saat sync/build, salin pesan errornya dan kirim ke Claude.

## Sudah ada
- Foto (JPEG, kualitas, flash, timer, grid, tap fokus, pinch zoom, kamera depan/belakang)
- Live Photo (Motion Photo XMP + MicroVideo, disimpan ke Pictures/CoolCam)
- Video (resolusi SD/HD/FHD/4K, fps 24/30/60, stabilisasi, lampu) di Movies/CoolCam
- Tombol "!" di bar atas video -> halaman info developer + pemberitahuan
- Tombol Vlog + pengaturan posisi kamera depan (UI & pengaturan saja)
- Logo adaptive icon (res/drawable/ic_launcher_foreground.xml), versi SVG: coolcam_logo.svg

## Belum ada
- Perekaman dual kamera (Vlog) yang benar-benar menggabungkan 2 kamera
- Pre-roll Live Photo (klip sebelum shutter), RAW, HDR+, LUT, dll.
