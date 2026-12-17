# Halaman Skor Bola

Tab **Skor Bola** menampilkan pertandingan dari liga di seluruh dunia (live, kemarin, hari ini, besok). Datanya dari **API-Football** (api-sports.io), jadi Anda perlu kunci API pribadi. Tidak ada kunci yang ikut di dalam aplikasi.

## Mendapatkan kunci API (gratis)

1. Buka `https://dashboard.api-football.com/register` dan daftar. Tidak perlu kartu kredit.
2. Setelah masuk, salin **API Key** dari halaman akun.
3. Di aplikasi: tab **Skor Bola**, ketuk ikon kunci, tempel kuncinya, **Simpan**.

Kunci tersimpan hanya di perangkat Anda dan hanya dikirim ke server api-sports.io. Kunci tidak ikut saat Anda memakai menu Ekspor daftar channel.

## Batas penggunaan

Paket gratis dibatasi **100 permintaan per hari** (dan sekitar 10 per menit). Supaya cukup:

- Hasil disimpan sementara di perangkat: tab Live selama 90 detik, hari lain 10 menit. Berpindah-pindah tab hari tidak memakai kuota kalau data masih segar.
- Tombol segarkan punya jeda minimal 15 detik.
- Penyegaran otomatis (tiap 3 menit di tab Live) **mati secara bawaan**. Kalau dinyalakan, satu jam menonton tab Live memakai sekitar 20 permintaan.
- Di bawah daftar ada penghitung "permintaan hari ini" dan, bila tersedia, "sisa kuota".

Kalau perlu lebih banyak, paket berbayar API-Football menaikkan kuota hariannya.

## Fitur

- **Live / Kemarin / Hari ini / Besok.** Jam kick-off memakai zona waktu perangkat Anda.
- **Dikelompokkan per liga.** Liga besar (Liga Champions, Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Liga 1 Indonesia) dan liga yang Anda beri bintang tampil di atas.
- **Cari** liga, negara, atau tim.
- **Tetap tampil saat offline** dari data tersimpan terakhir.
- Pemutar siaran tetap menempel di atas kalau Anda sedang menonton channel.

## Masalah umum

| Pesan | Arti | Solusi |
|---|---|---|
| Kunci API tidak valid | Kunci salah ketik atau sudah dibuat ulang | Salin ulang dari dashboard |
| Kuota permintaan habis | 100 permintaan hari ini terpakai | Tunggu hari berikutnya, atau naik paket |
| Tidak bisa terhubung ke server skor | Tidak ada internet | Cek koneksi. Data tersimpan tetap ditampilkan |
| Pesan lain dari server | Biasanya batasan paket gratis, misalnya akses ke tanggal tertentu | Pesan ditampilkan apa adanya, kirim ke saya kalau tidak jelas |
