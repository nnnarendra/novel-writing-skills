---
name: name
description: "Penamaan tokoh novel dan web novel berbahasa Indonesia. Gunakan saat pengguna ingin memberi atau mengganti nama tokoh utama, tokoh pendamping, antagonis, tokoh pendukung, atau tetua, mengeluhkan nama tokoh terlalu pasaran/terlalu AI/klise, atau berkata 'aku tidak pandai memberi nama.' Menghasilkan nama tokoh yang pas dan mudah diingat sesuai genre, era, status, dan gender sambil menghindari nama pasaran buatan AI."
---

# Penamaan Tokoh (name)

Obat khusus untuk nama tokoh yang "terlalu pasaran dan terlalu AI"—kalau dibiarkan, AI kerap mengulang nama klise yang itu-itu saja (baik nama lokal klise seperti Arya/Raka/Elena maupun nama klise terjemahan seperti Ye Chen/Lin Xuan/Su Nian). Skill ini menciptakan nama yang **sesuai era, sesuai status, berwatak khas, dan tidak pasaran**.

## Kapan Digunakan
- Memberi atau mengganti nama tokoh utama / pasangan tokoh / antagonis / tokoh pendukung / tetua
- Mengeluh nama tokoh terasa klise, terlalu AI, atau kurang berkesan
- "Aku tidak bisa bikin nama, tolong buatkan satu paket"
- Memberi nama sekte / faksi / organisasi / tempat

## Alur Kerja

### Langkah 1: Pastikan Informasi
Konfirmasi: **Era / Worldbuilding** (kontemporer Indonesia / sejarah / fantasi / silat / fiksi ilmiah) + **Status & Sifat Tokoh** + **Gender** + jumlah nama yang dibutuhkan. Tanyakan jika ada yang kurang.
(Era dan latar menentukan gaya—tokoh latar kolosal atau sejarah tidak boleh memakai nama modern kekinian; rujuk `references/name-library.md` jika menggunakan bank nama tematik)

### Langkah 2: Metode Penamaan 5 Langkah
1. Tentukan gaya era dan budaya cerita → 2. Pilih nama keluarga/marga atau susunan nama yang tepat (**hindari nama pasaran pabrikan AI**) → 3. Pilih unsur kata atau bunyi yang mencerminkan sifat/takdir (jangan menumpuk ejaan sulit) → 4. Padukan ritme pelafalan (enak diucapkan, bervariasi antar-tokoh) → 5. Cek duplikasi, kemiripan bunyi antartokoh, dan makna ganda yang janggal.

### Langkah 3: Beri Kandidat Berkelompok + Penjelasan
Berikan 4–6 kandidat per tokoh, **masing-masing disertai catatan**: mengapa cocok dengan tokoh ini dan di mana daya ingatnya.
- Untuk antagonis, utamakan gaya "elegan, tenang, dan meyakinkan" (lebih mencekam daripada nama karikatural seperti "Raja Kegelapan X").
- Buat kelompok nama tokoh pendukung **saling berbeda** (jangan semuanya dua suku kata, berinisial sama, atau berirama seragam).

### Langkah 4: Cek Mandiri
Lewati "Daftar Cek Mandiri Penamaan" (`references/name-library.md`): hindari nama pasaran, tidak bertabrakan dengan tokoh terkenal, mudah dieja dan diingat pembaca, sesuai era, dan antartokoh pendukung mudah dibedakan.

## Format Output
```markdown
### Era / Worldbuilding
...

### Tokoh: Status + Sifat
- Kandidat: Nama 1 (daya ingat / alasan cocok), Nama 2, Nama 3, Nama 4...

### Sekte / Faksi / Organisasi / Tempat (jika perlu)
...

### Catatan Penghindaran
Pola nama pasaran apa saja yang berhasil dihindari
```

## Prinsip (Termasuk Disiplin *Antialgorithm*)
- **Identifikasi lalu jauhi pilihan default pertama**: Sebelum menawarkan nama, sebutkan dulu dalam hati: *"Pilihan default AI di sini adalah X."* Jangan gunakan X tersebut (klise lokal seperti Arya/Raka/Elena, klise Barat *Kaelen/Elara*, maupun klise silat *Ye/Xiao/Lin/Chu/Su*).
- **Jangan mengganti klise dengan "pelarian default" yang baru**: Jangan selalu lari ke stok kata alam/benda/kota tua yang sama. Ambil nama dari **cara warga di era, kelas sosial, dan budaya cerita itu benar-benar menamai orang dan tempat**.
- **Uji 3 Pertanyaan**: ① Bisakah nama ini dipakai di cerita lain tanpa diubah? ② Apakah ini pilihan pertama yang terpikir oleh kebanyakan orang/AI? ③ Bisakah Anda jelaskan dalam 1 kalimat mengapa nama ini hanya cocok di proyek ini?
- **Tegas > mendayu-dayu**: Untuk tokoh utama maupun pasangan tokoh, pilih bunyi nama yang kuat, berkarakter jelas, dan mudah dibedakan alih-alih nama yang terlalu mendayu atau mirip satu sama lain.
- **Antagonis harus terasa mencekam**: Nama antagonis yang berwibawa, wajar, dan tenang terasa jauh lebih mengancam daripada gelar bombastis.
- **Jangan menumpuk ejaan rumit**: Nama yang sulit dieja, diketik, atau diingat pembaca adalah pantangan besar dalam web novel.
- **Sesuai era dan kultur**: Tokoh tetua atau generasi lebih tua memakai nama khas zamannya agar terasa nyata; sesuaikan pula dengan kelas sosial dan wilayah asal tokoh.

## Contoh Perbandingan
- **Latar Indonesia Modern**:
  - ❌ Tokoh Utama Pria (klise AI): Arya Pratama / Raka Pratama → ✅ Bagas Wiratama / Danu Prasetyo (lugas, membumi sesuai latar, tidak generik)
  - ❌ Tokoh Utama Wanita (klise AI): Elena Putri / Aurora Clarissa → ✅ Sekar Kinanti / Ratna Sari (tegas, kontras, dan mudah diingat)
  - ❌ Antagonis: Raja Iblis Darah → ✅ Pak Hendrawan / Adipati Kartawijaya (tenang dan berwibawa terasa jauh lebih mencekam)
- **Latar Asia Timur / Silat**:
  - ❌ Tokoh Utama Pria: Ye Chen / Lin Xuan → ✅ Lu Chen / Huo Heng / Ji Chuan
  - ❌ Tokoh Utama Wanita: Su Nian / Shen Qinghuan → ✅ Wen Ye / Pei Zhiqiu / Jiang Zhao
  - ❌ Antagonis: Tuan Kegelapan → ✅ Xie Mingzhu / Song Sui
- **Latar Fantasi Barat**:
  - ❌ Tokoh Utama Pria: Kaelen Shadowbane / Riven Ashborne → ✅ Gareth Holt / Corin Halstead / Torin Kell (tegas, mudah dilafalkan, bebas klise fantasi AI)
  - ❌ Tokoh Utama Wanita: Elara Nightshade / Lyra Starweaver → ✅ Maren Ashford / Isolde Fenwick / Brigid Greer (berkarakter dan kontras)
  - ❌ Antagonis: Malakor si Penguasa Kegelapan → ✅ Hakim Tinggi Severin Locke / Lady Cassia Varley (berwibawa dan dingin terasa jauh lebih mengancam)

## Langkah Selanjutnya
Nama sudah dipilih → gunakan `character` untuk melengkapi profil tokoh dan *arc*-nya secara utuh.
