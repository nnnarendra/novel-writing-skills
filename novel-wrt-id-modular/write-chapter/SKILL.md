---
name: write-chapter
description: Menulis draf bab berikutnya atau bab tertentu berdasarkan kerangka yang disepakati sambil menjaga kesinambungan naskah, batas pengetahuan tokoh, dan suara narasi yang telah mapan.
---

# Penulisan Bab

Gunakan nomor bab atau batasan apa pun yang disertakan saat pemanggilan.

1. Pastikan direktori akar repositori lalu jalankan `./sync-state.sh --quiet`.
2. Tentukan bab target berdasarkan permintaan, kerangka cerita, dan status pelacakan.
3. Tolak menimpa teks prosa yang sudah substansial, kecuali permintaan secara jelas menghendaki revisi.
4. Baca poin kerangka yang relevan, bab sebelumnya, bab-bab terdahulu yang berkaitan langsung, kondisi tokoh, kondisi dunia, dan catatan kesinambungan.
5. Baca `.agents/roles/chapter-writer.md`.
6. Jika lingkungan kerja menyediakan spesialis `chapter-writer`, delegasikan penulisan draf lengkap yang terbatasi kepadanya. Jika tidak, jalankan peran tersebut secara langsung.
7. Simpan bab ke `manuscript/chapters/chapter-N.md` dengan tetap mematuhi konvensi format repositori.
8. Jalankan `automation/quality-check.sh manuscript/chapters/chapter-N.md` untuk sinyal mekanis, kecuali *lifecycle hook* sudah menjalankannya.
9. Jalankan `./sync-state.sh`.
10. Laporkan lokasi file, perkiraan jumlah kata, perubahan kondisi cerita, fakta kesinambungan baru, dan potensi dampak ke bab berikutnya.

Utamakan satu bab yang utuh dan padu daripada banyak potongan adegan yang terpisah-pisah, kecuali ada alasan konkret untuk memecahnya. Jika proyek tidak menetapkan target panjang khusus, ikuti standar web novel Indonesia **1.100–2.000 kata per bab**.
