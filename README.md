# Live Camera — Android Studio starter project

Aplikasi kamera Android bergaya minimalis seperti kamera iPhone, memakai CameraX.

## Fitur
- Preview kamera belakang/depan dan tombol tukar kamera
- Ambil foto JPEG ke Galeri
- Tombol LIVE ON/OFF
- Saat LIVE ON, aplikasi menyimpan klip MP4 sekitar 3 detik **setelah** foto diambil

## Catatan penting tentang Live Photo
Ini adalah prototipe Live Photo sederhana: foto dan klip video disimpan sebagai dua file terpisah. Klip dimulai setelah foto, bukan buffer beberapa detik sebelum shutter seperti implementasi Apple Live Photos. Untuk pengalaman Live Photo penuh, perlu proses buffering video sebelum shutter dan penggabungan/penautan aset.

## Cara membuka
1. Ekstrak ZIP.
2. Buka folder `iPhoneStyleLiveCamera` melalui Android Studio.
3. Tunggu Gradle Sync selesai.
4. Jalankan pada HP Android (USB debugging) atau emulator yang memiliki kamera.
5. Izinkan akses kamera saat diminta.

Build memakai Android Gradle Plugin 8.7.3, Kotlin 2.0.21, CameraX 1.4.2, compileSdk 35.

## Build APK tanpa laptop (GitHub Actions)
1. Buat repository GitHub baru bernama `LiveCamera`.
2. Ekstrak ZIP ini di HP, lalu unggah **isi folder proyek** ke repository (bukan file ZIP-nya).
3. Pastikan folder `.github/workflows/android-build.yml` ikut terunggah.
4. Buka tab Actions pada repository. Jalankan workflow `Build Live Camera APK` jika belum berjalan otomatis.
5. Setelah selesai, buka hasil run workflow dan unduh artifact `LiveCamera-debug-apk`. Ekstrak ZIP artifact untuk mendapatkan `app-debug.apk`.

## Liquid Glass UI update
The camera screen now uses translucent rounded glass-style panels, thin white highlights,
floating controls, and a double-ring shutter button inspired by the iPhone camera aesthetic.
The visual effect is a lightweight Android glassmorphism treatment; true system-level
background blur varies by Android version and device.

## Cinematic and dramatic color looks
- NATURAL: no added color grade
- CINEMATIC: stronger contrast and slightly reduced saturation
- WARM: warm amber highlights and deeper, cooler shadows
- COOL: cooler blue tone with a dramatic contrast feel

The selected grade is applied to saved still photos and previewed as a subtle tint in the live view.
The short Live Photo companion video remains a standard CameraX clip and is not color-graded in this starter version.
