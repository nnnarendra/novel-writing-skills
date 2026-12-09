---
name: model-router
description: Memilih model bahasa (LLM) yang telah dikonfigurasi untuk penulisan novel, penerjemahan, penyuntingan, atau riset, atau menyiapkan paket serah terima tugas lintas model. Cocok untuk pemilihan model CLI, perbandingan buta oleh manusia, dan serah terima manual ke antarmuka obrolan AI mana pun.
---

# Pembagian Tugas Model

Rekomendasikan model berdasarkan tugas, konfigurasi yang tersedia, dan preferensi penulis terkait pengiriman data keluar. Antarmuka program (API) dan antarmuka obrolan/agen riset berbasis web adalah dua pintu masuk yang berbeda. Periksa terlebih dahulu model yang dapat diakses, konfigurasi, dan cakupan tugas pada layanan terpilih. Tandai kemampuan model yang belum diuji secara nyata sebagai perlu diverifikasi.

Jika penulis sudah memilih model eksternal atau API tertentu untuk menulis novel, serahkan eksekusinya ke [external-model-write](../external-model-write/SKILL.md). Periksa model yang terlihat pada konfigurasi/akun tersebut, lalu jalankan tugas yang ditentukan.

Sebelum mengirim materi ke layanan lain, biarkan penulis memilih materi yang akan disertakan, terutama naskah yang belum terbit dan profil tokoh. Pergantian model harus dikonfirmasi secara eksplisit; jangan mengalihkan otomatis akibat batas kuota (*rate limit*), ketiadaan izin, atau penolakan. Saat membandingkan model, pertahankan input dan dimensi penilaian yang sama, lalu simpan hasilnya secara anonim sebagai opsi alternatif tanpa otomatis mengadopsi atau menggabungkannya ke dalam naskah.
