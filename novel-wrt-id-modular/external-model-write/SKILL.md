---
name: external-model-write
description: Menggunakan model bahasa eksternal atau API pilihan penulis untuk menulis novel, melanjutkan cerita, menerjemahkan, atau merevisi naskah. Cocok saat penulis ingin menghubungkan API/CLI model tertentu, menulis berdasarkan materi lokal, atau menyiapkan berkas tugas untuk dijalankan di antarmuka obrolan AI mana pun.
---

# Menulis Novel dengan Model Eksternal / API

Gunakan antarmuka API atau model bahasa eksternal pilihan penulis. Penulisan terprogram memakai API model yang dikonfigurasi penulis, sedangkan untuk riset, evaluasi, atau serah terima manual di antarmuka web AI apa pun, siapkan berkas tugas lokal agar penulis dapat menjalankannya secara mandiri.

1. Periksa model pilihan penulis, bahasa, cakupan tugas, panjang tulisan (target web novel Indonesia **1.100–2.000 kata per bab**), serta draf asli atau catatan dunia yang diizinkan untuk dikirim. Jika menggunakan CLI proyek dan model belum diatur, periksa daftar model yang tersedia pada konfigurasi lokal terlebih dahulu. Kunci API hanya dibaca dari variabel lingkungan lokal.
2. Pilih mode `original`, `continue`, `adapt`, `translate`, atau `revise`. Letakkan instruksi penulisan pada berkas prompt dan materi sumber opsional secara terpisah. Untuk serial panjang, lampirkan hanya materi yang telah dikonfirmasi penulis dan dibutuhkan bab saat ini. Adaptasi substantif mengikuti keputusan yang sudah disepakati, sisanya dicatat sebagai tertunda.
3. Simpan hasil ke berkas output baru sebagai draf kandidat yang menunggu diadopsi penulis. Ringkas secara singkat cakupan, lokasi berkas draf, dan materi yang kurang. Untuk lanjutan bab, periksa sambungan dengan bab sebelumnya, batas pengetahuan tokoh, dan *foreshadowing*. Hanya masukkan konten yang sudah diadopsi penulis ke arsip resmi.

Jika terjadi kegagalan koneksi, kuota habis, atau penolakan, laporkan penyebabnya. Pertahankan model dan naskah saat ini hingga penulis secara tegas memilih perubahan. Pengajuan naskah diproses lewat `submission`, dan catat pemakaian aktual asistensi AI sesuai kebijakan platform pada hari pengajuan.
