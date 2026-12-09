---
name: revise-chapter
description: Merevisi bab tertentu secara substantif dari sisi struktur, prosa, tokoh, ritme, atau kesinambungan sambil mempertahankan fungsi cerita yang dituju dan suara narasi yang sudah mapan.
---

# Revisi Bab

Gunakan nomor bab dan tujuan revisi yang disertakan saat pemanggilan.

1. Pastikan direktori akar repositori lalu baca bab yang sedang dituju, poin kerangkanya (*outline beat*), bab-bab di sekitarnya, dan kanon yang relevan.
2. Identifikasi apakah perubahan yang diminta bersifat struktural, tingkat prosa, tingkat tokoh, terkait kesinambungan, atau gabungan dari beberapa hal tersebut.
3. Untuk revisi yang sarat kesinambungan, baca `.agents/roles/continuity-editor.md` dan lakukan atau delegasikan audit terfokus terlebih dahulu.
4. Baca `.agents/roles/chapter-writer.md`.
5. Jika lingkungan kerja menyediakan spesialis `chapter-writer`, delegasikan revisi prosa terbatas kepadanya. Jika tidak, jalankan peran tersebut secara langsung.
6. Pertahankan materi bagus yang sudah ada. Jangan menulis ulang seluruh bab hanya demi menyeragamkan gaya.
7. Jalankan `automation/quality-check.sh <jalur-bab>` untuk memeriksa sinyal teknis mekanis.
8. Jalankan `./sync-state.sh`.
9. Periksa ulang bagian kesinambungan mana pun yang terpengaruh oleh perubahan substantif.
10. Laporkan dampak revisi terhadap cerita serta bab lanjutan atau file perencanaan yang mungkin perlu disesuaikan.
