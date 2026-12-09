---
name: trends
description: "Riset real-time tren dan selera pembaca platform novel serta web novel Indonesia (Wattpad, KBM, Cabaca, Fizzo, Karyakarsa, GoodNovel). Gunakan saat pengguna ingin mengetahui genre, tag populer, pola peringkat atas, atau preferensi pembaca terkini di ekosistem platform Indonesia maupun regional, atau ingin melakukan riset pasar sebelum menentukan topik untuk mengejar tren. Mengutamakan pencarian web untuk menarik data terbaru dan memberikan saran topik/tag yang bisa langsung dieksekusi."
---

# Riset Tren Platform (trends)

Webnovel adalah bisnis yang mengikuti gelombang tren. Skill ini menarik data **apa yang sedang populer saat ini** di tiap platform untuk membantu penulis memilih genre yang tepat dan memasang tag yang akurat.

## ⚠️ Catatan Aktualitas Data
Selera platform cepat berubah, sehingga skill ini **mengutamakan pencarian web (WebSearch) untuk mengambil data terbaru**; jika lingkungan tidak memiliki akses internet, berikan analisis *evergreen* berdasarkan `references/platform-profiles.md` dan cantumkan peringatan jelas: "Bukan data real-time, disarankan verifikasi online."

## Kapan Digunakan
- Riset pasar sebelum membuka buku baru ("Apa yang sedang tren di Fizzo/Wattpad/KBM sekarang?")
- Mengecek tag populer / genre / daftar peringkat terkini suatu platform Indonesia
- Mengejar gelombang tren atau mencari ceruk *blue ocean*
- Ingin tahu perubahan selera pembaca di suatu platform belakangan ini

## Alur Kerja

### Langkah 1: Tentukan Cakupan
Pastikan: Platform mana (**Wattpad / KBM App / Cabaca / Fizzo / Karyakarsa / GoodNovel**)? Segmen pembaca apa (aksi-progresi / romansa-relasi / misteri-horor / umum)? Ingin tren genre, tag populer, atau daftar peringkat?
(Fizzo & GoodNovel kuat di web novel serial dengan *pacing* cepat dan *hook* intens; KBM App & Karyakarsa condong ke cerita relasional/keluarga/romansa dengan monetisasi bab berbayar; Cabaca mengedepankan kurasi editorial rapi; Wattpad kuat di fiksi remaja, romansa, dan fantasi berbasis komunitas—rujuk `references/platform-profiles.md`)

### Langkah 2: Riset Web Langsung
Cari dengan WebSearch (contoh kueri):
- `"<Platform> Indonesia genre populer <tahun bulan saat ini>"`
- `"<Platform> daftar cerita terpopuler / naik daun <bulan saat ini>"`
- `"<Platform> tag populer novel <tahun saat ini>"`
- `"tren genre web novel Indonesia <kuartal saat ini>"`
Gabungkan beberapa hasil, hapus duplikat, dan cantumkan waktu informasinya.

### Langkah 3: Keluarkan Laporan Tren
```
【Platform + Segmen + Waktu Riset】
【Genre Populer Saat Ini】Top 5 (+ komentar singkat: masih layak masuk / sudah red ocean)
【Tag Populer】Daftar tag siap pakai (urut berdasarkan popularitas)
【Pola Peringkat Atas】Pola keunggulan khusus tokoh utama / momen pemuas yang sering masuk peringkat
【Perubahan Selera Pembaca】Apa yang sedang diburu dan apa yang mulai membosankan
【Saran Blue Ocean】Sub-ceruk dengan persaingan lebih kecil namun ada permintaan
【Saran Topik】2–3 arah cerita yang bisa ditulis mengikuti tren
【Sumber Data + Aktualitas】(cantumkan sumber; tandai non-resmi / potensi jeda waktu)
```

### Langkah 4: Hubungkan ke Penentuan Topik
Umpankan kesimpulan tren ke `idea` untuk menghasilkan konsep spesifik, dan ke `submission` untuk memilih tag yang tepat.

## Membuatnya "Update Harian" (Otomatisasi)
Plugin statis tidak memperbarui datanya sendiri, namun Anda bisa membuatnya berjalan otomatis setiap hari:
- Gunakan fitur jadwal/otomatisasi agen AI Anda, misalnya menjalankan skill ini setiap pagi untuk mengecek tren suatu platform (lihat `/schedule` atau fitur penjadwalan yang tersedia).
- Atau penulis menjalankannya secara manual seminggu sekali dan mencatatnya ke dalam *book-bible* untuk dipantau.

## Prinsip
- **Wajib cantumkan waktu dan sumber data**—tren webnovel sangat cepat basi.
- Bedakan antara "gelombang yang masih bisa dimasuki" dan "genre yang sudah jenuh (*red ocean*)", jangan biarkan penulis masuk di ekor tren.
- Selera tiap platform berbeda (misalnya pembaca Wattpad dan Cabaca vs. Fizzo, GoodNovel, KBM App, atau Karyakarsa)—nilai secara terpisah.

## Langkah Selanjutnya
Tren sudah jelas → kunci topik dengan `idea`, dan pasangkan tag dengan `submission`.
