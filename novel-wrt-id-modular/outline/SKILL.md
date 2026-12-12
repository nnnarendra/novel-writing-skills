---
name: outline
description: "Perancangan outline web novel. Gunakan saat pengguna ingin menyusun outline novel, kerangka jilid, atau kerangka rinci per bab, merencanakan plot utama dan subalur, merancang foreshadowing, atau mengatur pacing cerita. Menghasilkan struktur berlapis dari arsitektur seluruh buku hingga rincian per bab, menjaga koherensi jangka panjang dan ritme momen pemuas."
---

# Perancangan Outline (outline)

Kembangkan topik menjadi outline berlapis yang siap dieksekusi, sehingga serial panjang tidak pernah merusak pengaturan dunia atau kehabisan momen pemuas.

## Kapan Digunakan
- Pengguna membutuhkan outline seluruh buku / kerangka per jilid / kerangka rinci per bab
- Merencanakan plot utama, subalur, dan *foreshadowing*
- Pengaturan sudah ada dan perlu menyusun *pacing* cerita

> Parameter "Platform + Kanal + Genre" dapat disertakan langsung, misalnya `/webnovel:outline [Platform] [Kanal] [Genre]`, yang memanggil `references/platform-profiles.md` (*pacing*) + `genre-library.md` (*trope* genre) + `channel-guide.md` (logika kanal).

## Struktur Outline Tiga Lapis

### Lapisan 1: Plot Utama Seluruh Buku (Kerangka Tulang Punggung Cerita)
- **Perencanaan Panjang Cerita**: Tentukan tingkatan dulu (cerpen / novelet / novel panjang) dan target total kata → hitung jumlah jilid/bab (standar web novel Indonesia: **1.100–2.000 kata per bab**; total kata ÷ kata per bab ≈ jumlah bab, pecah jilid setiap 250 ribu–350 ribu kata; rujuk `references/length-standards.md`)
- **Konflik Inti**: Konflik utama yang membentang sepanjang buku (Tokoh utama vs. apa)
- **Arc Pertumbuhan**: Lompatan kekuatan/pola pikir tokoh utama dari A ke Z (bertahap); sekaligus tetapkan **sistem kekuatan / skala konflik** (simpan di arsip untuk mencegah lonjakan kekuatan tak masuk akal; lihat `project-memory.md`)
- **Perencanaan Klimaks Besar**: Satu klimaks level jilid setiap 100 ribu–200 ribu kata (pengungkapan identitas / pembalikan faksi / pembuktian di hadapan lawan besar)
- **Akhir Cerita (Endgame)**: Gambaran penutup + jawaban atas misteri utama plot (untuk fiksi reguler/sastra, boleh sengaja menyisakan residu ambiguitas alih-alih penutup yang serba manis)
- **Peta Subalur Independen (*Anti-Single-Track*)**: Rencanakan minimal 1–2 subalur tokoh pendukung/faksi yang berjalan mandiri dan sewaktu-waktu memotong atau memperkeruh plot utama (menghindari pola AI yang ~79% hanya memakai satu jalur plot lurus)
- **Tabel Induk Foreshadowing**: ID + bab penanaman → bab pembayaran + tingkat kepentingan (ini kunci mencegah *ending* berantakan)

### Lapisan 2: Kerangka Jilid (Tiap Jilid = Satu Siklus Momen Pemuas Utuh)
Untuk setiap jilid, berikan:
- Tema jilid + musuh/target utama jilid ini
- *Hook* masuk jilid + klimaks penutup jilid
- Rantai momen pemuas jilid ini (rujuk `references/trope-library.md`)
- Tangga perkembangan keunggulan khusus tokoh utama pada jilid ini (rujuk `references/goldfinger-types.md`)
- *Foreshadowing* yang ditanam / dibayar

### Lapisan 3: Outline Bab (Cetak Biru Satu Bab)
Untuk setiap bab, berikan:
- Ringkasan plot satu kalimat
- **Target / Hambatan / Hasil / Harga yang Dibayar** (mencegah jalan di tempat): apa yang ingin dilakukan tokoh utama di bab ini, di mana tersendatnya, berhasil atau gagal, dan pengorbanan apa yang dibayar—status setiap bab harus **maju atau bergeser**, tidak boleh "sekadar mengobrol satu bab tanpa ada kejadian apa-apa"
- Momen pemuas / *hook* bab ini (untuk *hook* akhir bab, rujuk `references/hook-library.md`)
- Tokoh yang muncul + item kunci
- Kaitan dengan plot utama / *foreshadowing*
- Target jumlah kata (standar web novel Indonesia **1.100–2.000 kata per bab**, atau sesuaikan dengan platform pada `references/platform-profiles.md`)

## Alur Kerja
1. Pastikan lapisan mana yang ingin dibuat (seluruh buku / jilid tertentu / beberapa bab). Jika info prasyarat kurang, tanyakan dulu atau ambil dari hasil `idea`.
2. Atur *pacing* sesuai platform sasaran: platform bertempo cepat memakai momen pemuas berdensitas tinggi di setiap bab, sementara gaya *slow-burn* boleh membangun perlahan per 3 bab (rujuk `platform-profiles.md`).
3. Susun kerangka tulang punggung dulu, lalu isi detailnya, dan **tandai secara eksplisit titik tanam dan titik bayar foreshadowing**.
4. Keluarkan outline terstruktur (tabel/daftar markdown) agar pengguna bisa langsung memakai `expand` untuk menulis naskah.

## Prinsip
- **Tiga Bab Emas**: 3 bab pertama wajib memiliki rangkaian *hook* mini → konflik → klimaks kecil yang utuh; ini menentukan retensi pembaca lanjut.
- **Aliran Momen Pemuas Tidak Terputus**: Periksa apakah ada pelepasan emosi atau momen pemuas setiap 3 bab (atau di setiap bab untuk platform bertempo cepat).
- **Setiap Foreshadowing Harus Terbayar**: Setiap *hook* atau petunjuk yang ditanam harus punya rencana pembayaran di tabel induk.
- **Napas Pacing**: Setelah ketegangan (pertarungan / pembuktian), beri jeda singkat yang santai (keseharian / interaksi pasangan tokoh), lalu kencangkan lagi.
- **Anti-Konvergensi Struktural (*StoryScope*)**: Hindari rantai bab yang selalu berpola *"masalah → analisis cepat → beres bersih"*. Sesuai genre, selipkan gangguan subalur, elipsis adegan, atau konsekuensi yang belum tuntas agar cerita tidak terjebak di titik tengah rata-rata AI. Web novel komersial tetap mengutamakan kejelasan progres dan *payoff*, sedangkan fiksi umum/sastra/misteri didorong memaksimalkan kompleksitas waktu dan ambiguitas.

## Langkah Selanjutnya
Outline bab sudah siap → gunakan `expand` untuk menulis naskah; ingin memperkuat momen pemuas tertentu → gunakan `shuangdian`; cek retensi pembaca → `review`; cek konsistensi logika/linimasa/kekuatan di novel panjang → `continuity`.
> Untuk novel panjang, disarankan segera membuat arsip dengan `memory` begitu outline selesai (pengaturan / tokoh / *foreshadowing* / linimasa / skala kekuatan), dan perbarui sambil menulis untuk mencegah lupa detail di tengah serial panjang.
