# Viro — Panduan Build dan Upload GitHub

## Upload source code ke GitHub
1. Login ke GitHub dan buat repository baru bernama `Viro` (pilih **Private** jika source belum ingin dipublikasikan).
2. Ekstrak ZIP proyek Viro di komputer. Pastikan isi folder proyek (misalnya `package.json`, `android/`, `public/`, dan `.github/`) berada di root repository, bukan tersarang dalam folder ZIP tambahan.
3. Di folder proyek, buka Terminal/PowerShell lalu jalankan:

   ```bash
   git init
   git add .
   git commit -m "Rebrand app to Viro"
   git branch -M main
   git remote add origin https://github.com/USERNAME/Viro.git
   git push -u origin main
   ```

   Ganti `USERNAME` dengan username GitHub milikmu.

## Build APK melalui GitHub Actions
1. Buka repository `Viro` di GitHub.
2. Masuk tab **Actions** dan pilih workflow **Build Viro APK (Android) and iOS**.
3. Tekan **Run workflow** lalu pilih branch `main`.
4. Tunggu job **build-android** selesai dengan status hijau.
5. Buka hasil workflow, cari bagian **Artifacts**, lalu unduh `Viro-Android-Debug-APK` untuk pemasangan uji coba (sudah ditandatangani debug otomatis).
6. Untuk APK release, unduh `Viro-Android-Release-APK`. Tanpa keystore pribadi, APK release ini unsigned dan belum cocok dipasang langsung.

## Catatan penting
- Agar APK release bisa dipasang dan didistribusikan, buat keystore sendiri sekali saja dengan `keytool -genkeypair -v -keystore viro-release.keystore -alias viro -keyalg RSA -keysize 2048 -validity 10000`. Simpan file dan password dengan aman. Di GitHub buka **Settings → Secrets and variables → Actions → New repository secret**, lalu tambahkan `VIRO_KEYSTORE_BASE64` (isi Base64 file keystore), `VIRO_STORE_PASSWORD`, `VIRO_KEY_ALIAS`, dan `VIRO_KEY_PASSWORD`. Untuk Base64 Linux/macOS: `base64 -w 0 viro-release.keystore` (macOS bisa `base64 viro-release.keystore | tr -d '\n'`). Jangan commit keystore atau password. Setelah secrets tersedia, workflow akan menandatangani release APK dan melampirkannya ke GitHub Release saat tag/release diterbitkan.
- `applicationId` sengaja tetap `com.mori.downloader` untuk meminimalkan perubahan identitas native. Instalasi sebagai pembaruan atas Mori yang sudah terpasang hanya berhasil jika tanda tangan APK cocok dengan aplikasi lama. Jika tanda tangan berbeda, Android menolak pembaruan; jangan hapus aplikasi lama sebelum memastikan data penting sudah dicadangkan.
- Folder penyimpanan lama `Mori` sengaja tidak diganti agar file pengguna yang sudah ada tetap ditemukan.
- Build perlu diuji di perangkat Android. Mengubah logo/nama/warna tidak membuktikan seluruh fitur downloader bekerja pada setiap sumber; uji unduhan, share intent, notifikasi, penyimpanan, dan izin sebelum membagikan APK.
