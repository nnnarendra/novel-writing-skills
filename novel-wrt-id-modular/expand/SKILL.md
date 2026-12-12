---
name: expand
description: Pengembangan kerangka menjadi naskah prosa web novel. Gunakan saat pengguna ingin menulis kerangka besar atau kerangka bab menjadi teks cerita penuh, mengembangkan suatu bab, melanjutkan bab berikutnya, mengembangkan sinopsis menjadi adegan utuh, atau berkata "tulis 1.500 kata berdasarkan rincian bab ini". Menghasilkan teks web novel siap terbit sesuai standar panjang kata dan ritme platform sambil menjaga konsistensi tokoh dan foreshadowing.
---

# Pengembangan Teks Cerita (expand)

Mengubah kerangka bab menjadi naskah siap terbit dengan kendali penuh atas ritme, momen pemuas, jumlah kata, dan hook.

## Kapan Digunakan
- Menulis kerangka bab / rincian adegan menjadi isi cerita
- Mengembangkan atau melanjutkan bab tertentu
- Mengembangkan satu kalimat plot menjadi adegan penuh

## Konfirmasi Sebelum Menulis
1. **Sudut Pandang**: **Secara bawaan gunakan sudut pandang orang pertama "Aku"** (lebih imersif, terasa seperti pengalaman langsung, terutama untuk gaya tutur intim / kanal wanita / cerpen). Sebelum mulai menulis, **nyatakan dalam satu kalimat**: "Secara bawaan saya tulis dengan sudut pandang orang pertama; beri tahu jika ingin memakai orang ketiga." Jika pengguna meminta orang ketiga, ikuti. Jaga sudut pandang seragam di seluruh buku. (Rujuk `references/pov-guide.md`)
2. **Kerangka Bab / Poin Plot**: Apa yang terjadi di bab ini (jika belum ada, buat kerangka bab dulu dengan `outline`)
3. **Platform + Jumlah Kata**: Cek kepadatan per bab di `references/platform-profiles.md` (**standar web novel Indonesia adalah 1.100–2.000 kata per bab**); cek `references/length-standards.md` untuk melihat sisa jarak menuju ambang kontrak/distribusi
4. **Arsip Tokoh + Sidik Jari Bahasa**: Muat `speech_profile` tokoh yang tampil di bab ini sebagai acuan agar "suara" tokoh konsisten, tidak OOC, dan tidak seragam (lihat `skills/dialogue`, `project-memory.md` bagian 7)
5. **Sambungan Bab Sebelumnya**: Awal bab ini harus menanggapi hook penutup bab sebelumnya; untuk serial panjang, pastikan linimasa/sumber daya/luka/level kekuatan tersambung mulus (lihat `skills/continuity`)

## Kiat Penulisan

### Ritme
- **Tangkap hook pembuka**: Paragraf pertama menjawab ketegangan bab sebelumnya atau langsung masuk adegan, jangan bertele-tele
- **Progres adegan**: Selang-seling dialog + aksi + batin, hindari narasi panjang satu blok
- **Eksekusi momen pemuas**: Momen pemuas yang direncanakan di bab ini harus tersampaikan tuntas (rujuk `references/trope-library.md`), adegan tamparan balik memakai 4 ketukan "ejekan → hening → penghancuran → reaksi penonton"
- **Putus di hook akhir bab**: Tutup dengan hook akhir bab (rujuk `references/hook-library.md`)

### Gaya Bahasa
- **Kalimat pendek ritme cepat**: Web novel menghindari kalimat majemuk panjang yang berbelit; dorong cerita dengan kalimat pendek dan dialog
- **Visual konkret**: Ganti kata sifat abstrak dengan detail nyata ("Dia mengepalkan tinju hingga buku-buku jarinya memutih" alih-alih "Dia sangat marah")
- **Perankan emosi, jangan diteriakkan**: Hindari "Hatiku sangat perih / Aku amat tersiksa"; pakai mimik, gerakan, reaksi fisik, dan subteks agar pembaca merasakannya sendiri (rujuk `references/show-emotion.md`, perbaikan khusus pakai skill `emotion`)
- **Tampakkan momen pemuas di luar**: Tulis titik kepuasan pembaca secara nyata—ekspresi wajah, reaksi penonton, dan betapa malunya lawan
- **Hindari nada AI**: Jangan menumpuk paralelisme dan lirisisme kosong; setelah menulis bisa dicek dengan `human-novel-writing`
- **Tanda baca bersih**: Gunakan tanda baca standar bahasa Indonesia yang rapi. Dialog memakai **tanda kutip ganda `""`** (kutipan bertingkat memakai kutip tunggal `''`); **minimalkan tanda pisah `—`** (hanya untuk dialog yang terputus tiba-tiba, lihat `human-novel-writing`); jangan menebar simbol dekoratif seperti `✦✨◆★`, pisahkan adegan dengan baris kosong, dan tulis judul bab dengan teks polos
- **Sisakan rasa lepas kendali & ketidakrapian organik (sentuhan manusia)**: Jangan tulis terlalu rata, terlalu bersih, dan terlalu mulus—di titik kunci beri satu perilaku irasional, interupsi subalur lain, elipsis adegan (melompati proses rutin dan langsung masuk dampaknya), satu emosi yang tak terucap habis, atau satu ruang jeda yang sengaja dibiarkan terbuka agar terasa seperti "catatan emosi" bukan "buku manual". Hindari pula sidik jari khas AI seperti eskalasi datar, epilog penenang yang serba manis, *dream sequence* jalan pintas, atau pengulangan sensasi tubuh klise dan deskripsi fisik luar yang menumpuk (pendalaman pakai skill `human-novel-writing`)
- **Pola kalimat yang bernapas**: Panjang kalimat tidak seragam, pendek dan panjang berselang-seling, sesekali lempar kalimat panjang 20+ kata; pakai elipsis (`...`), jeda alami, atau ganti baris agar ritme terasa organik, jangan seragam kaku (rujuk `references/sentence-rhythm.md`)
- **Bisa keluarkan versi ganda**: Jika pengguna meminta, berikan dua draf: "Versi Memuaskan (emosi tinggi / pembalikan telak)" + "Versi Gelap Berkelas (ekstrem / abu-abu / menusuk)" (rujuk `references/dark-style.md`); jika tidak diminta, bawaan satu versi saja

### Dialog
- Tiap tokoh punya cara bicara berbeda (mencerminkan sifat tokoh)
- Dialog mendorong alur atau membocorkan informasi, bukan obrolan kosong
- Sisakan ruang tersirat, jangan menjelaskan setiap kalimat
- Lisan dan bersubteks, hindari nada AI yang baku (rujuk `references/dialogue-library.md`); untuk memoles dialog/kutipan ikonik secara khusus → pakai skill `dialogue`

## Output
- Langsung hasilkan teks cerita (Markdown), judul + isi
- Jumlah kata mendekati target
- Bagian akhir otomatis ditutup hook akhir bab
- Ringkasan singkat setelah selesai: apa momen pemuas bab ini, hook apa yang ditanam/dilunasi, dan jumlah kata

## Kesinambungan
- Setiap beberapa bab di serial panjang: pakai `review` untuk cek retensi pembaca (hook/momen pemuas/foreshadowing), dan `continuity` untuk cek apakah logika/linimasa/sumber daya/identitas/luka/level kekuatan bertabrakan dengan bab sebelumnya
- Setiap ada perubahan aturan penting, status tokoh, laju waktu, atau level kekuatan, segera ingatkan pengguna untuk **memperbarui arsip** (`memory`) setelah menulis agar bab berikutnya tidak melenceng

## Langkah Berikutnya
Teks terasa berbau AI → `human-novel-writing` (skor kuantitatif & lokasi → `aidetect`); momen pemuas kurang → `shuangdian`; cek retensi → `review`; cek logika/linimasa → `continuity`.
