---
name: dialogue
description: Dialog dan dialog ikonik untuk web novel. Gunakan saat pengguna ingin menulis atau merevisi dialog, merancang kutipan ikonik untuk adegan berkesan, menulis dialog tamparan balik atau pamer kekuatan, dialog menyayat hati atau manis romantis, mengeluhkan "dialog terlalu kaku / terlalu baku / seperti AI / semua tokoh bersuara sama", atau ingin memberi ciri khas suara berbeda pada tiap tokoh. Menghasilkan dialog lisan yang punya makna tersirat dan sesuai suara masing-masing tokoh.
---

# Dialog & Kalimat Ikonik (dialogue)

Dialog adalah celah terbesar munculnya "nuansa AI", sekaligus inti dari adegan ikonik web novel. Dialog AI terdengar seperti pernyataan tertulis, sedangkan dialog web novel harus terasa seperti adu lidah manusia sungguhan.

## Kapan Digunakan
- Menulis satu adegan dialog / merevisi dialog yang kaku
- Merancang kutipan emas dan dialog adegan ikonik
- Menulis dialog tamparan balik / pamer kekuatan / antagonis / menguras emosi / manis romantis
- "Dialog terlalu baku / seperti AI / semua tokoh nadanya sama"
- Membuat cara bicara antartokoh mudah dibedakan

## Alur Kerja

### A. Menulis / Merevisi Dialog
1. Pastikan: siapa bicara dengan siapa, apa situasinya, apa tujuannya (mendorong plot / menonjolkan sifat / membangun ketegangan)
2. Tulis mengikuti 5 prinsip dialog bagus (muat `references/dialogue-library.md`): lisan, ada makna tersirat, sesuai suara tokoh, menyisakan ruang jeda, setiap kalimat punya fungsi
3. **Hilangkan nada dialog AI**: hapus pengulangan info/pembacaan aturan dunia, pecah kalimat panjang, ganti "katanya dengan marah" dengan aksi fisik, bedakan pola kalimat antartokoh, tambahkan subteks

### B. Merancang Dialog Khusus Sesuai Jenis
Ambil pola dari pustaka dialog sesuai kebutuhan (tamparan balik / pamer kekuatan / antagonis / menyayat hati / manis / keseharian):
- **Tamparan balik**: Makin singkat makin menohok + reaksi penonton ("Cuma segini?")
- **Pamer kekuatan**: Jangan menjelaskan—makin datar nadanya, makin mengintimidasi
- **Antagonis**: Ancaman yang santun dan berkelas adalah yang paling mengerikan
- **Emosi kanal wanita**: Menahan diri lebih menyakitkan daripada berteriak; sembunyikan rasa dalam detail kecil

### C. Merancang Kutipan Emas
Harus layak "di-screenshot dan disebarkan": singkat + tajam + punya kontras atau makna dalam. Satu dua kalimat per bab sudah cukup, jangan dipaksakan.

### D. Pembedaan Suara Tokoh (Sidik Jari Bahasa `speech_profile`)
Tetapkan satu **sidik jari bahasa** untuk tiap tokoh utama: gaya (kasar / santun / tajam) + kebiasaan ucapan + preferensi panjang kalimat + kosakata favorit + kata yang pantang diucapkan. Pastikan pembaca tahu siapa yang bicara meski tanpa tag dialog.
- Uji mandiri tiap kalimat: "**Apakah HANYA tokoh ini yang akan mengucapkannya seperti ini?**"
- Sebelum menulis dialog, buka sidik jari bahasa tokoh tersebut lalu **suntikkan sebagai acuan**; simpan di arsip tokoh (`characters/`), dibuat oleh skill `character`.
- **Sangat penting untuk serial panjang**: Di bagian akhir paling rawan "semua tokoh merosot jadi satu suara"—lakukan pengecekan acak tiap beberapa volume dengan `continuity` untuk memastikan tiap suara tetap terjaga.

## Output
- Berikan langsung dialog/ucapannya, sertakan perbandingan "Sebelum vs Sesudah" bila perlu
- Saat merancang dialog, jelaskan: makna tersirat apa yang dipakai dan sifat tokoh apa yang tercermin
- Jangan bergantung pada kata keterangan cara berlebihan seperti "dengan marah/gembira"; andalkan isi kalimat itu sendiri + aksi fisik
- **Gunakan tanda kutip ganda `""`** (kutipan bertingkat memakai kutip tunggal `''`) sesuai kaidah tanda baca bahasa Indonesia, dan hindari simbol dekoratif atau tanda kutip lurus yang tidak konsisten

## Prinsip
- **Lisan > Baku**: "Cuma segini?" jauh lebih kuat daripada "Kekuatanmu hanya sebatas ini saja."
- **Tersirat > Blak-blakan**: Kalimat yang menyimpan maksud di balik kata menciptakan ketegangan.
- **Ruang Jeda > Menjelaskan Tuntas**: Jangan mengurai seluruh emosi sampai habis, dan jangan memaksakan dialog selalu berujung klarifikasi rapi atau pengucapan tema secara blak-blakan (biarkan kesalahpahaman, pengelakan, dan agenda terpisah tetap menggantung bila sesuai karakter).
- **Satu Tokoh Satu Suara**: Basmi penyakit "semua tokoh satu nada".
- Kutipan emas harus jarang dan tajam; terlalu banyak terkesan dibuat-buat.

## Contoh Perbandingan
- ❌ "Aku merasa sangat marah dan kecewa atas pengkhianatanmu." → ✅ "...Baiklah." (Berbalik pergi; keheningan lebih menusuk)
- ❌ "Kekuatanku jauh melampaui dirimu." → ✅ "Cuma segini?"

## Langkah Berikutnya
Masukkan dialog ke naskah → `expand`; keseluruhan teks masih berbau AI → `human-novel-writing`; struktur adegan tamparan balik → `shuangdian`.
