---
name: annotate
description: Anotasi teks dan visualisasi ritme untuk web novel. Gunakan saat pengguna ingin menandai posisi hook, momen pemuas (payoff), klimaks, adegan tamparan balik (face-slap), dan foreshadowing di dalam naskah, melihat distribusi ritme satu bab, memeriksa kepadatan momen pemuas, atau menandai dan menyarankan kata penguat (modifier yang sering dipakai fiksi cepat penuh aksi). Menghasilkan teks bertanda ditambah tabel data ritme agar penulis bisa melihat data secara langsung.
---

# Anotasi Teks & Visualisasi Ritme (annotate)

"Rontgen" satu bab naskah: di mana hook-nya, ada berapa momen pemuas, paragraf mana klimaksnya, dan apakah kata penguatnya sudah cukup. Membuat penulis **langsung melihat data ritmenya sekilas**.

## Kapan Digunakan
- Ingin mengecek "apakah bab ini cukup memuaskan, di mana hook-nya, apakah ritmenya pas?"
- Menandai/memeriksa kata penguat ("bumbu" khas fiksi cepat yang memuaskan)
- Pemeriksaan visual untuk satu bab sebelum dipublikasikan
- Perbedaan dengan `review`: `review` adalah diagnosis makro lima dimensi untuk satu volume/buku; `annotate` adalah **anotasi mikro paragraf demi paragraf untuk satu bab**

## Alur Kerja

### Langkah 1: Anotasi per Paragraf (Output Teks Bertanda)
Tandai naskah pengguna per paragraf dengan menyisipkan label di dalam baris:
- `【Hook】` Hook (hook pembuka / hook akhir bab / ketegangan paragraf)
- `【Puas】` Momen pemuas / payoff (serangan balik / tamparan balik / dominasi mutlak, dll., rujuk `references/trope-library.md`)
- `【Klimaks】` Puncak emosi bab ini
- `【Tampar】` Adegan tamparan balik (tandai 4 ketukan: ejekan / hening / penghancuran / reaksi penonton)
- `【Petunjuk】` Penanaman foreshadowing
- `【Penguat】` Kata penguat (tandai kata penguat / kata reaksi penonton yang sudah dipakai, rujuk `references/xiushi-ci.md`)
- `【Jeda】` Paragraf pelonggaran ritme

### Langkah 2: Output Tabel Data Ritme
```
【Tabel Pemeriksaan Bab Ini】
Jumlah kata: ____
Hook: Hook pembuka ✓/✗  Hook akhir bab ✓/✗  Ketegangan paragraf __ buah
Momen pemuas: __ buah (Jenis: tamparan balik/serangan balik/…) | Evaluasi kepadatan: Memenuhi target / Kurang (sesuai platform)
Klimaks: Di paragraf __ | Intensitas emosi: __/5
4 ketukan tamparan balik: Ejekan __ Hening __ Penghancuran __ Penonton __ (tandai yang kurang)
Kata penguat: Kata penguat __ Reaksi penonton __ | Kepadatan: Pas / Kurang / Berlebihan (berminyak)
Foreshadowing: Ditanam __ buah  Dilunasi __ buah
Kurva ritme: Tegang–Longgar–Tegang, apakah terasa bernapas
Nuansa AI (cek kasar): Ada kejanggalan pada kepadatan perumpamaan / kalimat identik berurutan / variasi panjang kalimat → untuk skor kuantitatif pakai `aidetect`
```

### Langkah 3: Berikan Saran Perbaikan
- Paragraf yang sepi momen pemuas → sarankan apa yang perlu ditambah (tunjuk ke paragrafnya)
- Tamparan balik kurang ketukan "penonton" → sarankan kata reaksi penonton (beri 2–3 opsi, rujuk `xiushi-ci.md`)
- Kalimat momen pemuas yang kurang kata penguat → sarankan kata apa yang cocok ditambahkan di kalimat mana
- Paragraf yang kelebihan kata penguat → sarankan memangkas hingga 2–3 saja (hindari kesan berlebihan/nuansa AI)
- Akhir bab terasa datar → sarankan jenis hook akhir bab yang lebih menggigit (rujuk `hook-library.md`)

## Prinsip
- Anotasi harus **menyentuh hingga paragraf/kalimat**, jangan mengambang.
- Saran kata penguat mengikuti prinsip "pakai secara hemat, fokus di puncak, bedakan per kanal" (lihat `references/xiushi-ci.md`).
- Nilai kepadatan sesuai platform: Fanqie harus rapat, Qidian boleh lebih longgar (rujuk `references/platform-profiles.md`).
- Kanal pria menekankan kata penguat yang "ganas/puas/membakar" dan reaksi penonton; kanal wanita menekankan gestur dan kata emosi.

## Langkah Berikutnya
Ikuti hasil anotasi → pakai `expand` untuk menulis ulang bagian lemah, `shuangdian` untuk menambah tamparan balik, `human-novel-writing` untuk membersihkan kata penguat berlebih; untuk skor kuantitatif nuansa AI + pemetaan lokasi → `aidetect`.
