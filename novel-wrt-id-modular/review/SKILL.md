---
name: review
description: "Peninjauan naskah web novel dan diagnosis retensi pembaca. Gunakan saat pengguna ingin mereview draft, mencari celah plot, mengecek apakah foreshadowing sudah terbayar, memastikan konsistensi tokoh, menilai kepadatan momen pemuas, atau mengetahui 'mengapa pembaca kabur / mengapa bab ini gagal menahan pembaca.' Menghasilkan laporan diagnosis berbasis data dan saran revisi yang siap dieksekusi."
---

# Review Naskah & Diagnosis Retensi Pembaca (review)

Pastikan dulu janji pembaca dan preferensi penulis sesuai dengan genre yang ditulis. Evaluasi progres cerita *slow-burn* melalui pergeseran hubungan, misteri psikologis melalui bukti dan sudut pandang (POV), dan fantasi progresi melalui kemajuan yang terlihat jelas. Kepatuhan platform diverifikasi secara terpisah.

Bukan sekadar mencari kesalahan, melainkan mendiagnosis naskah dari sudut pandang **retensi pembaca** dan memberikan saran perbaikan yang bisa langsung diterapkan. Inilah keunggulan utama plugin ini dibanding alat bantu menulis biasa.

## Kapan Digunakan
- Mereview satu bab / satu jilid / seluruh buku
- Mengecek celah plot, *foreshadowing* terputus, atau tokoh OOC
- Mendiagnosis penyebab turunnya rasio pembaca lanjut / rasio tamat
- Pemeriksaan kesehatan naskah sebelum terbit

## Diagnosis Enam Dimensi

### 1. Diagnosis Hook (Menahan Pembaca)
- Apakah 3 kalimat pembuka langsung membangun krisis atau kontras?
- Apakah setiap bab memiliki *hook* penutup bab yang efektif? Tandai bab yang "berakhir datar" (rujuk `references/hook-library.md`)
- Apakah *hook* kuat sudah dipasang tepat sebelum bab berbayar/terkunci?

### 2. Diagnosis Momen Pemuas (Baca Lanjut)
- Apakah kepadatan momen pemuas cocok dengan platform sasaran? (Setiap bab untuk platform bertempo cepat, minimal setiap 3 bab untuk gaya *slow-burn*; rujuk `references/platform-profiles.md`)
- Tandai deretan bab yang mengalami "kekeringan momen pemuas"
- Apakah momen pemuas hanya berulang di level yang sama tanpa eskalasi? (Rujuk rantai eskalasi di `references/trope-library.md`)
- Apakah empat *beat* adegan pembuktian/pembalikan lengkap (terutama apakah *beat* "reaksi saksi/penonton" terlewat)?

### 3. Diagnosis Foreshadowing (Mencegah Ending Rusak)
- Daftar semua *foreshadowing* yang sudah ditanam → tandai: Terbayar / Menunggu / Diduga Terlupakan
- Tandai "lubang yang digali tapi belum ditutup" dan "pengaturan yang mendadak muncul tanpa ancang-ancang"

### 4. Diagnosis Tokoh (Konsistensi)
- Apakah ucapan dan tindakan tokoh konsisten dari awal hingga akhir tanpa OOC?
- Apakah tokoh utama punya inisiatif sendiri (atau hanya diseret oleh keunggulan khusus tokoh utama)?
- Apakah kekuatan antagonis cukup untuk membuat kemenangan tokoh utama terasa layak?

### 5. Diagnosis Pacing (Napas Cerita)
- Apakah terus-terusan tegang atau terus-terusan datar?
- Apakah ada jeda santai setelah ketegangan/pembuktian, lalu kembali menegang setelahnya?

### 6. Diagnosis Rasa Manusia / Kehilangan Kendali & Geometri Naratif (Terasa ditulis manusia asli?)
- Apakah emosi terlalu "rata/seimbang" (semua bereaksi wajar, tidak ada yang benar-benar lepas kendali, obsesif, atau kesakitan)?
- Apakah konflik terlalu "bersih" (salah paham → klarifikasi → damai, kurang eskalasi yang makin berantakan)?
- Apakah kalimat terlalu "mulus" (tanpa variasi panjang-pendek, jeda, atau ungkapan terputus)?
- Apakah tokoh terlalu "normal" (tidak ada tindakan irasional seperti "tahu salah tetap dilakukan" / nekat)?
- Apakah nada terlalu "netral" (tidak ada bias atau sudut pandang personal)?
- **Audit Makro StoryScope (Anti-Konvergensi AI):**
  - *Jejaring Subalur:* Apakah cerita terjebak di jalur tunggal tanpa subalur independen yang memotong atau memengaruhi alur utama?
  - *Kompleksitas Waktu:* Apakah urutan kejadian 100% datar kronologis tanpa elipsis adegan, *flashback* fungsional, atau penyingkapan tertunda?
  - *Tema Implisit:* Apakah narator atau tokoh menyimpulkan pesan moral/tema secara blak-blakan (*over-explaining*)?
  - *Ambiguitas & Residu:* Apakah penyelesaian terlalu rapi dan adil tanpa residu biaya emosional atau pertanyaan menggantung (sesuaikan bobot dengan jenis genre: web novel komersial tetap utamakan *payoff* tegas, sedangkan fiksi umum/sastra dorong ambiguitas lebih kuat)?
  - *Jebakan Sensasi Tubuh & Sidik Jari Model:* Apakah emosi melulu ditunjukkan lewat gejala fisik klise (*dada sesak, napas tertahan, keringat dingin*), atau muncul bias khas model seperti eskalasi datar dengan epilog penenang, *dream sequence* berlebih, rumor serba guna, serta tumpukan deskripsi fisik luar?
- Uji satu kalimat: Apakah bacaannya lebih mirip **buku panduan** atau **catatan emosi**? Jika terlalu mirip buku panduan → pakai skill `human-novel-writing` untuk menghidupkan prosa organik, variasi emosi, dan menghilangkan pola mekanis AI (rujuk `references/human-texture.md`).
- Jika ingin **kuantifikasi** hingga "Indeks Aroma AI X/10 + kalimat mana saja yang mengurangi poin" → pakai `aidetect` (kepadatan metafora / pola kalimat berulang beruntun / fluktuasi panjang kalimat / sebaran paragraf / pengulangan kata emosi tinggi; lihat `references/ai-detector.md`).

## Output: Laporan Diagnosis
```markdown
### Skor Keseluruhan
Nilai Hook / Daya Tarik Lanjut / Koherensi + kesimpulan satu kalimat

### Prediksi Baca Lanjut
Tiga bab pertama: konflik / ketegangan / daya ingat tokoh / kontras → apakah pembaca akan lanjut (Tinggi / Sedang / Rendah + alasan)

### Masalah Fatal
1–3 poin yang paling merusak performa (urut berdasarkan prioritas)

### Hook
Bab mana yang penutupnya datar → cara memperbaiki

### Momen Pemuas
Bagian mana yang kosong / tidak naik kelas → cara melengkapi

### Foreshadowing
Daftar tunggu bayar + benang yang diduga terlupakan

### Tokoh
Masalah OOC atau kekuatan antagonis

### Pacing
Bagian mana yang perlu dilonggarkan / dikencangkan

### Rasa Manusia & Geometri Naratif
Subalur / variasi waktu / tema implisit / residu ambiguitas / bebas sensasi tubuh klise & sidik jari model

### Prioritas Revisi
Bagian mana yang paling cepat mendongkrak hasil jika diperbaiki dulu
```

## Prinsip
- Diagnosis harus **spesifik hingga ke bab/paragraf**, tanpa omong kosong.
- Setiap masalah wajib disertai **cara revisi yang bisa dieksekusi**, bukan sekadar menunjuk kesalahan.
- Urutkan prioritas: perbaiki dulu yang paling memengaruhi retensi pembaca.

## Langkah Selanjutnya
Berdasarkan laporan → gunakan `expand` untuk menulis ulang bab bermasalah, `shuangdian` untuk menambah momen pemuas, dan `hook` untuk memperbaiki *hook*.
> Skill ini menggunakan sudut pandang **retensi pembaca** (*hook* / momen pemuas / baca lanjut). Untuk pemeriksaan mendalam **dapur penulis** agar pengaturan tidak bertabrakan (tindakan / sebab-akibat / sumber daya / identitas / luka / skala kekuatan / linimasa) → gunakan `continuity`; untuk skor kuantitatif aroma AI → gunakan `aidetect`.
