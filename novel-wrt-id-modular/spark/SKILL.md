---
name: spark
description: "Pencatatan ide novel Indonesia dan pembuatan draft sekali klik. Gunakan saat pengguna mendadak punya ide/inspirasi yang ingin langsung dicatat, ingin menetaskan salah satu ide di buku ide menjadi outline atau draft awal, atau berkata 'tolong tuliskan satu ide ini saja.' Mendukung pencatatan cepat serta alur penuh ide → outline → draft awal, dengan pengaturan total kata/kata per bab dan pemecahan bab otomatis."
---

# Pencatatan Ide & Pembuatan Draf Sekali Klik (spark)

Inspirasi hilang dalam sekejap. Skill ini membantu penulis **mencatat ide dengan cepat** serta **menetaskan satu ide langsung menjadi outline dan draft awal**—dengan target jumlah kata yang bisa diatur dan pemecahan bab otomatis.

## Kapan Digunakan
- Tiba-tiba muncul ide dan ingin segera mencatatnya (tanpa mengganggu alur menulis saat ini)
- Membuka buku ide dan ingin mengembangkan salah satu poin menjadi outline/draft awal
- "Aku cuma punya ide satu kalimat ini, tolong tuliskan ceritanya"
- Ingin menghasilkan draft sesuai jumlah kata dan jumlah bab tertentu

## Dua Mode

### Mode A: Catat Cepat Ide (Merekam)
**Tambahkan** ide pengguna ke buku ide (default `buku_ide.md` di direktori kerja saat ini; buat jika belum ada). Format tiap catatan:
```
## [YYYY-MM-DD HH:MM] #Tag
Teks asli ide...
(Opsional) Pengembangan satu kalimat: bagaimana ide ini bisa ditulis
```
- Jangan langsung dikembangkan panjang lebar atau dikritik—simpan cepat agar alur fokus penulis tidak putus.
- Beri tag otomatis (genre / kanal / jenis) agar mudah dicari nanti.
- Saat pengguna bertanya "apa saja ide yang aku punya", baca buku ide dan tampilkan daftarnya.

### Mode B: Inkubasi Ide (Draft Sekali Klik)
Tetaskan **satu ide** melalui alur "ide → nilai jual → outline → draft awal". Pastikan dulu kedalaman output dan spesifikasi dengan pengguna:

**① Konfirmasi Spesifikasi (Gunakan default dan jelaskan jika tidak diisi)**
- **Sudut Pandang (POV): Default orang pertama "Aku"** (lebih imersif, terasa dialami langsung); orang ketiga juga boleh jika diminta—nyatakan yang dipakai sebelum mulai menulis (rujuk `references/pov-guide.md`)
- Segmen Pembaca: Aksi-progresi / Romansa-intrik / Umum (rujuk `references/channel-guide.md`)
- Kategori genre besar (rujuk `references/genre-library.md`)
- Platform target (Wattpad / KBM / Cabaca / Fizzo / Karyakarsa / GoodNovel) → menentukan *pacing* & panjang bab (rujuk `references/platform-profiles.md`)
- **Total kata atau kata per bab**: misalnya "1.500 kata per bab" atau "tulis 15.000 kata dulu untuk tes pasar"
- **Jumlah bab**: misalnya "bagi jadi 8 bab"; jika tidak diberikan, hitung otomatis dari total kata
- Kedalaman output: Outline saja / Outline + draft 3 bab awal / Draft awal lengkap

**② Alur Inkubasi**
1. **Konsep**: Sari ide menjadi satu kalimat nilai jual + momen pemuas inti (meminjam logika `idea`)
2. **Outline**: Buat outline rinci per bab, **tandai target jumlah kata dan momen pemuas/hook tiap bab** (meminjam logika `outline`)
3. **Pembagian Bab**: Bagi total kata ÷ jumlah bab untuk menghitung kata tiap bab dan tampilkan tabel bab
4. **Draft Awal**: Tulis bab demi bab, jaga jumlah kata, sambung *hook*, dan beri *cliffhanger* di akhir bab (meminjam logika `expand`)

**③ Aturan Jumlah Kata & Pembagian Bab**
- Dekatkan jumlah kata per bab ke target (standar web novel Indonesia **1.100–2.000 kata per bab**; novel panjang/cetak bisa 2.000–3.500 kata per bab)
- Setiap selesai satu bab, laporkan "Bab ini XX kata / Kumulatif XX kata / Progres X/N bab"
- Untuk naskah panjang, tulis bertahap per batch dan konfirmasi tiap batch agar tidak terlalu panjang sekaligus

## Contoh Output (Inkubasi)
```
【Ide】Inspirasi asli satu kalimat
【Nilai Jual】Nilai jual satu kalimat hasil penyaringan
【Spesifikasi】Romansa-intrik / Fizzo / 8 bab / 1.500 kata per bab / Target 12.000 kata
【Tabel Bab】
  Bab 1: Judul Bab — 1.500 kata — Alur satu kalimat — Momen Pemuas / Hook
  Bab 2: ...
【Draft Awal】(Ditampilkan per bab, tiap bab disertai statistik jumlah kata)
```

## Prinsip
- Mode catat cepat harus **kilat**—jangan dipanjangkan menjadi paragraf besar.
- Mode inkubasi harus **memastikan spesifikasi sebelum menulis**, terutama jumlah kata dan jumlah bab.
- Sejauh mana sebuah ide bisa melangkah bergantung pada fondasinya; jika idenya terlalu tipis, bantu penulis melengkapi pengaturan terlebih dahulu sebelum diinkubasi.

## Langkah Selanjutnya
Outline sudah jadi → tulis halus dengan `expand`, cek *pacing* dengan `annotate`, audit dengan `review`, dan pra-cek pengiriman dengan `submission`.
