---
name: aidetect
description: Deteksi dan penilaian kuantitatif nuansa AI dalam web novel. Gunakan saat pengguna ingin memberi "skor nuansa AI" pada teks, mengetahui "kalimat mana yang bermasalah", memeriksa kepadatan metafora/perumpamaan, pola kalimat identik berurutan, variasi panjang kalimat, distribusi paragraf, pengulangan kata emosi berfrekuensi tinggi, penumpukan kata ekstrem, atau memetakan area terparah sebelum merevisi. Menghasilkan indeks nuansa AI (0–10), pengukuran delapan indikator, dan daftar lokasi pengurangan skor.
---

# Detektor Kuantitatif Nuansa AI (aidetect)

`human-novel-writing` memberi tahu "cara memperbaikinya", sedangkan skill ini memberi tahu "**seberapa parah, di poin mana nilai dikurangi, dan di kalimat ke berapa masalahnya**". Mengubah kesan "rasanya agak seperti AI" menjadi diagnosis terukur: **Indeks Nuansa AI 7.2/10, pengurangan skor pada kepadatan perumpamaan dan pola kalimat identik berurutan, lihat daftar lokasi.**

## Kapan Digunakan
- Ingin memberi "skor nuansa AI" pada satu bagian atau satu bab naskah
- Memetakan area terparah nuansa AI sebelum menyunting agar bisa memotong sesuai prioritas
- Membandingkan secara kuantitatif seberapa turun nuansa AI "sebelum vs sesudah" revisi
- Pembagian kerja dengan skill terkait:
  - `aidetect`: **Deteksi kuantitatif + skor + pemetaan lokasi** (menghasilkan diagnosis)
  - `human-novel-writing`: Perbaikan permukaan (majas/tanda baca/pengulangan/kata ekstrem) dan sentuhan manusiawi mendalam (kesan lepas kendali/irasionalitas/alur tidak tertutup rapat)
  - `annotate`: Visualisasi ritme satu bab (hook/momen pemuas/kata penguat)
  - `review`: Diagnosis retensi pembaca lima dimensi untuk satu volume penuh

## Dua Belas Indikator Kuantitatif (detail di `references/ai-detector.md`)
1. **Kepadatan Perumpamaan** ≤3 per 1.000 kata dan tidak berturut-turut ("bagaikan… laksana… seolah…" tiga kali beruntun = polusi)
2. **Paralelisme / Tiga Serangkai** ≤1 tempat/bab ("bukan A, bukan B, melainkan C")
3. **Pola Kalimat Identik Berurutan** ≤2 kalimat (3+ kalimat "subjek + aksi" berturut-turut memicu peringatan)
4. **Variasi Panjang Kalimat** Panjang/pendek dalam satu paragraf ≥3 kali lipat; harus ada kalimat pendek patah dan kalimat panjang
5. **Distribusi Paragraf** Paragraf panjang dan pendek berselang-seling; hindari semua panjang, semua pendek, atau sejajar simetris
6. **Pengulangan Kata Emosi Tinggi** Terkejut / pupil menyempit / hati bergetar… masing-masing ≤1 per bab
7. **Kata Ekstrem** Sangat / amat / seketika / mendadak… hapus 90%, ≤2–3 per 1.000 kata
8. **Kata Transisi / Klimaks Hampa / Salah Tanda Baca** Namun / sementara itu…, `...` / titik dipakai menggantikan koma perincian
9. **Kalimat Ringkasan / Kepadatan Tell** "Saat itu dia mengerti…" "Dia sangat sedih" → show ≫ tell (perbaikan khusus pakai `emotion`)
10. **Rasio Aksi / Dialog / Batin / Eksposisi** Cegah "batin 80%"; batin + eksposisi jangan melebihi setengah
11. **Audit Deskripsi Lingkungan** Lingkungan ÷ progres; 500 kata langit biru dan awan putih tanpa memajukan plot = basa-basi
12. **Friksi Baca** Penumpukan paragraf panjang, lingkungan, kilas balik, atau penjelasan berturut-turut → membuat pembaca ponsel kabur

> ⚠️ Ini adalah **aturan heuristik perkiraan**, bukan hitungan kata demi kata yang kaku: pindai untuk memperkirakan frekuensi per 1.000 kata, cari rentetan berurutan, dan pilih titik terpadat. Fokus pada **pemetaan lokasi + tren**.

## Indeks Nuansa AI (0–10, makin tinggi makin kental = makin wajib direvisi)
Pola kalimat identik berurutan dan variasi panjang kalimat memiliki bobot tertinggi (paling merusak rasa manusiawi). Kategori:
- **0–3 Seperti Manusia**: Sedikit cacat wajar, siap terbit
- **4–6 Setengah Jadi**: Masih ada jejak mesin, perbaiki poin prioritas sesuai lokasi
- **7–10 Kental Nuansa AI**: Terlihat palsu sekilas; jalankan satu bab lewat `human-novel-writing`

## Output: Laporan Pemindaian Kuantitatif
```
【Pemindaian Kuantitatif Nuansa AI · Bab N / Cuplikan】
Jumlah kata: __  Indeks Nuansa AI: __/10  Kesimpulan satu kalimat: ...

Indikator (Aktual vs Ambang Batas): Kepadatan perumpamaan / Kalimat identik berurutan / Variasi panjang kalimat / Distribusi paragraf /
Kata emosi tinggi / Kata ekstrem / Paralelisme tiga serangkai / Transisi-klimaks-tanda baca — tiap poin ✓/⚠/✗

【Lokasi Pengurangan Skor】 (sampai kalimat/paragraf)
① Paragraf _: "kalimat asli" → 4 kalimat subjek+aksi berturut-turut → cara perbaiki
② Paragraf _: "bagaikan… laksana… seolah…" → tiga perumpamaan beruntun → hapus dua
【Prioritas Perbaikan】 Tangani 1–2 item dengan pengurangan skor AI tertinggi terlebih dahulu
```

## Prinsip
- **Petakan lokasi dulu baru beri skor**: Skor berfungsi menunjuk "bagian mana yang harus diubah", bukan sekadar memberi nilai.
- **Sesuaikan dengan platform**: Platform seperti Fanqie memang memakai kalimat pendek dan ritme cepat—kalimat pendek yang rapat ≠ AI; kuncinya adalah **apakah ada variasi, serta selingan kalimat patah dan kalimat panjang**.
- **Hanya mendiagnosis, jangan menulis ulang**: Setelah laporan keluar, serahkan eksekusi revisi ke `human-novel-writing`/`emotion`.

## Sinergi
- Perbaikan permukaan & sentuhan manusiawi → `human-novel-writing`
- Ritme kalimat → `references/sentence-rhythm.md`
- Tampilkan emosi lewat aksi → `emotion` (`references/show-emotion.md`)
