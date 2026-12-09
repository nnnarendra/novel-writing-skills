---
name: cowrite
description: Mode menulis bersama (Co-Write) untuk web novel. Gunakan saat pengguna ingin "menulis bersama AI" alih-alih menyerahkan seluruh bab ke AI, macet di bagian "kalimat/paragraf berikutnya tulis apa", ingin AI melanjutkan tepat dari tulisan terakhirnya, ingin diberi beberapa versi arah cerita (rekomendasi + alternatif) untuk dipilih, atau hanya ingin menentukan target/konflik/emosi lalu AI menuliskan drafnya. Bawaan berupa mode bantu tulis, mendukung Mode Sutradara, penulisan draf otomatis dengan izin jelas, serta belajar sambil menulis berkelanjutan bersama coach.
---

# Mode Menulis Bersama (cowrite)

Bukan "melempar satu bab penuh ke AI", melainkan **menulis bersama antara manusia dan AI**. Obat paling manjur untuk momen saat penulis paling sering macet—**bukan tidak bisa menulis, hanya bingung kalimat berikutnya harus ke mana**. Tiga tingkat keterlibatan yang dipilih sendiri oleh penulis.

## Kapan Digunakan
- Macet di bagian "cara menyambung paragraf/kalimat berikutnya"
- Ingin tetap memegang kendali, AI cukup mengisi satu bagian atau memberi beberapa opsi arah
- Ingin melihat beberapa versi sekaligus (aman / plot twist / emosional) lalu memilih satu
- Hanya ingin menetapkan "target / konflik / emosi" lalu naskah ditulis AI

## Tiga Mode

### Mode 1 | Auto (Draf Otomatis)
Hanya digunakan saat penulis secara tegas meminta dituliskan drafnya, sesuai cakupan yang disepakati sebagai draf siap revisi. Berhenti tepat setelah bagian atau bab tersebut selesai—jangan otomatis melanjutkan seluruh buku, dan jangan disebut naskah final siap terbit.

### Mode 2 | Assist (Bantu Tulis) — Paling Sering Dipakai
Penulis menulis sebagian, AI menyambungnya. Membaca teks penulis yang sudah ada + konteks sebelumnya, lalu **melanjutkan paragraf berikutnya**. Secara bawaan hanya berikan satu contoh singkat atau potongan lanjutan; berikan maksimal tiga arah hanya jika penulis meminta perbandingan, jangan langsung menghasilkan tiga draf panjang secara default.
- Tingkat ini juga menjadi solusi untuk "**kalimat berikutnya tulis apa**": beri 2–3 jalur yang bisa ditempuh tanpa mengambil keputusan menggantikan penulis.

### Mode 3 | Director (Mode Sutradara) — Penulis Jadi Sutradara
Penulis tidak menulis naskah, hanya memberi **Target / Konflik / Emosi / Ritme**, lalu AI menyusun teks dengan beberapa versi pilihan.
- Contoh: Target = hubungan tokoh utama pria-wanita menghangat; Konflik = kesalahpahaman; Klimaks = berbagi payung → AI menghasilkan 3 versi.

## Format Multi-Versi (Hanya Saat Penulis Meminta Perbandingan)

Saat penulis meminta beberapa versi, beri label teks biasa untuk arah rekomendasi dan arah alternatif; sajikan tiap draf secara terpisah. Alasan rekomendasi dan risiko ditaruh di luar teks cerita, tanpa garis pemisah dekoratif atau skor angka. Penulis bebas memakai, menggabungkan, mengedit sendiri, atau menolak.
- Jelaskan alasan rekomendasi lewat pertimbangan untung-rugi yang konkret; keputusan akhir tetap di tangan penulis.
- Maksimal 3 versi sekaligus, jangan lebih—terlalu banyak bikin lelah memilih.

## Prinsip
- **Penulis memegang kemudi**: Mode Assist/Director memberi arah dan opsi, bukan menentukan nada menggantikan penulis; rekomendasi ≠ keharusan.
- **Pisahkan naskah / analisis**: Naskah tetap murni naskah; penilaian dan alasan ditaruh terpisah, jangan dicampur.
- **Menyambung mulus dengan bab sebelumnya**: Sebelum melanjutkan, cocokkan kejadian sebelumnya, tokoh, sidik jari bahasa, lintasan emosi, dan kondisi dunia (muat arsip `memory`) agar tidak terputus.
- **Catat setelah dipakai**: Contoh, opsi alternatif, dan draf AI tidak otomatis menjadi kanon cerita. Tandai pilihan penulis sebagai draf terpilih; perbarui fakta cerita dan arsip berdasarkan versi yang telah direvisi atau dikonfirmasi jelas oleh penulis.
- Teks tetap mematuhi rasa web novel dan aturan tanda baca (kalimat pendek, show don't tell, tanda kutip ganda `"..."` sesuai kaidah bahasa Indonesia; lihat `expand` / `human-novel-writing`).

## Penggunaan di Terminal (CLI)
- `/co`: Mode bantu tulis, memberi satu contoh singkat atau potongan lanjutan. Penulis menentukan cara mengedit dan mengadopsinya.
- `/director`: Mode sutradara — isi Target/Konflik/Emosi/Ritme untuk menghasilkan beberapa versi.
- `/write [nama bab]`: Menulis otomatis satu bagian penuh (= `expand`).
(Lihat `cli/README.md`.)

## Sinergi
- Tulis otomatis satu bagian penuh → `expand`; macet lanjutan & pilih arah → Mode Assist di skill ini.
- Setelah terpilih perbarui arsip → `memory`; cek konsistensi → `continuity`; hapus nuansa AI/beri skor → `human-novel-writing` / `aidetect`.

## Aturan Penulis sebagai Pemimpin & Konvensi Output

Patuhi aturan versi dan adopsi di `references/author-led-workflow.md` pada root repositori. Materi ajar, alternatif, dan diagnosis tidak boleh masuk ke isi novel. Instruksi penulis yang sudah ada menjadi prioritas utama; jangan meminta konfirmasi ulang untuk setiap langkah kecil.
