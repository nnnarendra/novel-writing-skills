---
name: memory
description: "Sistem arsip dan memori penulisan web novel. Gunakan saat pengguna ingin mencatat/menyimpan kerangka, profil tokoh, atau pengaturan dunia, melanjutkan penulisan buku sebelumnya lintas sesi, bertanya 'sampai mana tulisanku / apakah foreshadowing ini sudah terbayar', membuat snapshot versi buku (seperti git), atau mengelola progres beberapa buku. Memelihara arsip persisten di folder buku yang dibaca dan ditulis bersama oleh semua skill penulisan."
---

# Sistem Arsip & Memori Penulisan (memory)

Berikan setiap buku satu set **memori persisten**: pengaturan, tokoh, kerangka, *foreshadowing*, ide, progres, dan catatan pengiriman naskah semuanya tersimpan di folder buku agar tidak hilang lintas sesi. **Layaknya git**, Anda dapat membuat *snapshot* versi dan meninjau "sudah menulis sampai mana."

## Kapan Digunakan
- Mencatat/menyimpan kerangka, profil tokoh, dan *worldbuilding* untuk dipakai lagi nanti
- Kembali menulis setelah beberapa hari: "Terakhir kali aku menulis sampai mana?"
- Mengecek "Apakah *foreshadowing* ini sudah dibayar?" atau "Level/ranah protagonis sekarang di mana?"
- Membuat *snapshot* versi atau *rollback* naskah buku
- Mengelola progres beberapa buku sekaligus

## Struktur Arsip ("Memori" Buku)
Kelola struktur berkas berikut di dalam folder buku (jika belum ada, inisialisasi dengan skill ini):
```
Judul Buku/
├── 00_pengaturan.md        Kartu konsep + keunggulan khusus tokoh utama + worldbuilding + faksi + sistem kekuatan (book-bible)
├── 01_karakter.md          Kartu tokoh + status terkini + gaya bicara + lintasan emosi/hubungan + arc tokoh
├── 02_kerangka.md          Kerangka jilid / kerangka bab
├── 03_foreshadowing.md     Tabel tanam → bayar (ID / tingkat kepentingan; penentu agar ending tidak rusak)
├── 04_buku_ide.md          Catatan cepat ide dari spark
├── 05_progres.md           Bab terkini / total kata / langkah selanjutnya
├── 06_catatan_kirim.md     Tiap pengiriman: platform / tanggal / hasil / alasan ditolak / revisi
├── 07_linimasa.md          Linimasa utama + daftar siapa tahu apa + kondisi dunia (anti-lupa di novel panjang)
└── naskah/
    ├── bab001.md
    └── ...
```
> Cerita pendek cukup memakai 00/01/02; **novel panjang wajib menambahkan `07_linimasa.md` dan sistem kekuatan**, dipadukan dengan `continuity` agar pengaturan tidak hancur setelah ratusan bab.
> Lihat templat di `templates/book-bible-template.md`, `templates/submission-log-template.md`, `templates/progress-template.md`; detail format ada di `references/project-memory.md`.

## Empat Fungsi

### 1. Inisialisasi (init)
Buat struktur arsip di atas untuk buku baru, lalu isi informasi yang sudah ada dari templat (mengambil hasil dari `idea`/`outline`/`character`).

### 2. Lanjut Menulis (resume)
Baca `05_progres.md` + `02_kerangka.md` + `03_foreshadowing.md` + `01_karakter.md`, lalu berikan **laporan ringkas**:
```
Judul Buku telah sampai Bab N (total XX ribu kata)
Kail akhir bab sebelumnya: ... (harus dijawab di bab ini)
Foreshadowing tertunda: ...
Status tokoh utama saat ini: ...
Saran langkah berikutnya: Tulis Bab N+1; kerangka bab ini adalah...
```
Mengatasi masalah "lupa sampai mana setelah jeda beberapa hari."

### 3. Pembaruan (update)
Sinkronkan arsip setelah menulis atau merevisi:
- Selesai satu bab → perbarui `05_progres.md` (nomor bab / jumlah kata / langkah berikutnya)
- Muncul *foreshadowing* baru atau terbayar → perbarui `03_foreshadowing.md`
- Perubahan status tokoh (naik level / hubungan / item baru / luka) → perbarui `01_karakter.md`
- Pergeseran emosi/hubungan atau perkembangan *arc* tokoh → perbarui lintasan emosi di `01_karakter.md` (mencegah "bab lalu patah hati, bab ini tertawa riang")
- Waktu berjalan / siapa mengetahui rahasia apa / perubahan kondisi dunia (perang / kehancuran / pergantian kekuasaan) → perbarui `07_linimasa.md`
- Perubahan skala kekuatan (terobosan ranah / musuh kuat baru muncul) → perbarui tabel kekuatan di `00_pengaturan.md`
- Ide baru → tambahkan ke `04_buku_ide.md`
> Tidak menulis balik ke arsip akan membuat bab berikutnya melenceng—ini menutup celah anti-amnesia. Untuk memeriksa kontradiksi secara aktif, gunakan `continuity`; untuk genre berat pengaturan, bangun dunia dulu dengan `world`.

### 4. Snapshot Versi (seperti git)
Dua cara yang disarankan sesuai kondisi pengguna:
- **Git asli (disarankan; bisa rollback dan lihat riwayat)**: Jalankan `git init` di folder buku, lalu setiap bab final dijalankan `git add <berkas> && git commit -m "Bab N final"`. Skill ini dapat menjalankannya untuk Anda. Untuk kembali ke versi lama, gunakan `git log` + `git checkout`.
- **Snapshot ringan (tanpa git)**: Salin berkas penting menjadi versi bertanggal, seperti `02_kerangka_2026-06-05.md`, untuk menyimpan riwayat versi.

## Prinsip
- Arsip mencatat fakta yang sudah terkonfirmasi, membedakan rencana kerangka, draf kandidat, dan naskah final penulis. Sebelum melanjutkan penulisan, periksa juga naskah yang baru direvisi penulis; jika arsip berkonflik, tunjukkan buktinya dan jangan menimpa naskah baru dengan ringkasan lama. Hanya perubahan dari versi yang sudah diadopsi yang ditulis balik ke arsip.
- `03_foreshadowing.md` adalah kunci pencegah *ending* berantakan—wajib dicek dan diperbarui setiap bab.
- Pisahkan folder untuk setiap buku agar tidak saling bercampur.
- Periksa secara langsung apakah naskah yang belum terbit sudah dikecualikan, jangan berasumsi `.gitignore` pasti mengabaikannya. Hanya *stage* berkas naskah yang memang ingin disimpan kali ini, jangan langsung `git add .`; sebelum melakukan *rollback*, periksa selisih (*diff*) dan pertahankan suntingan penulis yang belum di-*commit*, jangan langsung menimpa draf kerja.

## Sinergi
- `spark` mengisi buku ide, `outline` menyusun kerangka, `character` menulis profil tokoh (termasuk gaya bicara), dan `submission` mencatat pengiriman—skill ini mengelola peninjauan dan pencatatan versi seluruh arsip tersebut.
- `continuity` membaca arsip ini untuk mengecek konsistensi logika / linimasa / skala kekuatan—`memory` bertugas "mengingat", `continuity` bertugas "memeriksa".
- Perencanaan panjang/jumlah kata keseluruhan buku → `references/length-standards.md`.

## Konvensi Kendali Penulis & Output

Untuk proyek dwibahasa, tambahkan [Arsip Dwibahasa](../../references/bilingual-adaptation.md) untuk menyimpan nama/sapaan, ragam bahasa, batas pengetahuan tokoh, institusi, mata uang, dan adaptasi budaya yang disetujui penulis dengan ID stabil. Catat rencana, kandidat terjemahan, dan naskah terkonfirmasi secara terpisah. Tandai bab terdampak setiap kali ada perubahan.

Patuhi aturan versi dan adopsi di `references/author-led-workflow.md` pada akar repositori. Jangan mencampurkan komentar, opsi alternatif, dan diagnosis ke dalam teks novel. Instruksi penulis yang sudah ada menjadi prioritas; jangan meminta konfirmasi ulang pada setiap langkah kecil.
