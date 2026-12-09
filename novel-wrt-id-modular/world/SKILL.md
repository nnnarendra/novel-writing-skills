---
name: world
description: "Pembangunan worldbuilding terlebih dahulu untuk novel dan web novel. Gunakan saat menulis genre berat pengaturan seperti fantasi epik, xianxia, sejarah, perang, pasca-kiamat, atau esports, saat aturan dunia, sistem kekuatan, faksi, geografi, politik, ekonomi, dan sejarah harus disusun sebelum menulis, saat khawatir 'pengaturan jebol / dunia tidak konsisten / tokoh mengabaikan aturan yang dibuat sendiri', atau saat dunia harus berubah mengikuti alur (kondisi dunia). Menghasilkan pengaturan dunia siap arsip + pelacak kondisi dunia + daftar periksa dunia sebelum menulis bab."
---

# Pembangunan Worldbuilding Terlebih Dahulu (world)

Genre berat pengaturan (fantasi epik / xianxia / sejarah / perang / pasca-kiamat / esports) umumnya menerapkan **worldbuilding lebih dulu**: bangun aturan dunianya sebelum tokoh bergerak di dalamnya, agar logika tidak runtuh. Skill ini membantu menyusun dunia menjadi sistem yang **bisa diarsipkan, berubah mengikuti alur, dan membatasi tokoh**, bukan sekadar latar tempelan yang dilupakan setelah ditulis.

## Kapan Digunakan
- Membuka buku berat pengaturan dan membangun dunia dulu (kekuatan / ras / faksi / politik / ekonomi / geografi / sejarah)
- Khawatir "nanti dunianya tidak nyambung, tokoh melanggar aturan sendiri, atau pergi ke kota yang di bab lalu sudah hancur"
- Ingin dunia **berubah status mengikuti perkembangan cerita** (perang meluas, kota hancur, faksi berganti penguasa)
- Pembagian tugas dengan skill sekitar: `world` = menyusun aturan dunia; `goldfinger` = keunggulan khusus tokoh utama; `outline` = alur utama; `memory` = mengarsipkan; `continuity` = mengecek konsistensi

## Alur Kerja (Detail di `references/worldbuilding.md`)

### 1. Bangun Kerangka Dunia
Cakup modul yang dibutuhkan sesuai genre, beri **tag unik** tiap butir agar mudah dirujuk lintas bab:
- Sistem kekuatan / bela diri / sihir (jenjang ranah + aturan + batas atas & harga/risiko—misalnya lingkaran sihir & biaya mana pada fantasi Barat, jenjang kultivasi pada silat/timur, atau kanuragan pada kolosal Nusantara)
- Ras / faksi (kerajaan, kekaisaran, serikat/guild penyihir, perguruan silat, sikap/hubungan dengan tokoh utama), politik, ekonomi (mata uang / sumber daya langka)
- Peta geografi (lokasi kunci / jarak tempuh / wilayah kekuasaan, mis. benteng perbatasan atau akademi ibu kota), catatan sejarah penting (apa yang terjadi sebelum bab pembuka)
> Tidak semua genre harus membangun semuanya: genre urban cukup memakai "lingkar pergaulan / aturan dunia kerja", cerpen cukup satu kalimat dunia. Simpan ke `00_pengaturan.md` (serial sangat panjang bisa dipisah ke `08_worldbuilding.md`).

### 2. Hidupkan Dunia (Kondisi Dunia)
Catat perubahan status kunci per bab dan kaitkan ke linimasa (`07_linimasa.md`): Perang = pecah, Kerusakan Kota Utara = 20% → 60% → jatuh, jalur logistik = terputus. **Tindakan tokoh bergantung pada kondisi dunia**, mencegah "pergi ke Kota Utara padahal Kota Utara sudah rata dengan tanah."

### 3. Kaitkan Tokoh dengan Dunia
Kemampuan tunduk pada sistem (elemen api melemah saat hujan), pergerakan dibatasi geografi/politik, dan peristiwa yang dapat dipicu berubah mengikuti kondisi dunia. Tetapkan aturan dulu, lalu patuhi aturan itu.

### 4. "Empat Pertanyaan Dunia" Sebelum Menulis Bab (Latar Menggerakkan Alur)
Sebelum menulis Bab N, jawab dulu: ① Bagaimana kondisi dunia saat ini? ② Apa yang bisa/tidak bisa dilakukan tokoh utama saat ini? ③ Apakah konflik tumbuh alami dari aturan dunia? ④ Bagaimana lingkungan/medan memengaruhi emosi atau pertarungan bab ini? Masukkan jawabannya ke dalam prompt penulisan.

## Output
- **Kartu Pengaturan Dunia** (per modul + tag + aturan + tautan linimasa), siap diarsipkan
- **Tabel Kondisi Dunia** (variabel kunci yang diperbarui bab demi bab)
- **Daftar Periksa Sebelum Menulis Bab** (Empat Pertanyaan Dunia)

## Prinsip
- **Arsip = Satu-satunya Sumber Kebenaran**: Setelah ditetapkan, rujuk ke sana; jika ingin mengubah aturan, ubah arsipnya lebih dulu.
- **Detail Lokasi Hidup (*Antialgorithm*)**: Saat membangun kota, wilayah, atau tempat, hindari detail "brosur turis" dan nama tempat klise (*Lembah Bayangan / Pelabuhan Kabut*). Ambil detail keseharian warga lokal: apa yang rusak dan tak pernah diperbaiki, kebiasaan sapaan warga, serta alasan historis/praktis mengapa tempat itu dinamai demikian.
- **Dunia harus hidup, bukan pameran ensiklopedia**: Perbarui status per bab, tetapi ingat *worldbuilding* adalah fondasi, bukan pamer catatan pengaturan—semuanya tetap melayani momen pemuas dan daya tarik baca.
- Terus terang: tidak ada "mesin injeksi otomatis / simulasi dunia" yang sesungguhnya; efek serupa dicapai lewat **arsip + pengecekan manual tiap bab**.

## Sinergi
- Simpan pengaturan / kondisi dunia → `memory` (`references/project-memory.md`)
- Pengecekan konsistensi kondisi dunia / aturan → `continuity`
- Aturan & harga keunggulan khusus tokoh utama → `goldfinger`; menata dunia ke dalam *outline* cerita → `outline`
