---
name: character
description: Perancangan tokoh untuk web novel. Gunakan saat pengguna ingin merancang protagonis, antagonis, tokoh pendukung, atau pasangan tokoh, membuat kartu tokoh, biografi singkat, busur perkembangan tokoh, jejaring relasi, atau memperbaiki tokoh yang terasa datar, klise, atau tidak konsisten (OOC). Menghasilkan kartu tokoh yang mudah diingat, punya perkembangan jelas, dan mendukung momen pemuas cerita.
---

# Perancangan Tokoh (character)

Tokoh web novel tidak harus rumit, tetapi wajib **mudah diingat, melayani momen pemuas, dan konsisten dari awal hingga akhir**.

## Kapan Digunakan
- Merancang protagonis / antagonis / tokoh utama pria atau wanita / tokoh pendukung
- Membuat kartu tokoh, biografi singkat, dan jejaring relasi
- Tokoh terasa klise, tidak meyakinkan, atau OOC (berubah sifat tanpa alasan)

## Alur Kerja

### Perancangan Protagonis
- **Nama**: Hindari nama web novel yang sudah terlalu pasaran (seperti Ye Chen / Su Nian / Lin Wan'er); pilih nama yang sesuai era dan membekas → rujuk `references/name-library.md`, atau pakai skill `name` untuk membuat satu daftar nama
- **Ciri Khas**: Satu label yang membuat pembaca ingat (kalimat andalan / kebiasaan / nilai hidup unik)
- **Daya Imersi**: Kanal pria harus membuat pembaca "ingin menjadi dia"; kanal wanita harus membuat pembaca "ingin menjadi dia / dicintai seperti itu" (rujuk `references/channel-guide.md`)
- **Agensi Diri**: Protagonis harus mengambil keputusan sendiri, bukan disetir pasif oleh keunggulan khusus tokoh utama
- **Satu Sisi Irasional & Anti-Alignment Bias (Rasa Manusia)**: Beri protagonis satu obsesi, bias emosional, keputusan egois, atau sifat keras kepala—"tahu salah tapi tetap dilakukan" tanpa langsung bertobat atau berdamai dalam satu paragraf membuatnya terasa hidup; terlalu waras, sopan secara moral, dan kalkulatif = terasa seperti buatan AI (rujuk skill `human-novel-writing`)
- **Busur Perkembangan**: Bagaimana sifat dan pola pikirnya berubah dari awal hingga akhir (bukan sekadar makin kuat)
- **Kecocokan Keunggulan Khusus Tokoh Utama**: Sinergi antara kepribadian dan keunggulan khusus tokoh utama miliknya (rujuk skill `goldfinger` / `references/goldfinger-types.md`)

### Perancangan Antagonis
- **Bobot Kekuatan Sepadan**: Antagonis harus cukup kuat dan cerdik agar kemenangan protagonis terasa berbobot
- **Motivasi Masuk Akal**: Antagonis punya logikanya sendiri, bukan jahat tanpa sebab
- **Nilai Tamparan Balik**: Makin sombong atau tinggi posisinya, makin nikmat saat ditampar balik (rujuk `references/trope-library.md`)
- **Eskalasi Bertahap**: Antagonis kecil → antagonis menengah → bos besar, naik tingkat perlahan

### Tokoh Pendukung / Pasangan Tokoh
- Tokoh pendukung harus punya fungsi (penggerak plot / pembanding / pencair suasana) sekaligus **agenda atau subalur aktif di luar orbit protagonis**, jangan hanya menunggu di panggung sebagai alat plot
- Pasangan tokoh butuh "ketegangan relasi": kesalahpahaman / jurang status / ritme saling mendekat

## Output: Kartu Tokoh
```
【Nama】 + Ciri khas satu kalimat
【Identitas】 Identitas awal → Identitas asli / Identitas akhir
【Sifat】 3 kata kunci + 1 sifat kontras
【Keinginan Inti】 Apa yang sebenarnya paling dia inginkan
【Keunggulan Khusus Tokoh Utama / Kemampuan】
【Busur Perkembangan】 Kondisi awal → Kondisi akhir
【Kaitan dengan Alur Utama】
【Jejaring Relasi】 Hubungan dan ketegangan dengan tokoh utama lainnya
【Sidik Jari Bahasa】 Gaya bicara / kebiasaan ucapan / preferensi panjang kalimat / kosakata khas / hal yang tak akan diucapkan
【Kutipan Khas】 1–2 kalimat (mencerminkan sifat + sidik jari bahasa)
```

> **Sidik Jari Bahasa (`speech_profile`)**: Catat satu kartu untuk tiap tokoh penting—kasar/santun/tajam, kebiasaan kata, panjang kalimat, kata favorit atau kata terlarang. Ini penawar penyakit "semua tokoh bersuara sama" di pertengahan-akhir cerita panjang: cek dan terapkan sebelum menulis dialog (pakai skill `dialogue`), lalu simpan di arsip tokoh (`characters/`).

## Konsistensi
- Setelah merancang, simpan sebagai arsip tokoh (beserta sidik jari bahasa) dan rujuk saat menulis naskah agar terhindar dari OOC dan gaya bicara seragam.
- Untuk serial panjang, gunakan `review` untuk memeriksa daya tahan tokoh dan `continuity` untuk memverifikasi status serta tindakan tokoh tidak saling bertabrakan.

## Langkah Berikutnya
Tokoh siap → gunakan `outline` untuk memasukkan busur tokoh ke plot; gunakan `expand` untuk menghidupkan "suara" tokoh dalam adegan.
