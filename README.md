# BGTube — Unduhan APK

Repo ini khusus menyediakan **APK BGTube** untuk publik.

BGTube adalah pemutar video Android **tanpa iklan** yang **memutar video
langsung dalam mode layar penuh**.

## Unduhan terbaru — v1.4.2

- **APK:** [bgtube-v1.4.2.apk](https://github.com/ropick/bgtube-releases/releases/download/v1.4.2/bgtube-v1.4.2.apk)
- **Checksum:** [bgtube-v1.4.2.apk.sha256](https://github.com/ropick/bgtube-releases/releases/download/v1.4.2/bgtube-v1.4.2.apk.sha256)
- **SHA-256:** `ea7210b2b1c43ef0d7a1f14eae9dfd1e355d932d20349064c9d6f3b0c5f63808`

### Yang baru di 1.4.2

- Navigasi remote Android TV/STB diperbaiki di layar pemutar:
  - **Atas** menampilkan kontrol putar (mundur/maju/putar-jeda) sekaligus daftar
    video berikutnya.
  - **OK** menampilkan kontrol terlebih dahulu; tekan OK lagi untuk
    memutar/menjeda video.
  - **Bawah** juga menampilkan kontrol putar.
- Fokus remote kembali ke pemutar setelah daftar video berikutnya ditutup.

## Cara pasang

1. Unduh `bgtube-v1.4.2.apk`.
2. Buka berkas APK di perangkat Android.
3. Aktifkan **Install unknown apps** untuk aplikasi file/browser jika diminta.
4. Pasang. Jika versi lama sudah terpasang, APK ini akan memperbaruinya langsung.

## Verifikasi unduhan

```bash
sha256sum bgtube-v1.4.2.apk
# harus sama dengan isi bgtube-v1.4.2.apk.sha256
```

## Fitur

- Tanpa iklan (pre-roll, mid-roll, overlay, banner).
- Pemutaran **hanya di latar depan**: video otomatis dijeda saat aplikasi
  ditinggalkan atau layar dimatikan, lalu dilanjutkan dari posisi terakhir saat
  kembali. Jika stream terputus atau tautannya kedaluwarsa, tautan stream diambil
  ulang otomatis dan **pemutaran lanjut otomatis dari posisi terakhir setelah
  koneksi internet kembali**.
- Beranda trending + cache lokal.
- Saran pencarian saat mengetik.
- Indikator buffering dan pesan jaringan lambat.
- **Kontrol pemutar lengkap**: pilih kualitas (Otomatis/720p/480p/360p), atur
  kecepatan putar, pilih subtitle, bagikan video, dan buka info/deskripsi.
- **Ketuk dua kali** sisi kiri/kanan video untuk mundur/maju 10 detik.
- **Timer tidur** 5–60 menit.
- **Antrean video** bergambar (thumbnail, judul, channel, durasi) dengan tombol acak antrean; daftar "Video berikutnya" juga bergambar.
- **Halaman channel** dan **komentar video** (baca) dengan jumlah suka serta
  komentar yang disematkan.
- **Playlist**: membuka tautan playlist menampilkan daftar videonya.
- **Lanjutkan menonton** di beranda; ketuk untuk melanjutkan dari titik terakhir.
- **Menu Jelajahi** dengan kategori Trending, Live, Musik, Gaming, Film & Acara,
  dan Podcast.
- **Filter pencarian**: urutkan berdasarkan relevansi/terbaru/paling banyak
  ditonton, serta saring berdasarkan tanggal unggah dan durasi.
- **Live stream** ditandai dan dapat diputar.
- Mode audio saja untuk menghemat kuota, dengan posisi pemutaran yang tetap
  berlanjut saat mode ini diaktifkan atau dimatikan.
- **Kontrol di atas video**: tombol ulangi (loop) on/off dan tombol layar penuh.
  Pemutar langsung terbuka dalam mode layar penuh.
- **Geser ke atas** pada video yang sedang diputar untuk melihat saran video
  berikutnya.
- Video pendek tampil seperti video biasa dan diputar dengan pemutar standar.
- **Putar otomatis** video terkait dari kategori yang sama setelah video selesai,
  dengan hitung mundur 5 detik serta tombol **Batal** dan **Putar sekarang**.
- **Halaman Pengaturan**: ulangi video (loop), putar otomatis, audio saja default,
  kualitas video (Otomatis/720p/480p/360p), simpan riwayat, hapus riwayat, dan
  hapus cache beranda.
- **Cek update otomatis** (maksimal sekali per 12 jam) dengan notifikasi, plus
  tombol cek manual di Pengaturan.
- Shortcut launcher: Cari, Beranda, Donasi, dan video terakhir ditonton.
- **Dukungan Android TV/STB**: muncul di launcher TV (Leanback), bisa dipasang di perangkat tanpa layar sentuh, dan daftar punya sorotan fokus untuk navigasi remote/D-pad. Di pemutar, **Atas** membuka kontrol putar dan daftar video berikutnya, sedangkan **OK** menampilkan kontrol lebih dulu.

## Donasi

https://sociabuzz.com/rofiqrpk

## Catatan

- APK ditandatangani dengan debug key yang sama seperti versi sebelumnya,
  sehingga bisa memperbarui instalasi lama tanpa menghapus data.
- Proyek independen.
