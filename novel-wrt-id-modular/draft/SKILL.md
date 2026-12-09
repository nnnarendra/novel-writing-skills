---
name: draft
description: Mengubah naskah novel menjadi "draf Word siap sunting". Gunakan saat pengguna ingin mengekspor naskah ke Word/docx, membagi per bab lengkap dengan daftar isi, judul bab rata kiri, menandai bagian yang bisa direvisi agar pengguna menyunting sendiri, atau berkata "buatkan draf kasarnya dulu nanti saya pilih dan edit". Menghasilkan draf Word yang mudah disunting dan disalin, judul bab rata kiri, saran revisi disimpan terpisah secara bawaan, dinamai "Judul Buku - RevisiN", dan tidak pernah menimpa naskah asli.
---

# Draf Word Siap Sunting (draft)

Posisi: **AI menulis draf "garis besar" terlebih dahulu untuk diseleksi dan disunting manusia**, bukan naskah final. Diekspor ke Word sesuai kebiasaan tata letak penulis serta menandai bagian yang bisa diubah.

## Kapan Digunakan
- Mengekspor novel atau bab ke format Word (`.docx`)
- Membagi bab, menyertakan daftar isi, judul bab rata kiri
- Meminta AI "menandai tempat yang bisa diperbaiki" agar penulis revisi sendiri
- "Buatkan draf kasarnya dulu biar saya lihat, pilih, lalu edit"

## Aturan Output (Kebiasaan Penulis — Wajib Dipatuhi)
1. **Format = Word (`.docx`)**.
2. **Jangan pernah menimpa naskah asli**: Beri nama `Judul Buku - Revisi1.docx`; jika sudah ada, naikkan otomatis ke `Revisi2`, `Revisi3`, dst.
3. **Daftar Isi**: Disisipkan otomatis (di Word klik kanan daftar isi → Update Field untuk memunculkan nomor halaman).
4. **Judul bab memakai teks biasa "Bab 1 Judul Bab" dan rata kiri**. Di Word gunakan gaya Heading 1, tanpa tanda pagar `#` Markdown, garis dekoratif, tanda bintang, atau penomoran otomatis. Draf siap salin di obrolan juga memakai format ini.
5. **Pisahkan isi cerita dan saran**: Secara bawaan isi utama hanya memuat teks novel, sedangkan saran revisi disimpan di berkas terpisah berdasarkan bab dan frasa awal paragraf. Hanya gunakan catatan di dalam baris `【Revisi: saran】` jika penulis secara tegas meminta versi beranotasi langsung.
6. **Jumlah kata**: Standar web novel Indonesia adalah **1.100–2.000 kata per bab**. Naskah yang sudah ada diekspor sesuai panjang aslinya, jangan ditambah-tambahi demi mengejar jumlah kata. Hanya saat penulis meminta draf cerpen utuh tanpa menentukan panjang, jadikan acuan total 8.000–30.000 kata dan draf 10.000–20.000 kata (ini bukan batas minimal per bab). Standar panjang tiap kategori dan ambang kontrak ada di `references/length-standards.md`.

## Di Mana Menandai Saran "Revisi"
Mengoreksi draf sendiri (meminjam kacamata `review`/`annotate`/`human-novel-writing`), bagian yang umum bisa diperbaiki:
- Ritme lambat, pengantar terlalu panjang → `【Revisi: Pengantar bagian ini kepanjangan, bisa dipangkas】`
- Hook pembuka / akhir bab lemah → `【Revisi: Tambahkan satu hook lagi di akhir bab, misal...】`
- Emosi hanya "diteriakkan" bukan "diperankan" → `【Revisi: 'Aku sangat sedih' sebaiknya diubah jadi aksi fisik, lihat emotion】`
- Majas tanpa alasan / kutipan janggal → `【Revisi: Perumpamaan ini bisa dihapus】`
- Momen pemuas / tamparan balik kurang nendang → `【Revisi: Di sini bisa tambah satu ketukan reaksi penonton】`
- Bagian fleksibel yang bisa diperluas atau diringkas → `【Revisi: Bagian ini bisa dikembangkan jadi XX kata / bisa diringkas】`

## Alur Kerja
1. Konfirmasi dulu: judul buku, kanal/platform/genre, **sudut pandang (ikuti pilihan penulis)**, target jumlah kata.
2. Untuk naskah yang sudah ada, hanya konversi format tanpa sembarang menulis ulang, mengubah sudut pandang, atau menambah plot. Saat perlu menyusun draf, tulis sesuai cakupan yang disepakati penulis sambil mempertahankan sudut pandang dan panjang yang ditetapkan; jangan memanjangkannya menjadi cerpen penuh demi ekspor jika tidak diminta. Judul bab gunakan "Bab 1 Judul Bab", saran simpan terpisah.
3. Simpan draf sebagai berkas Markdown, misalnya `judul-buku.md`.
4. Jalankan skrip untuk membuat berkas Word:
   ```bash
   python <direktori-skill>/build_docx.py judul-buku.md --title "Judul Buku" --outdir "folder-output-anda"
   ```
   (Jika pustaka belum ada, jalankan `pip install python-docx` dulu.)
5. Beri tahu penulis: nama berkas yang dihasilkan, jumlah kata isi cerita, dan ada berapa catatan `【Revisi】`.

## Prinsip
- **Ini draf, bukan naskah final**: Tulis "garis besarnya", serahkan pemolesan halus ke penulis; tandai penilaian Anda secara eksplisit dengan `【Revisi】`, bukan memutuskan menggantikan penulis.
- **Selalu buat berkas baru**, jangan sentuh naskah asli—versi berada di kendali penulis (bisa dipadukan dengan snapshot git `memory`).
- Cerpen dijaga di rentang 8.000–30.000 kata, draf berhenti di 10.000–20.000 kata agar masih ada ruang gerak.

## Model Lain (Saat ChatGPT/DeepSeek Tidak Bisa Menjalankan Skrip)
Keluarkan judul bab teks biasa dan isi bersih, daftarkan saran secara terpisah, hindari mencampur tanda `#`, garis pemisah, skor, atau penanda revisi ke dalam teks siap salin. Jangan mengklaim sudah membuat lampiran Word yang tidak tersedia.

## Langkah Berikutnya
Setelah penulis selesai merevisi → cek ulang dengan `review`, arsipkan/snapshot dengan `memory`.

## Aturan Penulis sebagai Pemimpin & Konvensi Output

Patuhi aturan versi dan adopsi di `references/author-led-workflow.md` pada root repositori. Materi ajar, alternatif, dan diagnosis tidak boleh masuk ke isi novel. Instruksi penulis yang sudah ada menjadi prioritas utama; jangan meminta konfirmasi ulang untuk setiap langkah kecil.
