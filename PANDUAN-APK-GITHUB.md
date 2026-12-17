# Panduan: Membuat APK TV Lokal lewat GitHub

Anda tidak perlu memasang Android Studio. GitHub yang membangun APK-nya di server mereka (gratis), Anda tinggal mengunduh hasilnya.

**Alurnya:** unggah folder ini ke GitHub, GitHub membangun APK sekitar 5 sampai 10 menit, lalu Anda mengunduh `TV-Lokal.apk` dan memasangnya di HP.

---

## Sebelum mulai: folder mana yang dipakai?

Ekstrak `tv-lokal-apk.zip`. Hasilnya satu folder bernama **`tv-lokal-apk`**. Folder inilah yang nanti di-`git init` dan diunggah. **Jangan masuk lebih dalam, jangan naik satu level.**

Di dalamnya harus terlihat:

```
tv-lokal-apk/
├── .github/workflows/build-apk.yml   (folder tersembunyi, ini yang membangun APK)
├── keystore/debug.keystore
├── assets/                           (sumber ikon & splash)
├── www/                              (aplikasi web: index.html, dll.)
├── package.json
├── capacitor.config.json
└── PANDUAN-APK-GITHUB.md
```

Nama berawalan titik (`.github`) sering disembunyikan oleh komputer. Kalau tidak terlihat:
- **Windows:** File Explorer, menu *View*, centang *Hidden items*
- **Mac:** di Finder tekan `Cmd + Shift + .`

Kalau `.github` memang tidak ikut terekstrak (kadang terjadi pada ZIP buatan Mac), lihat bagian **Masalah umum** nomor 1 di bawah.

---

## Tahap 1: Pasang Git

- **Windows:** unduh dari `https://git-scm.com/download/win`, pasang dengan pengaturan bawaan. Lalu buka **PowerShell** atau **Git Bash** dari Start Menu.
- **Mac:** buka Terminal dan ketik `git --version`. Kalau belum ada, macOS menawarkan pemasangan otomatis.

Cek berhasil atau tidak:

```bash
git --version
```

## Tahap 2: Siapkan akun GitHub dan identitas Git

1. Daftar di `https://github.com` kalau belum punya akun.
2. Jalankan dua perintah ini sekali saja (ganti dengan nama dan email Anda; email sebaiknya sama dengan email akun GitHub):

```bash
git config --global user.name "Nama Anda"
git config --global user.email "email@anda.com"
```

## Tahap 3: Buat repository kosong di GitHub

1. Di github.com klik tombol **+** di kanan atas, lalu **New repository**.
2. Nama: `tv-lokal` (bebas).
3. Pilih **Public** (paling sederhana). **Private** juga bisa, tapi jatah menit build gratisnya terbatas.
4. **Jangan** centang *Add a README*, *.gitignore*, atau *license*.
5. Klik **Create repository**. Biarkan halaman yang muncul tetap terbuka.

## Tahap 4: Masuk ke folder proyek dan periksa isinya

Buka terminal **di dalam folder `tv-lokal-apk`**.

> Cara cepat di Windows: buka folder `tv-lokal-apk` di File Explorer, klik kolom alamat di atas, ketik `powershell`, tekan Enter.

Periksa isinya:

PowerShell (Windows):
```powershell
dir -Force
```
Git Bash / Mac / Linux:
```bash
ls -la
```

**Syarat sebelum lanjut:** daftar harus menampilkan `package.json`, `www`, `capacitor.config.json`, dan `.github`. Kalau yang terlihat malah folder `tv-lokal-apk` lagi, masuk dulu dengan `cd tv-lokal-apk` lalu periksa ulang.

## Tahap 5: Unggah ke GitHub

Jalankan satu per satu:

```bash
git init
git add .
git commit -m "TV Lokal pertama"
git branch -M main
```

Sambungkan ke repo Anda (ganti `USERNAME` dan `tv-lokal` sesuai milik Anda; URL ini ada di halaman GitHub yang tadi dibiarkan terbuka):

```bash
git remote add origin https://github.com/USERNAME/tv-lokal.git
git push -u origin main
```

Saat diminta login:
- **Username:** username GitHub Anda
- **Password:** tempel **Personal Access Token** (bukan password akun)

Saat mengetik atau menempel token, layar terlihat kosong. Itu normal. Tekan Enter saja.

Belum punya token? Buka `https://github.com/settings/tokens`, pilih **Generate new token (classic)**, centang **repo** dan **workflow**, klik **Generate token**, lalu salin tokennya (hanya tampil sekali).

Alternatif tanpa terminal: pakai **GitHub Desktop** (`https://desktop.github.com`). Login lewat browser, *Add Local Repository* pilih folder `tv-lokal-apk`, lalu *Publish repository*.

Tanda berhasil: muncul `* [new branch] main -> main`. Buka halaman repo di browser, pastikan `www`, `package.json`, dan folder `.github` terlihat di baris atas.

## Tahap 6: Pantau proses build

1. Di halaman repo klik tab **Actions**.
2. Ada proses bernama **Build APK**. Bulatan kuning berarti sedang jalan, centang hijau berarti selesai (sekitar 5 sampai 10 menit, build pertama paling lama).
3. Kalau muncul tanda silang merah, klik prosesnya, lalu klik langkah yang merah dan kirim tangkapan layar pesan errornya ke saya.

## Tahap 7: Unduh APK

Ada dua cara.

**Cara A, paling gampang di HP (lewat Releases).** Buat "tag" versi, lalu GitHub menerbitkan APK sebagai file unduhan langsung:

```bash
git tag v1.0.0
git push origin v1.0.0
```

Tunggu build selesai di tab **Actions**. Lalu di halaman repo klik **Releases** di sisi kanan, buka `v1.0.0`, dan ketuk **TV-Lokal.apk** untuk mengunduh.

**Cara B (lewat Artifacts).** Di tab **Actions** buka proses yang hijau, gulir ke bagian **Artifacts** di bawah, klik **TV-Lokal-APK**. Yang terunduh berupa ZIP, ekstrak dulu untuk mendapatkan `TV-Lokal.apk`.

## Tahap 8: Pasang di HP Android

1. Pindahkan atau unduh `TV-Lokal.apk` ke HP, lalu ketuk berkasnya.
2. Kalau diminta, izinkan **Pasang aplikasi dari sumber ini** untuk browser atau File Manager yang Anda pakai.
3. Kalau muncul peringatan Play Protect, pilih **Tetap instal**. Peringatan ini muncul karena aplikasi tidak berasal dari Play Store.
4. Buka **TV Lokal**, isi sumber channel lewat ikon pensil (lihat `PANDUAN-APK.md` di folder web, atau bagian "Mengisi sumber channel" di bawah).

---

## Mengisi sumber channel

Aplikasi dikirim tanpa link siaran. Untuk tiap channel: ketuk channel, pilih **Buka halaman live resmi**, salin link videonya (misalnya `https://www.youtube.com/watch?v=...`), lalu **Tempel link sumber**. Link berakhiran `.m3u8` juga bisa. Hanya pakai sumber yang memang disediakan resmi oleh pemilik siaran.

## Cara memperbarui aplikasi

Edit berkas di folder `www` (misalnya `www/index.html`), lalu dari folder `tv-lokal-apk`:

```bash
git add .
git commit -m "Perbarui aplikasi"
git push
```

Build otomatis jalan lagi. Untuk menerbitkan APK versi baru, naikkan nomor tag:

```bash
git tag v1.0.1
git push origin v1.0.1
```

APK baru bisa dipasang menimpa yang lama, dan daftar channel yang sudah Anda isi tetap aman. Ini berlaku karena proyek memakai kunci tanda tangan tetap (`keystore/debug.keystore`).

## Mengubah nama atau ikon aplikasi

- **Nama:** ubah `appName` di `capacitor.config.json`.
- **ID paket:** ubah `appId` (misalnya `id.namaanda.tvlokal`). Perhatian: mengubah ID membuat Android menganggapnya aplikasi berbeda.
- **Ikon:** ganti berkas di folder `assets` (`icon-only.png`, `icon-foreground.png`, `icon-background.png`, ukuran 1024x1024; `splash.png` ukuran 2732x2732), lalu push.

---

## Masalah umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| 1. Tab Actions kosong, tidak ada proses | Folder `.github` tidak ikut terunggah (tersembunyi saat ekstrak ZIP) | Di halaman repo klik **Add file, Create new file**, ketik nama `.github/workflows/build-apk.yml`, tempel isi berkas itu dari folder ZIP, lalu **Commit changes** |
| `fatal: not a git repository` | Terminal tidak di folder yang benar | Jalankan `dir -Force` atau `ls -la`, pastikan terlihat `package.json`, lalu `git init` |
| `Password authentication is not supported` | GitHub tidak menerima password akun | Pakai Personal Access Token (Tahap 5) |
| `refusing to allow a Personal Access Token to create or update workflow` | Token tidak punya izin `workflow` | Buat token baru dengan **repo** dan **workflow** dicentang |
| Build gagal di langkah `Bangun APK` | Biasanya masalah SDK/Gradle sementara | Klik **Re-run all jobs**. Kalau tetap gagal, kirim tangkapan layar errornya |
| `App not installed` saat memasang | Ada versi lama dengan tanda tangan berbeda | Hapus aplikasi TV Lokal lama, pasang ulang (daftar channel perlu diisi lagi, atau pakai menu Ekspor sebelum menghapus) |
| Layar YouTube menampilkan "Error 153" atau video tidak mau diputar | YouTube menolak asal (origin) aplikasi | Lihat bagian "Mode alternatif" di bawah |
| Video HLS (`.m3u8`) gagal | Server stream tidak mengizinkan akses lintas situs (CORS) atau link sudah mati | Coba link lain yang memang disediakan resmi |
| `Updates were rejected because the remote contains work` | Repo GitHub berisi berkas yang tidak ada di lokal | `git pull --rebase origin main`, lalu `git push` |

## Mode alternatif: APK memuat dari alamat web

Kalau YouTube tetap menampilkan error di dalam aplikasi, ada cadangan: APK hanya menjadi "pembungkus" yang memuat aplikasi dari alamat web asli (butuh internet). Caranya:

1. Taruh isi folder `www` di hosting HTTPS, misalnya GitHub Pages pada repository terpisah (isi `www` harus berada di root repo itu, sama seperti panduan GitHub Pages).
2. Ubah `capacitor.config.json` di repo APK menjadi:

```json
{
  "appId": "id.tvlokal.app",
  "appName": "TV Lokal",
  "webDir": "www",
  "server": { "url": "https://USERNAME.github.io/NAMA-REPO/", "androidScheme": "https" }
}
```

3. `git add .`, `git commit`, `git push`, lalu buat tag versi baru.

Kelebihannya, pembaruan aplikasi cukup dengan mengubah situs tanpa membangun APK baru. Kalau mau memakai mode ini, kabari saya dan saya pandu langkahnya.

---

## Catatan penting

- APK ini ditandatangani dengan kunci debug yang ikut berada di repo. Cukup untuk dipakai sendiri atau dibagikan ke kenalan. Kalau ingin mengunggah ke **Play Store**, Anda perlu kunci rilis pribadi yang disimpan rahasia, dan **izin siar tertulis** dari tiap stasiun TV.
- Karena kunci ada di repo, jangan membagikan APK sebagai "update resmi" ke banyak orang dari repo publik tanpa kunci sendiri. Untuk pemakaian pribadi hal ini tidak masalah. Kalau khawatir, pilih repository **Private**.
- Fitur layar penuh di dalam aplikasi mungkin berperilaku berbeda dari di browser. Kalau bermasalah, putar HP ke landscape dan pakai tombol layar penuh pada pemutar YouTube.
- Saya sudah memeriksa bahwa proyek Android berhasil dihasilkan (manifest, izin internet, ikon, nama aplikasi). Proses kompilasi APK sendiri baru berjalan di GitHub, jadi build pertama adalah ujian sebenarnya.
