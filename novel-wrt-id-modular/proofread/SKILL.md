---
name: proofread
description: "Pemeriksaan salah ketik (typo), kesesuaian EYD V Bahasa Indonesia, serta pra-cek lolos moderasi kata sensitif dan konten terlarang untuk novel dan web novel. Gunakan saat pengguna ingin mengecek salah ketik, ejaan baku KBBI/EYD V, tanda baca dialog, kata sensitif atau terlarang sebelum kirim/terbit, bertanya 'apakah bagian ini akan disensor/ditolak moderasi', atau meminta daftar penandaan kesalahan beserta saran penggantinya."
---

# Pemeriksaan Typo, EYD V, & Cek Lolos Moderasi (proofread)

Memindai seluruh naskah untuk menangkap **salah ketik (typo)**, **kesalahan ejaan dan tanda baca menurut EYD V Bahasa Indonesia**, serta **konten sensitif/terlarang yang berisiko memicu moderasi platform**, lalu memberikan perbandingan "asli → saran revisi" di tiap titik agar penulis mudah memperbaikinya.

## Kapan Digunakan
- Mengecek salah ketik (typo), kata tidak baku KBBI, serta kaidah EYD V Bahasa Indonesia
- Pemeriksaan tanda baca dialog, monolog batin, kata depan vs imbuhan, dan partikel
- Pemeriksaan mandiri sebelum kirim/terbit: "Apakah bagian ini berisiko ditolak / disensor / kena moderasi platform?"
- Membutuhkan daftar tanda kesalahan beserta saran penggantinya secara terperinci

> ⚠️ **Batas Kemampuan (Wajib disampaikan jujur kepada penulis)**:
> - **Salah ketik (Typo) & EYD V**: Menilai ejaan, kata baku KBBI, pemakaian imbuhan/kata depan, dan tanda baca berdasarkan konteks kalimat dengan akurasi tinggi—dapat diandalkan.
> - **Kata Sensitif / Terlarang**: Daftar blokir persis milik tiap platform web novel (seperti Fizzo, KBM, Wattpad, KaryaKarsa, GoodNovel, Cabaca, atau penerbit) adalah **rahasia internal dan sering berubah**. Skill ini memberikan penyaringan heuristik berdasarkan **kaidah umum moderasi publik** (mencakup SARA/politik sensitif, pornografi eksplisit, kekerasan sadis, judi/narkoba, penistaan, merek/nama asli, dan ranjau umum). **Ini adalah "jaring pengaman", bukan "jaminan mutlak lolos sistem backend setiap platform."** Keputusan akhir tetap mengikuti moderasi platform; kata yang meragukan sebaiknya diganti sendiri oleh penulis atau dicek ke pedoman platform.
> - Jika perlu mengecek "pedoman konten publik terkini suatu platform", pencarian web dapat dilakukan (kemampuan yang sama dengan `trends`).

## Alur Kerja

### Langkah 1: Pemindaian Salah Ketik (Typo) & EYD V Bahasa Indonesia
Nilai kalimat demi kalimat sesuai konteks dan standar **EYD V** (rujuk pula standar format web novel pada `human-novel-writing`, serta pola sensitif pada `references/sensitive-words.md` bila relevan):
- **Salah ketik (Typo) & huruf tertukar**: huruf hilang/berlebih/ganda (*memperhatikan* vs *memperhatikkan*, *karena* vs *karna*, pengulangan tak sengaja seperti "dia dia berjalan").
- **Kata baku KBBI**: kata tidak baku dalam narasi non-dialog (*analisa* → *analisis*, *resiko* → *risiko*, *sekedar* → *sekadar*, *ijin* → *izin*, *nafas* → *napas*, *sistim* → *sistem*, *praktek* → *praktik*, *nasehat* → *nasihat*, *hakekat* → *hakikat*, *karir* → *karier*, *apotik* → *apotek*, *atlit* → *atlet*, *detil* → *detail*). Catatan: kata tutur sehari-hari di dalam **dialog** diperbolehkan jika memang suara tokoh (*nggak*, *gimana*, *udah*).
- **Kata depan vs imbuhan `di-` / `ke-`**:
  - Kata depan tempat/arah/waktu ditulis **terpisah** (*di rumah*, *di atas*, *di mana*, *ke luar* sebagai arah, *ke dalam*).
  - Awalan verba pasif/kata kerja ditulis **serangkai** (*dimakan*, *dibawa*, *dilihat*, *keluar* sebagai kata kerja).
- **Partikel `-pun`, `-lah`, `-kah`, `per`, dan gabungan kata**:
  - `pun` ditulis terpisah (*apa pun*, *siapa pun*, *satu kali pun*), kecuali pada 12 kata penghubung padu (*adapun, andaipun, ataupun, bagaimanapun, biarpun, kalaupun, kendatipun, maupun, meskipun, sekalipun, sungguhpun, walaupun*).
  - Gabungan kata ditulis terpisah jika hanya berawalan atau berakhiran saja (*tanggung jawab*, *bertanggung jawab*, *beri tahu*, *memberi tahu*, *terima kasih*), dan serangkai jika mendapat awalan **dan** akhiran sekaligus (*pertanggungjawaban*, *memberitahukan*, *menandatangani*) serta bentuk terikat (*pascaperang*, *antarwarga*, *subbab*, *nonformal*).
- **Huruf kapital & huruf miring**:
  - Kapital pada awal kalimat, petikan langsung, nama diri/geografi, kata sapaan (*Pak*, *Bu*, *Kak*, *Dokter* saat menyapa atau diikuti nama), dan kata ganti Tuhan.
  - Huruf miring untuk istilah asing/daerah yang belum diserap KBBI, judul karya, serta monolog batin web novel memakai format `*'isi monolog'*` sesuai `human-novel-writing`.
- **Tanda baca dialog & jeda prosa**:
  - Dialog memakai tanda petik ganda (`"..."`); koma, tanda tanya, atau tanda seru penutup kalimat dialog berada **di dalam** tanda petik penutup sebelum tag dialog (`"Ayo pergi," katanya.`, bukan `"Ayo pergi", katanya.` atau `"Ayo pergi." Katanya.`).
  - Tanda hubung (`-`) untuk kata ulang (*orang-orang*, *bolak-balik*) dan `ke-` + angka (*ke-2*).
  - Elipsis memakai tiga titik (`...`) untuk suara melemah atau jeda ragu; *em dash* (`—`) hanya untuk ucapan yang terputus tiba-tiba (`"Tunggu—"`). Hindari penggunaan titik dua, titik koma, dan *em dash* dekoratif berlebihan di prosa naskah (selaras dengan `human-novel-writing`).

### Langkah 2: Pemindaian Konten Sensitif / Terlarang (Periksa per kategori besar; lihat `references/sensitive-words.md`)
- Isu politik sensitif / berita aktual / pemimpin / tokoh publik nyata
- Pornografi vulgar, deskripsi seksual eksplisit, konten menyerempet NSFW
- Kekerasan sadis/berdarah berlebihan, metode spesifik bunuh diri atau melukai diri, hasutan/pengajaran metode kriminal
- Perjudian, narkotika, instruksi spesifik obat terlarang atau zat berbahaya
- Penistaan agama / ujaran kebencian SARA / promosi aliran menyimpang dunia nyata (bedakan dari "elemen fantasi/supranatural/kultivasi fiksi" yang jelas rekaan)
- Merek asli / merek dagang / nama obat / nama orang atau tempat nyata yang berisiko dianggap iklan atau pencemaran nama baik
- Umpatan terlalu kasar atau diskriminasi kelompok/wilayah
- Garis merah perlindungan anak di bawah umur (eksploitasi, seksualisasi, atau kekerasan ekstrem terhadap anak/di sekolah)

### Langkah 2.5: Aturan Teknis Pengiriman Platform Web Novel (Sering terlewat pada serial panjang)
- **Konten di luar alur cerita**: izin libur, curhatan penulis, permohonan *vote*/koin/komentar, atau sapaan kepada pembaca → keluarkan dari badan bab, pindahkan ke Catatan Penulis (*Author's Note*).
- **Penulisan tidak standar / sensor mandiri**: mengganti kata dengan simbol aneh (`b*n*h`, `m@t1`), spasi rusak, dinding teks tanpa pemenggalan paragraf, atau tanda baca hilang → tandai dan rapikan.
- **Ajakan mengarahkan trafik**: tautan luar, promosi platform pesaing, atau ajakan masuk grup WhatsApp / Telegram / Instagram di dalam isi teks cerita → hapus semua dari badan bab.

### Langkah 3: Keluarkan Daftar Penandaan + Saran Pengganti
```markdown
### Laporan Proofread · Bab N / Kutipan
Jumlah kata: __  |  Typo & EYD V: __ titik  |  Dugaan sensitif/terlarang: __ titik

#### Salah Ketik (Typo) & EYD V
1. Paragraf _: "Dia berdiri dirumah tua itu." → Kata depan penunjuk tempat ditulis terpisah.
   Saran ganti: `dirumah` → `di rumah`
2. Paragraf _: `"Kita harus berangkat sekarang", bisik Raka.` → Koma pengiring tag dialog berada di dalam tanda petik.
   Saran ganti: `sekarang", bisik` → `sekarang," bisik`
3. Paragraf _: "Ia hanya bisa berharap sekedar keajaiban." → Bentuk baku KBBI adalah *sekadar*.
   Saran ganti: `sekedar` → `sekadar`

#### Sensitif / Terlarang (Dugaan, menurut kaidah moderasi platform)
1. Paragraf _: "<kata/kalimat pemicu>" | Kategori: Kekerasan / NSFW / SARA | Risiko: Tinggi
   Saran tulis ulang: ... (berikan 1–2 alternatif aman)
2. Paragraf _: "<nama merek asli>" | Kategori: Dugaan Merek Dagang / Iklan | Risiko: Sedang
   Saran ganti: Pakai nama fiktif "XX"

**Prioritas Penanganan:** Perbaiki item sensitif berisiko tinggi lebih dulu; typo dan koreksi EYD V dapat diterapkan sekaligus.
```

## Prinsip
- **Berikan "kata asli → kata saran" di setiap titik**, agar penulis dapat mengoreksi dengan cepat dan pasti.
- Nilai typo dan EYD V **berdasarkan konteks kalimat**, bukan pencocokan mekanis (bedakan `di rumah` vs `dirumahkan`, serta bedakan dialog tutur tokoh dari narasi baku).
- Beri label **kategori + tingkat risiko + pengganti** pada item sensitif, serta jelaskan bahwa ini bersifat heuristik dan mengacu pada moderasi platform.
- Jangan salah sasaran: elemen fantasi, jurus silat, atau konflik drama yang wajar bukan pelanggaran; tandai hanya yang benar-benar berisiko memicu moderasi.

## Sinergi
- Pemeriksaan kontrak tiga bab awal sebelum kirim (*pacing* / *hook* / standar jumlah kata) → `submission`
- Prosa organik, anti-AI, dan pembersihan gaya kaku → `human-novel-writing`, `aidetect`
- Cek online pedoman publik platform terkini → `trends`
