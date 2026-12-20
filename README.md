# UpHelp

**Papan bantuan tetangga.** Tempel permintaan ("pinjam kabel jumper", "titip beli obat", "kucing hilang"). Tetangga di lingkarmu menawarkan bantuan, kamu pilih balasan yang paling membantu, dan penolong mendapat poin.

Aplikasi Flutter untuk Android, iOS, dan web. Kode sumbernya ada di repositori privat. Repositori ini berisi showcase.

**Demo web:** https://uphelp-ivory.vercel.app

![Promo UpHelp](assets/promo.gif)

## Fitur

- **Papan per lingkar.** Gabung lingkar berdasarkan tempat (perumahan, kampus, pasar) atau topik (teknologi, belajar, orang tua). Urutan papan mendahulukan permintaan yang paling perlu bantuan: urgensi, belum ada balasan, up dari warga, hadiah poin, dan umur permintaan.
- **Kartu sobek.** Setiap permintaan tampil sebagai kertas tempel dengan sobekan "Bantu". Sobekan yang hilang menunjukkan jumlah tawaran yang sudah masuk.
- **Minta bantuan.** Isi judul, cerita singkat, kategori, urgensi (santai, hari ini, mendesak), lingkar, dan hadiah poin opsional. Hadiah dikembalikan bila permintaan dihapus sebelum terbantu.
- **Balasan, up, dan "paling membantu".** Pemilik memilih satu balasan terbaik. Penolongnya mendapat 10 poin ditambah hadiah, dan setiap up memberi 1 poin.
- **Aman sejak awal.** Pengguna memakai nama samaran (buah + warna). Nomor HP di judul, cerita, atau balasan ditolak. Ada panduan bertemu di tempat umum, dan tombol lapor yang langsung menyembunyikan permintaan.
- **Profil.** Level (Tetangga baru, Penolong, Andalan, Pilar warga), hari beruntun membantu, riwayat poin, serta daftar permintaan dan bantuanmu.
- **Peringkat, notifikasi, dan mode gelap.**

## Pratinjau

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshot

Diambil dari build web rilis.

**Desktop**

| | |
|---|---|
| ![](assets/screenshots/d-1-onboard.png) | ![](assets/screenshots/d-2-board.png) |
| ![](assets/screenshots/d-4-replied.png) | ![](assets/screenshots/d-5-compose.png) |
| ![](assets/screenshots/d-8-leaders.png) | ![](assets/screenshots/d-10-profile.png) |
| ![](assets/screenshots/d-dark-2-board.png) | |

**Ponsel**

| | | |
|---|---|---|
| ![](assets/screenshots/m-2-board.png) | ![](assets/screenshots/m-3-detail.png) | ![](assets/screenshots/m-7-sim.png) |
| ![](assets/screenshots/m-10-profile.png) | ![](assets/screenshots/m-dark-2-board.png) | ![](assets/screenshots/m-dark-8-leaders.png) |

## Mode demo

Belum ada server. Data tersimpan di perangkat. Tetangga dan balasan contoh disimulasikan, dan aplikasi menyebutkan hal ini di layar awal dan di halaman peringkat.

## Teknologi

Flutter, Dart, Material 3, shared_preferences, huruf Bricolage Grotesque (SIL OFL). Logika aturan dan penyimpanan dicakup tes unit.

## Status

Versi 1.0.0 · Android, iOS, Web
