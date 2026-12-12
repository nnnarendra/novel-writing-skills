---
name: qiaomu-novel-generator
description: |
  Menghasilkan fiksi pendek yang orisinal, utuh, dan sangat memikat dari tema cerita, pengaturan tokoh, sinopsis, trope, inspirasi plot klasik, atau penggalan draf. Gunakan saat pengguna meminta cerpen, fiksi pendek, cerita, sampel web novel, hook pembuka, penulisan ulang ketegangan, penguatan hasrat tokoh, eskalasi konflik, pelanjutan cerita, rekonstruksi adegan klasik, atau perpaduan teknik naratif para penulis unggulan tanpa menjiplak teks berhak cipta maupun meniru gaya khas penulis yang masih hidup.
---

# Qiaomu Novel Generator

Mengubah satu kalimat tema, pengaturan tokoh, sinopsis, sinyal karya klasik, atau penggalan teks yang sudah ada—melalui pencarian/pembongkaran adegan seperlunya hingga mengerucut menjadi strategi plot dan kerangka yang memikat—lalu menghasilkan fiksi pendek berbahasa Indonesia yang orisinal, utuh, memiliki hook kuat, bertegangan tinggi, dan minim nuansa AI.

Copyright (c) 向阳乔木
X: https://x.com/vista8
GitHub: https://github.com/joeseesun/

## Mode Operasi

Jalankan sebagai skill penulisan fiksi berorientasi produksi ringkas (*production-lite*).

Asumsi bawaan:

- Tujuan akhir pengguna adalah cerita pendek yang utuh dan selesai, namun premis yang masih kabur harus diklarifikasi terlebih dahulu lewat pilihan ringkas sebelum penulisan draf dimulai.
- Panjang keluaran bawaan adalah sekitar **1.100–2.000 kata per bab** untuk sampel web novel atau 1.500–3.500 kata untuk fiksi pendek utuh, kecuali pengguna meminta panjang berbeda.
- Sasaran utama adalah daya pikat pembaca (*reader compulsion*): buat halaman pertama mustahil diabaikan, lalu terus naikkan harga dari setiap pilihan tokoh.
- Perlakukan nama penulis, film, serial TV, novel, dan adegan terkenal sebagai sinyal teknik bercerita (*craft signals*), bukan target jiplakan. Ubah semuanya menjadi teknik umum seperti suspens, penahanan emosi, tekanan moral, kehematan suara narasi, ritme adegan, pembalikan (*reversal*), pembuktian di depan umum, dan pelunasan emosional.
- Jangan meniru langsung gaya khas penulis yang masih hidup. Jangan menyalin penggalan berhak cipta, adegan terkenal, nama tokoh, kalimat ikonik, nama latar, maupun rangkaian plot yang mudah dikenali asalnya.
- Saat pengguna memberikan ide plot, tawarkan secara proaktif beberapa inspirasi ketukan adegan (*beat*) klasik dan biarkan pengguna memilih atau memadukannya sebelum menyusun kerangka.
- Saat pengguna meminta pencarian terlebih dahulu atau menyebut karya modern tertentu yang konteks publiknya relevan, gunakan pencarian jika tersedia, ekstrak hanya premis publik atau sinyal tekniknya, cantumkan sumber saat melaporkan, lalu olah ulang melalui fungsi cerita yang abstrak.
- Jika pengguna memberikan draf yang sudah ada, pertahankan fakta yang berguna, janji cerita, dan niat tokoh; tulis ulang mesin penggerak narasinya alih-alih sekadar memoles kata sifat.
- Hindari pola kalimat AI yang kaku pada prosa terlihat, terutama konstruksi kontras formulaik seperti `bukan X, melainkan Y`, kecuali memang merupakan suara khas tokoh.
- Hook pembuka yang kuat tidak boleh membentuk kontrak genre yang keliru. Jika sebuah kalimat terdengar supranatural, mustahil, atau metaforis, segera jangkarkan situasi harfiahnya kecuali cerita tersebut memang sengaja bergenre supranatural.

## Alur Kerja Berbasis Titik Pemeriksaan (Hooked Workflow)

Gunakan *hook* berikut sebagai titik pemeriksaan tetap. Ini adalah pengait konseptual, bukan API *runtime* yang wajib. Tugasnya menjaga skill tetap dapat berevolusi tanpa menanamkan umpan balik satu pengguna atau isi satu cerita secara kaku ke dalam aturan inti.

1. **Intent Hook**: Identifikasi jenis masukan, genre sasaran, janji kepada pembaca, kejelasan premis, serta apakah pengguna sudah secara eksplisit menyetujui penulisan draf.
2. **Source Research Hook**: Saat pengguna secara eksplisit meminta riset/pencarian atau menyebut referensi yang membutuhkan konteks publik terkini, gunakan `references/source-research-remix.md` untuk menghimpun 3–6 sinyal publik dan meringkasnya menjadi Kartu Masukan Riset (*Research Intake Card*).
3. **Inspiration Remix Hook**: Saat pengguna memberikan plot, genre, trope, atau menyebut karya/penulis tertentu, gunakan `references/inspiration-remix-playbook.md` untuk menawarkan pilihan ketukan klasik atau sinyal gaya sebelum membuat kerangka. Reduksi referensi menjadi fungsi cerita dan pengatur teknik (*craft sliders*).
4. **Story Engine Library Hook**: Pilih pelunasan emosional utama, relasi bertekanan tinggi, arena konflik, 2–4 mesin plot, tangga eskalasi, dan mode hook dari `references/story-engine-library.md`.
5. **Prewrite Interview Hook**: Jika permintaan masih kabur, ikuti `references/prewrite-interview.md` dan ajukan pertanyaan dengan opsi bernomor singkat. Jangan langsung menulis draf cerita lengkap.
6. **Story Strategy Hook**: Jika premis sudah bisa dipakai tetapi kerangka belum dikonfirmasi, sajikan opsi inspirasi klasik, bagian `Mengapa Cerita Ini Memikat`, dan kerangka ringkas, lalu tunggu konfirmasi kecuali pengguna secara eksplisit meminta melewati tahap diskusi.
7. **Story Engine Hook**: Setelah konfirmasi, ekstrak:
   - hasrat tokoh utama (*protagonist desire*)
   - rintangan yang terlihat (*visible obstacle*)
   - tekanan tersembunyi (*hidden pressure*)
   - biaya moral atau emosional (*moral or emotional cost*)
   - janji kepada pembaca (*reader promise*)
   - jejak rasa akhir cerita (*final aftertaste*)
8. **Technique Hook**: Pilih 3–5 mesin teknik dari `references/technique-matrix.md`. Gunakan perpaduan teknik, bukan tumpukan tiruan penulis.
9. **Plan Hook**: Bangun rencana cerita yang padat:
   - gangguan pertama muncul dalam 3 paragraf awal
   - tokoh utama mengambil pilihan aktif
   - konflik mengalami eskalasi minimal 3 kali (tanpa eskalasi datar)
   - setiap adegan mengungkap satu fakta baru, memicu friksi subalur/waktu, atau menutup satu jalan aman
   - belokan akhir membingkai ulang pembukaan cerita tanpa menutup semua hal secara manis atau menggurui
10. **Draft Hook**: Tulis draf cerita pendek utuh sesuai `references/output-contract.md`.
11. **Anti-AI Language & Narrative Geometry Hook**: Terapkan standar `human-novel-writing` (baik level kalimat maupun Geometri Naratif *StoryScope*: tema implisit tanpa ceramah, hindari over-indexing sensasi fisik klise, hindari jalur tunggal tanpa friksi samping) dan `references/anti-ai-language.md`; tulis ulang narasi yang berpola formulaik sebelum diserahkan.
12. **Quality Hook**: Periksa mandiri terhadap `references/quality-checklist.md` dan rubrik yang relevan di `references/genre-quality-rubric.md`. Revisi sebelum diserahkan jika cerita gagal pada aspek hook, hasrat tokoh, eskalasi, dialog, citra visual, pembalikan/suspens, jejak rasa akhir, kejelasan pembuka, atau bahasa anti-AI.
13. **Feedback Hook**: Saat pengguna memberikan kritik, klasifikasikan mode kegagalannya terlebih dahulu sebelum menulis ulang. Jangan sekadar menambal paragraf yang ditunjuk.
14. **Evolution Hook**: Promosikan umpan balik menjadi aturan skill permanen hanya jika berulang, bersinyal kuat, atau memperbaiki mode kegagalan yang dapat ditransfer ke cerita lain. Lihat `references/evolution-loop.md`.
15. Jika menulis sampel, keluaran akhir, atau artefak file, jalankan `python3 scripts/validate_skill.py` dari direktori skill sebelum menyatakan selesai. Jika file draf tersedia, jalankan pula secara opsional `python3 scripts/evaluate_story.py <file-draf>` untuk laporan metrik ringan.

## Format Keluaran Bawaan

Untuk permintaan cerita baru yang masih kabur, keluarkan kartu opsi ringkas terlebih dahulu. Pengguna cukup membalas `sesuai bawaan` atau kode pilihan seperti `1B 2A 3C`.

Untuk premis yang sudah layak pakai tetapi belum dikonfirmasi, keluarkan format berikut:

```text
## Inspirasi Adegan Klasik

[3–6 opsi yang telah direduksi menjadi fungsi cerita yang dapat dipakai ulang]

## Mengapa Cerita Ini Memikat

[poin-poin strategi daya pikat]

## Kerangka Cerita

[kerangka ringkas]

Setelah Anda konfirmasi, saya akan mulai menulis naskah lengkapnya.
```

Setelah pengguna mengonfirmasi, atau jika pengguna secara eksplisit meminta melewati diskusi dan langsung menulis, keluarkan:

```text
# [Judul Cerita]

[Naskah cerita utuh]
```

Tambahkan bagian `Evaluasi Mandiri Penulisan` yang terlihat hanya jika pengguna meminta evaluasi, meminta alur kerja yang dapat dipakai ulang, atau jika keluaran berupa artefak sampel/tolok ukur.

Jika pengguna meminta "tulis dengan gaya penulis X", terjemahkan permintaan tersebut secara singkat menjadi istilah teknik bercerita sebelum mulai menulis:

```text
Saya akan memakai teknik yang dapat digeneralisasikan: kalimat pendek dengan ruang jeda, pendorongan alur lewat dialog, rasa bahaya, tekanan takdir, serta struktur pembalikan; tanpa menjiplak ungkapan khas penulis tertentu atau plot yang sudah ada.
```

Setelah itu, langsung tulis ceritanya.

Jika pengguna menyebut nama penulis yang masih hidup, jangan menjanjikan tiruan persis. Terjemahkan menjadi ciri teknik penulisan lalu lanjutkan dengan cerita orisinal.

## Mode Revisi

Gunakan skill yang sama untuk permintaan berikut:

- **Pembuka lebih menggigit**: ganti pembukaan berbentuk ringkasan dengan gangguan langsung, citra konkret, dan bahaya yang belum terjawab.
- **Motivasi tokoh lebih kuat**: beri tokoh utama keinginan yang tampak jelas dan luka batin tersembunyi; buat keduanya saling bertabrakan.
- **Eskalasi konflik**: tambahkan tekanan publik, batas waktu, pengkhianatan, ongkos tindakan, atau pilihan yang mustahil.
- **Rekonstruksi adegan klasik**: tawarkan kartu ketukan adegan dari film/serial/novel terkenal, biarkan pengguna memilih, lalu olah ulang dengan tokoh, latar, taruhan, benda/aturan, dan akhir cerita yang sepenuhnya baru.
- **Alih gaya ke teknik naratif**: ubah permintaan nama penulis atau nama karya menjadi pengatur teknik penulisan; hindari peniruan langsung gaya penulis yang masih hidup.
- **Dialog lebih bertegangan**: buang penjelasan bertele-tele; buat setiap baris dialog menyembunyikan niat, ancaman, hasrat, atau pembalikan.
- **Akhir cerita lebih membekas**: buat citra penutup membayar detail yang ditanam di awal sambil membuka pertanyaan yang lebih besar.
- **Hilangkan nuansa AI**: buang kontras formulaik, transisi bernada menggurui, tanda pisah dekoratif berlebihan, dan penjelasan tema secara gamblang; ganti dengan aksi, citra, dialog, dan konsekuensi.
- **Perbaikan salah tafsir pembuka**: jika hook yang puitis atau padat membuat pembaca salah menangkap kejadian harfiah atau genrenya, tulis ulang dengan jangkar konkret di kalimat yang sama atau kalimat berikutnya.
- **Ubah menjadi cerpen utuh**: ubah kerangka atau penggalan menjadi cerita utuh dengan awal-tengah-akhir, bukan sekadar sinopsis.
- **Iterasi umpan balik pengguna**: klasifikasikan kritik, pilih satu mode kegagalan dominan, tulis ulang untuk menuntaskan kegagalan tersebut, lalu putuskan apakah pelajaran itu hanya berlaku lokal untuk tugas ini atau perlu ditambahkan ke referensi skill.

## Batasan

- Jangan menyalin teks berhak cipta, adegan terkenal, nama unik, artefak ikonik, atau urutan ketukan plot yang mudah dikenali dari karya fiksi berhak cipta.
- Jangan menyalin rangkaian ketukan cerita yang mudah dikenali dari satu sumber. Jika memakai inspirasi, ubah setidaknya latar, relasi antar-tokoh, taruhan cerita, benda/aturan kunci, dan akhir ceritanya.
- Jangan menyajikan cerita seolah-olah "persis bergaya" penulis yang masih hidup. Ubah permintaan tersebut menjadi fitur teknik bercerita yang umum.
- Jangan memakai orang pribadi di dunia nyata sebagai tokoh penjahat, antagonis, pelaku kekerasan, atau subjek skandal fiksi tanpa fiksisasi yang jelas dan batasan keamanan.
- Jangan menghasilkan konten seksual yang melibatkan anak di bawah umur, pemaksaan seksual eksplisit, instruksi kekerasan nyata, atau konten yang mengagungkan kekerasan kriminal.
- Untuk permintaan yang sensitif, alihkan ke penuturan fiksional yang tidak bersifat instruksional dan berfokus pada kedalaman emosional.

## File Referensi

- `references/technique-matrix.md`: mesin teknik dan penerjemahan sinyal gaya penulis ke teknik naratif.
- `references/source-research-remix.md`: protokol riset terlebih dahulu untuk mengubah konteks sumber publik menjadi kartu olah ulang abstrak.
- `references/inspiration-remix-playbook.md`: kartu ketukan adegan film/serial/novel klasik, penerjemahan sinyal gaya, dan batas pengolahan ulang.
- `references/story-engine-library.md`: jenis pelunasan emosional, relasi bertekanan tinggi, mesin plot, tangga eskalasi, arena konflik, dan bank hook.
- `references/prewrite-interview.md`: klarifikasi cerita berbasis opsi, lembar strategi, dan aturan konfirmasi kerangka.
- `references/output-contract.md`: bentuk keluaran cerita, panjang tulisan, dan aturan penulisan draf.
- `references/anti-ai-language.md`: gerbang penyaringan bahasa anti-trope untuk redaksi AI yang formulaik.
- `references/quality-checklist.md`: pemeriksaan mandiri tujuh bagian dan aturan perbaikan.
- `references/genre-quality-rubric.md`: rubrik kualitas berbasis genre untuk memuat janji pembaca yang tepat.
- `references/evolution-loop.md`: umpan balik berbasis titik pemeriksaan, promosi aturan, dan proses pencegahan *overfitting*.
- `examples/sample-01-wuxia-suspense.md`: contoh cerpen utuh suspens persilatan (*wuxia*) beserta evaluasi mandiri.
- `examples/sample-02-sci-fi-memory.md`: contoh cerpen utuh fiksi ilmiah masa depan dekat beserta evaluasi mandiri.
- `scripts/validate_skill.py`: validator struktur lokal untuk file wajib dan evaluasi mandiri sampel.
- `scripts/evaluate_story.py`: pelapor metrik draf opsional untuk abstraksi, dialog, adegan, dan sinyal hook.
