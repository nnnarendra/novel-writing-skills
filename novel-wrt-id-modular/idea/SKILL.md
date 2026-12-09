---
name: idea
description: "Penentuan topik dan konsep web novel. Gunakan saat pengguna ingin menentukan genre yang akan ditulis, mencari topik berpotensi viral, merumuskan nilai jual dalam satu kalimat, merancang tiga bab emas, atau memvalidasi kelayakan pasar suatu ide novel. Menghasilkan rencana konsep yang siap langsung ditulis (kanal + genre + keunggulan khusus tokoh utama + nilai jual + strategi pembuka)."
---

# Penentuan Topik & Konsep (idea)

Membantu penulis mengubah keinginan "ingin menulis novel" menjadi "sebuah konsep spesifik yang bernilai pasar dan siap langsung ditulis."

## Kapan Digunakan
- Pengguna berkata "Saya ingin menulis novel, tetapi tidak tahu mau menulis apa"
- Pengguna punya ide samar yang perlu dipoles menjadi topik berpotensi laris
- Pengguna membutuhkan nilai jual satu kalimat / tag / rencana tiga bab emas
- Perencanaan awal sebelum memulai buku baru

## Alur Kerja

### Langkah 1: Empat Pertanyaan Penentuan Posisi
Pastikan terlebih dahulu (tanyakan kepada pengguna jika ada yang kurang, atau berikan rekomendasi):
1. **Kanal**: Pembaca pria (Nanpin) / Pembaca wanita (Nvpin)? → Rujuk `references/channel-guide.md`
2. **Platform**: Fanqie / Jinjiang / Qidian / UC / Zhihu Yanxuan / Webnovel? → Rujuk `references/platform-profiles.md`
3. **Preferensi Genre**: Kategori besar apa yang ingin ditulis pengguna? → Pilih dari sembilan kategori utama di `references/genre-library.md` (Misteri & Ketegangan / Psikologi / Urban / Sistem / Xuanhuan & Xianxia / Nvpin / Sejarah & Kerajaan Alternatif / Supranatural / Era Lampau & Pedesaan / Niche)
4. **Panjang Cerita**: Cerpen / Novelet / Novel bersambung panjang? → Tetapkan ambang batas kontrak dan target panjang per bab serta total kata (standar web novel Indonesia **1.100–2.000 kata per bab**; rujuk `references/length-standards.md`, misalnya cerita pendek menargetkan 10.000–18.000 kata, sedangkan novel panjang mengejar ≥80.000 kata terlebih dahulu)

> Parameter dapat langsung disertakan untuk penentuan posisi, misalnya `/webnovel:idea Fanqie Nanpin Sistem Urban` atau `/webnovel:idea Jinjiang Nvpin Romansa Kuno Intrik Keluarga`.

### Langkah 2: Hasilkan 3 Konsep yang Terdiferensiasi
Untuk setiap konsep, berikan:
- **Premis Inti Satu Kalimat** (kail nilai jual yang bisa dipakai sebagai kalimat promosi)
- **Kesesuaian Kanal + Genre + Platform**
- **Keunggulan Khusus Tokoh Utama / Pengaturan Inti** (rujuk `references/goldfinger-types.md`)
- **Rantai Kepuasan Inti (Payoff Chain)** (rujuk `references/trope-library.md`)
- **Profil Pembaca Target**
- **Penilaian Risiko Homogenisasi** (seberapa jenuh ide ini di pasar dan bagaimana membedakannya)

### Langkah 3: Strategi Tiga Bab Emas
Rancang untuk konsep yang dipilih pengguna:
- **Bab 1**: Kail pembuka (bangun krisis/kontras dalam 3 kalimat) + momen munculnya keunggulan khusus tokoh utama → rujuk `references/hook-library.md`
- **Bab 2**: Perluas konflik + momen kepuasan kecil pertama
- **Bab 3**: Klimaks kecil pertama + ketegangan alur utama mendarat (menentukan rasio simpan/koleksi pembaca)

### Langkah 4: Keluarkan "Kartu Pembukaan Buku"
```
【Kandidat Judul】3 pilihan
【Nilai Jual Satu Kalimat】
【Kanal / Genre / Platform / Panjang】(berikan tingkatan + standar 1.100–2.000 kata per bab serta target total kata)
【Keunggulan Khusus Tokoh Utama】
【Pengaturan Tokoh Utama】Satu kalimat
【Konflik Inti】
【Rantai Kepuasan】Tampar muka X → Naik level Y → Balikkan keadaan Z
【Tiga Bab Emas】Satu kalimat per bab
【Diferensiasi】Perbedaan dengan karya sejenis di pasaran
```

## Prinsip
- **Nilai jual dan momen pemuas lebih dulu, baru cerita**—web novel adalah produk komersial; saat merancang konsep, tentukan dulu dijual kepada siapa dan di mana letak kepuasannya.
- Jangan berbicara terlalu umum; setiap konsep harus cukup konkret untuk langsung menulis Bab 1.
- Secara aktif tunjukkan risiko homogenisasi dan berikan saran diferensiasi.

## Tips Penamaan Judul
【Kandidat Judul】pada Kartu Pembukaan Buku **wajib memuat kata kunci genre + momen pemuas + kail, serta menghindari gaya sastra abstrak, klise pasaran, atau terasa seperti buatan AI** (rujuk `references/title-library.md`). Untuk memoles judul buku secara khusus → gunakan skill `title`.

## Langkah Selanjutnya
Konsep sudah matang → gunakan `title` untuk membuat judul, `outline` untuk menyusun kerangka, `hook` untuk memoles pembukaan, dan `goldfinger` untuk memperinci keunggulan khusus tokoh utama.
