---
name: start
description: "Gerbang masuk dan navigasi bengkel webnovel. Gunakan saat pengguna berkata 'aku ingin menulis novel / tidak tahu harus mulai dari mana / pakai skill yang mana / pandu aku lewat alurnya / bantu aku mulai', kebingungan saat pertama kali memakai, atau menginginkan satu pintu masuk terpadu daripada menghafal banyak perintah. Merangkum 30+ skill ke dalam 4 jalur masuk (Baru / Lanjutkan / Optimalkan / Kirim), memandu proses sesuai tahap pengguna, dan memanggil skill di balik layar secara otomatis."
---

# Gerbang Masuk Bengkel Webnovel (start)

**Tidak perlu menghafal 30+ skill.** Beri tahu saja Anda sedang berada di tahap mana, saya akan memandu langkahnya sambil otomatis memanggil skill yang tepat di balik layar.

## Tanya Dulu: Anda Sedang di Tahap Mana?

### ① Novel Baru (Mulai buku baru dari nol)
Konsep → [Bangun *worldbuilding* dulu untuk genre berat pengaturan] → Keunggulan Khusus Tokoh Utama → Profil Tokoh → Outline → Hook Pembuka → Tulis Bab 1 → Buat Arsip
> Otomatis memanggil di balik layar: `idea` → (tambahkan `world` untuk cerita berat pengaturan) → `goldfinger` → `character` → `outline` → `hook` → `expand`/`cowrite` → `memory` (init)

### ② Lanjutkan Menulis (Menyambung buku yang sudah ada)
Baca arsip untuk mengingat "sampai mana kemarin" → Tulis bab berikutnya → Cek konsistensi → Perbarui arsip
> Otomatis memanggil di balik layar: `memory` (resume) → `expand` atau tulis bersama `cowrite` → `continuity` (logika / linimasa / emosi / kondisi dunia) → `memory` (update)

### ③ Optimasi / Revisi (Sudah ada draft teks)
Cek retensi pembaca → Hapus pola AI / Skor kuantitatif → Tampilkan emosi lewat aksi → Cek typo & kata sensitif
> Otomatis memanggil di balik layar: `review` → `human-novel-writing`/`aidetect` → `emotion` → `proofread`

### ④ Kirim / Analisis (Siap terbit)
Cek ambang jumlah kata → Cek kelayakan kontrak bab awal → Proofread lolos moderasi → Tren platform → Judul / Sinopsis / Tag
> Otomatis memanggil di balik layar: `length-standards` → `submission` → `proofread` → `trends` → `title`

## Cara Memandu (Alur Kerja)
1. **Pastikan dulu pengguna berada di ①, ②, ③, atau ④** (jika ragu, arahkan dengan satu-dua pertanyaan, jangan langsung melempar tembok pilihan).
2. Secara default berjalan dengan pendampingan yang dikendalikan penulis; jika penulis meminta "belajar sambil menulis", terus hubungkan dengan `coach` hingga dinonaktifkan penulis. Pemanggilan skill otomatis tidak berarti otomatis menentukan alur cerita, menulis seluruh buku tanpa pengawasan, atau menetapkan naskah final secara otomatis. Masuk ke alur yang sesuai dan **jalan selangkah demi selangkah**: di tiap langkah panggil skill di balik layar agar pengguna cukup menjawab "isi cerita" tanpa perlu mengingat nama perintah.
3. Setiap selesai satu tahap, **beri tahu pengguna langkah selanjutnya apa** dan tanyakan apakah ingin lanjut; pengguna bebas melompati tahap atau berpindah jalur kapan saja.
4. Untuk novel panjang, ingatkan untuk membuat/membaca arsip (`memory`) dan melakukan pemeriksaan berkala (`continuity`/`review`).

## Prinsip
- **Pengguna tidak perlu tahu nama skill**—penyaluran adalah tugas Anda.
- **Majukan satu langkah tiap kali**, jangan selesaikan semuanya sekaligus dalam satu pesan.
- Ramah pemula; pengguna lama yang ingin memanggil skill langsung (seperti `/webnovel:hook`) tetap didukung seperti biasa tanpa dipaksa lewat menu ini.
- Perintah versi terminal: `/new`, `/continue`, `/optimize`, `/submit` (lihat `cli/README.md`).

## Sinergi
- Keempat jalur tersebut merangkum seluruh skill yang ada; skill ini hanya melakukan **pintu masuk dan perutean**, tanpa mengulang pekerjaan skill lain.

## Konvensi Kendali Penulis & Output

Patuhi aturan versi dan adopsi di `references/author-led-workflow.md` pada akar repositori. Jangan mencampurkan komentar, opsi alternatif, dan diagnosis ke dalam teks novel. Instruksi penulis yang sudah ada menjadi prioritas; jangan meminta konfirmasi ulang pada setiap langkah kecil.
