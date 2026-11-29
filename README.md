<div align="center">

<img src="icon-192.png" alt="Logo Langkah" width="88" height="88">

# Langkah

**Pengelola tugas dan catatan yang tenang.**<br>
Tangkap pikiran, pilih yang penting hari ini, kerjakan satu per satu.

Gratis · tanpa akun · tanpa server · bisa dipasang di HP · bisa dipakai di beberapa perangkat

[**Buka aplikasi**](https://farhanimaduddin.me/langkah/) · [Fitur](#fitur) · [Data disimpan di mana](#di-mana-data-disimpan) · [Beberapa perangkat](#pakai-di-beberapa-perangkat-opsional) · [Memasang](#memakai-langkah) · [Kontribusi](#kontribusi-dan-saran)

</div>

<p align="center">
  <img src="docs/screenshots/hari-ini.png" alt="Halaman Hari Ini" width="880">
</p>

> Semua tangkapan layar memakai **data contoh** (`data-contoh.json`), bukan data pribadi.

---

## Untuk siapa

Untuk siapa saja yang daftar tugasnya sering terasa terlalu panjang untuk dimulai. Tidak perlu paham teknologi: buka alamatnya, langsung pakai.

- **Pekerja kantor**: memisahkan kerjaan, projek, dan catatan rapat, lalu fokus ke yang harus beres hari ini.
- **Pelajar dan mahasiswa**: memecah tugas besar seperti makalah atau skripsi jadi langkah kecil, lengkap dengan timer belajar.
- **Freelancer dan kreator konten**: beberapa klien atau kanal sekaligus, tiap projek dengan progresnya sendiri.
- **Urusan rumah dan pribadi**: belanja, tagihan, janji, dan ide yang muncul tiba-tiba.

Tampilannya sengaja dibuat tenang dan tidak menuntut. Itu membantu semua orang, terutama yang mudah terdistraksi, cepat kewalahan, atau punya ADHD.

## Kenapa berbeda

| Prinsip | Wujudnya di aplikasi |
|---|---|
| **Tampilkan sedikit** | Hari Ini hanya berisi yang kamu pilih untuk hari ini. Sisanya aman di Tugas. |
| **Tangkap dulu, putuskan nanti** | Apa pun yang terlintas ditulis di satu kolom, lalu dipilah satu per satu. |
| **Tugas besar dipecah** | Setiap tugas bisa punya langkah kecil. Mode Fokus hanya menampilkan satu langkah. |
| **Tidak menghukum** | Tidak ada daftar "terlambat" berwarna merah. Yang belum dipilah pindah sendiri ke Tugas. |
| **Selalu bisa dibatalkan** | Hapus, pindah, dan selesai bisa di-undo. Yang dibuang tersimpan di Sampah 30 hari. |
| **Datamu milikmu** | Tidak ada server atau akun. Data ada di perangkatmu sendiri. |

---

## Fitur

> **Catatan tampilan (versi 2026.11.27):** Langkah kini punya satu halaman utama, **Hari Ini**, tanpa menu samping. Tangkapan layar di bawah masih memakai tata letak sebelumnya, jadi tampilannya bisa berbeda, tetapi cara kerjanya sama.

### 0. Rumah baru: Hari Ini
- **Satu halaman utama.** Judul, tanggal, dan jam yang berjalan di atas, lalu tujuh tombol ikon: **Catatan**, **Tugas** (dengan jumlahnya), **Jadwal**, **Cari**, **Projek**, **Sampah** (dengan jumlahnya), dan **Lainnya** (Selesai, Panduan, Pengaturan, dan sinkron). Di HP deretan ikon bisa digeser ke samping. Tombol-tombol itu membuka lapisan dengan tombol **Kembali**, dan tombol Kembali di browser atau HP juga menutup lapisan.
- **Kotak tuang** dengan chip **Projek**, **Jadwal**, dan **Tenggat**. Tanpa chip, tulisanmu masuk **Baru ditangkap** untuk dipilah nanti. Dengan chip, tugas langsung ditempatkan. Beberapa baris menjadi beberapa tugas (Shift+Enter untuk baris baru di komputer, Ctrl+Enter untuk menyimpan sebagai catatan).
- **Perlu dilihat hari ini**: satu kartu keputusan yang mengumpulkan tugas baru ditangkap, tugas dari hari sebelumnya, tenggat dekat atau lewat, dan tugas yang sudah 14 hari diam di Tugas.
- **Tugas dikelompokkan per projek**, dengan jejak projek (`Pribadi › Konten › Stroller`). Projek boleh **bertingkat** tanpa batas yang kaku, dan projek adalah folder untuk tugas **dan catatan**. Filter: **Hari ini** (bawaan), **Semua**, lalu daftar yang dipecah dua. Di atas garis, **projek bertenggat** (induk dengan tenggat terdekat dulu, berisi hanya projek yang bertenggat), lalu **Belum ada projek**, lalu di bawah garis **projek tanpa tenggat**. Induk teratas (misalnya **Pribadi**, **Pekerjaan**) berdiri sendiri, dicetak tebal, dan boleh muncul di kedua bagian dengan isinya masing-masing. **Memilih sebuah induk memuat semua sub-projek di bawahnya.** Kolom cari ada di dalam daftar.
- **Seret untuk mengatur prioritas dan memindah projek.** Pegang gagang **⋮⋮** di kiri tugas, lalu lepas di atas atau di bawah tugas lain (urutan jadi prioritas, nomor 1, 2, 3 mengikuti) atau di kartu projek lain (tugas pindah projek). Berfungsi dengan mouse dan sentuhan. Dengan keyboard: fokuskan gagang lalu tekan panah atas atau bawah. Esc membatalkan seretan, dan semuanya bisa di-Urungkan.
- **Catatan disematkan** tampil di kolom kiri (layar lebar) dan dibuka sebagai pop-up berukuran 85% layar, lengkap dengan pilihan projek dan toolbar daftar.
- Di HP, **Perlu dilihat** dan **Tuang** berupa baris yang bisa dibuka-tutup.
- **Tugas adalah layar memilah dan daftar semua tugas.** Ada filter **Belum selesai** dan **Selesai**, serta urutan menurut prioritas, tenggat, atau tanggal dibuat/selesai. Daftar tugas dikelompokkan per projek, dengan **Belum ada projek** paling atas, dan di kanan ada panel **Taruh ke** (menempel saat digulir): **Hari ini**, enam hari ke depan, dan seluruh projek bertingkat dengan jumlahnya. Seret tugas ke salah satunya (menyalakan tujuan saat melintas), dan semuanya bisa di-Urungkan. Di atas daftar ada **filter projek** yang sama seperti di Hari Ini (induk teratas dan urutan tenggatnya), dan tiap tugas punya **ikon tempat sampah** kecil untuk membuangnya (bisa di-Urungkan). Panel kanan **bisa dilipat**: induk dan projek yang punya sub-projek punya panah, ada **Buka semua / Tutup semua**, bagian **Sering dipakai**, dan menahan seretan di atas induk yang tertutup **membukanya sendiri**. **Pilih beberapa** memberi kotak pilih, **Pilih semua** di kepala grup, dan bar untuk memindahkan banyak tugas sekaligus (atau seret salah satunya, dan semua yang terpilih ikut). Di HP, panel kanan diganti **baki tujuan** yang muncul di dasar layar saat kamu mulai menyeret.
- **Projek adalah folder berbentuk pohon.** Induk teratas (misalnya Pribadi, Pekerjaan) berisi projek dan sub-projek yang bisa dilipat. Tiap baris menampilkan jumlah tugas, selesai, dan catatan (termasuk isi di bawahnya), chip tenggat terdekat, dan bar kemajuan. Mengetuk nama membuka Hari Ini difilter ke projek itu. Tombol **⋯** membuka aksi: **Buka di Hari Ini**, **Ubah nama**, **+ Sub-projek**, **Pindah ke…** (combobox dengan pencarian; sub-projek ikut berpindah, bisa di-Urungkan), dan **Hapus** (masuk Sampah). Ada filter Berjalan/Selesai/Semua dan kolom cari.
- **Catatan bekerja seperti Nanti.** Tombol **+ Tambah catatan** langsung membuka halaman catatan baru (tanpa pop-up). Catatan dikelompokkan per projek dengan **Belum ada projek** paling atas, ada filter projek yang sama (induk teratas), pencarian, urutan, dan filter status. Tiap catatan menampilkan **kapan dibuat dan kapan terakhir diubah**, ikon sematan, ikon tempat sampah, dan chip projek (combobox dengan pencarian). **Seret catatan ke projek** di panel kanan (atau ke baki di HP), atau **Pilih beberapa** lalu ketuk tujuan, **Pindahkan ke…**, atau Hapus. Semuanya bisa di-Urungkan. Mengetuk judul catatan membuka pop-up, dan tombol **Tugas dari catatan ini…** di dalamnya membuka halaman detail untuk membuat tugas dari tulisan yang diblok.


### 1. Tangkap dan pilah
Ketik apa saja di kolom **Tangkap pikiran**. `Enter` menyimpannya sebagai tugas, `Ctrl+Enter` sebagai catatan, dan di HP ada tombol **Tambah**. Kolom ketik ikut membesar mengikuti isi, jadi tulisan panjang terbungkus ke bawah, bukan bergeser ke samping. Pilih **Catatan** dan kolomnya menjadi area tulis berbaris banyak. Di HP, tombol **+** yang selalu ada membuka lembar tangkap cepat dari halaman mana pun. Tangkapan baru muncul satu per satu untuk dipilah: **Hari ini**, **Nanti**, **Jadwalkan**, atau **Buang**. Kalau bingung mulai dari mana, **Pilihkan satu** akan memilihkan satu tugas dari Hari Ini (lihat gambar di atas).

Tangkapan yang belum dipilah sampai besok pagi otomatis pindah ke Tugas. Tugas Hari Ini yang belum selesai tetap di Hari Ini dengan penanda "dari hari sebelumnya", tanpa label terlambat.

### 2. Tugas dipecah jadi langkah kecil
Setiap tugas bisa punya daftar langkah yang bisa dicentang, diurutkan (lewat **Atur urutan**, atau diseret di komputer), dan ditambah kapan saja. Barisnya dibuat ramping supaya daftar panjang tidak terasa berat. Tugas otomatis selesai begitu semua langkahnya tercentang. Tugas juga bisa dimasukkan ke projek dan difilter menurut kerjaan.

<p align="center"><img src="docs/screenshots/langkah.png" alt="Tugas dengan langkah-langkah kecil" width="820"></p>

### 3. Mode Fokus dan timer
Mode Fokus menampilkan **satu langkah** saja dengan jam besar. Timer bisa dipilih cepat (10, 15, 25 menit) atau diisi **menit sendiri** dari 1 sampai 720. Ada kolom **"Ada yang terlintas?"** untuk mencatat pikiran yang mengganggu tanpa keluar dari fokus.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/fokus.png" alt="Mode Fokus dengan timer berjalan"></td>
    <td width="50%"><img src="docs/screenshots/fokus-timer.png" alt="Memilih timer atau mengisi menit sendiri"></td>
  </tr>
  <tr>
    <td align="center"><sub>Satu langkah, satu timer</sub></td>
    <td align="center"><sub>Tombol cepat atau menit sendiri</sub></td>
  </tr>
</table>

### 4. Beberapa tugas berjalan bersamaan
Keluar dari Mode Fokus tidak mengakhiri sesi. Setiap tugas yang berjalan tampil sebagai bar di atas halaman, dengan jam yang terus berjalan dan tombol **Lanjutkan** atau **Akhiri**. Cocok untuk kerja yang menunggu, misalnya proses render, masakan, atau cucian.

Saat waktu habis, bar berubah oranye, nada berbunyi (berulang tiap 10 detik sampai 1 menit), perangkat bergetar, dan notifikasi muncul.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/multi-sesi.png" alt="Dua tugas berjalan bersamaan"></td>
    <td width="50%"><img src="docs/screenshots/waktu-habis.png" alt="Bar berubah oranye saat waktu habis"></td>
  </tr>
  <tr>
    <td align="center"><sub>Dua sesi, masing-masing dengan timernya</sub></td>
    <td align="center"><sub>Waktu habis</sub></td>
  </tr>
</table>

### 5. Notifikasi dan bunyi
- Notifikasi **"Sedang dikerjakan"** menyebut nama tugas dan jam selesainya, dengan tombol **Selesai** dan **Akhiri sesi**.
- Notifikasi **"Waktu habis"** punya tombol **+5 menit** dan **Akhiri**.
- **Selalu tampil**: kalau notifikasi tugas berjalan digeser, ia muncul lagi sampai sesinya diakhiri. Bisa dimatikan.
- Halaman pengaturan menunjukkan status izin notifikasi, cara menyalakannya bila diblokir, dan tombol **Tes** untuk memeriksanya, termasuk tes 10 detik untuk dicoba saat layar terkunci.

<p align="center"><img src="docs/screenshots/notifikasi.png" alt="Pengaturan notifikasi dan bunyi" width="820"></p>

### 6. Tugas
Tempat aman untuk semua yang belum perlu dipikirkan hari ini. Pilih filter kerjaan untuk melihatnya per projek, atau filter catatan untuk melihat tugas dari satu catatan. Satu ketukan untuk memindahkannya ke Hari Ini.

<p align="center"><img src="docs/screenshots/nanti.png" alt="Halaman Tugas" width="820"></p>

### 7. Catatan
Catatan punya **judul dan isi** yang boleh panjang, cocok untuk notulen rapat, ide, atau rencana. Mengetik `- ` atau `1. ` lalu Enter melanjutkan **daftar poin atau bernomor**, `- [ ] ` membuat **kotak centang** yang bisa diketuk, dan Tab menggeser tingkat. Tombol bantu di atas kolom tulis memudahkan di HP. Semuanya tetap teks biasa, jadi pencarian, sinkron, dan cadangan tidak berubah. Daftar catatan bisa **difilter** (Catatan saja, Berjalan, Tuntas, per projek), **dicari**, **disematkan**, dan **diurutkan** menurut waktu: terakhir diubah, terbaru dibuat, atau terlama dibuat. Format tulisan lewat penanda: `**tebal**`, `*miring*`, `__garis bawah__` (tombol **B / I / U** atau Ctrl+B / I / U; catatan tetap teks biasa).

<p align="center"><img src="docs/screenshots/catatan.png" alt="Daftar catatan dengan filter dan urutan" width="820"></p>

Klik catatan untuk membuka **halaman detailnya**: isi lengkap, kapan dibuat dan diubah, dan daftar tugas yang lahir darinya. **Blok sebagian tulisan**, lalu tekan **+ Tugas dari catatan ini**, dan judul tugas langsung terisi. Satu catatan bisa melahirkan banyak tugas, bahkan ke projek yang berbeda. Statusnya dihitung otomatis: **Catatan** (belum ada tugas), **Berjalan**, atau **Tuntas**.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/catatan-detail.png" alt="Halaman detail catatan"></td>
    <td width="50%"><img src="docs/screenshots/catatan-jadi-tugas.png" alt="Membuat tugas dari tulisan yang diblok"></td>
  </tr>
  <tr>
    <td align="center"><sub>Detail catatan dan tugas-tugasnya</sub></td>
    <td align="center"><sub>Blok tulisan, jadikan tugas</sub></td>
  </tr>
</table>

### 8. Kerjaan dan projek
Susunan dua tingkat: **Kerjaan** (misalnya Kantor, Konten, Pribadi) berisi **Projek**. Projek bersifat pengelompokan dan arsip, tidak wajib: tugas boleh berdiri sendiri. Halaman **Projek** (dulu Dasbor) menampilkan progres setiap projek, dengan filter **Berjalan** (bawaan), **Selesai**, dan **Semua**. Kerjaan dan projek bisa diubah namanya atau dihapus, dan bisa dipulihkan dari Sampah.

<p align="center"><img src="docs/screenshots/dasbor.png" alt="Halaman Projek" width="820"></p>

### 8b. Jadwal dan tenggat
Dua tanggal **opsional** untuk menata, tanpa pengingat:
- **Jadwal**: "munculkan tugas ini di Hari Ini pada tanggal itu". Sebelum tanggalnya, tugas menunggu tenang di Tugas. Pada harinya ia pindah sendiri ke Hari Ini.
- **Tenggat**: penanda batas akhir. Tenggat dekat diberi warna hangat (bukan merah), dan tugas bertenggat tampil lebih dulu di daftar.

Atur dari tombol **Jadwalkan** (di Tugas dan saat memilah) atau dari panel tugas (ketuk **+ langkah**). Halaman **Jadwal** punya tampilan **Hari**, **Minggu** (tujuh hari), dan **Bulan** (ketuk sebuah hari untuk mengatur tugas di hari itu): di komputer seret tugas ke hari yang pas, di HP ketuk tugas lalu pilih tanggal. Hari yang terlalu padat diberi catatan lembut, supaya beban bisa diratakan sebelum menumpuk di hari terakhir.

Kartu **Perlu dilihat hari ini** di Hari Ini mengumpulkan tugas bertenggat dekat yang masih di Tugas, dan tugas yang sudah 14 hari diam di Tugas, supaya aman tidak berarti terlupakan. Kartu ini bisa ditutup untuk hari itu.

### 9. Selesai
Riwayat yang sudah beres, dikelompokkan menjadi hari ini, kemarin, 7 hari terakhir, dan lebih lama, dengan filter yang sama. Tugas bisa dibuka lagi kalau ternyata belum beres.

<p align="center"><img src="docs/screenshots/selesai.png" alt="Halaman Selesai" width="820"></p>

### 10. Cari dan Sampah
**Cari** (`Ctrl+K`) menelusuri tugas, langkah, dan catatan sekaligus. **Sampah** menyimpan tugas, catatan, projek, dan kerjaan yang dihapus selama 30 hari, dan semuanya bisa dipulihkan.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/cari.png" alt="Pencarian"></td>
    <td width="50%"><img src="docs/screenshots/sampah.png" alt="Sampah"></td>
  </tr>
</table>

### 11. Panduan di dalam aplikasi
Buka **Panduan** di bagian bawah menu samping (di HP: **Lainnya → Panduan**). Setiap fitur dijelaskan dengan bahasa sehari-hari **dan gambar contoh tampilannya**, dari "Mulai dalam satu menit" sampai cara memindahkan data ke HP baru. Pengguna baru disapa dengan tautan ke panduan ini. Gambar panduan ada di `docs/panduan/` dan baru dimuat saat bagiannya dibuka.

<p align="center"><img src="docs/screenshots/panduan.png" alt="Halaman Panduan" width="820"></p>

### 12. Pengaturan, saran, dan nilai
Bagian bawah menu samping dibuat ringkas: satu baris status (misalnya "Tersinkron · 09.12") ditambah **Panduan**, **Pengaturan**, dan **Sampah**. Baris status berubah jadi peringatan hanya kalau ada yang perlu dilakukan, misalnya belum pernah dicadangkan atau file data perlu izin. **Pengaturan** (di HP: **Lainnya**) mengumpulkan tampilan, penyimpanan & cadangan, sinkron, notifikasi, dan masukan dalam satu halaman.

Pengguna bisa **mengirim saran, laporan masalah, atau nilai bintang** langsung dari aplikasi, tanpa akun apa pun. Kirimannya masuk ke Google Form milik pengelola. Yang terkirim hanya isian formulir, versi aplikasi, alamat situs Langkah yang dipakai (supaya terlihat apakah masukan datang dari versi asli atau dari fork), serta jenis perangkat dan browser, tanpa data tugas atau catatan. Kalau sedang offline atau jaringan memblokir Google, masukan disimpan dulu di perangkat dan dikirim otomatis saat tersambung lagi, ditandai "tertunda" beserta waktu menulisnya. Ajakan memberi nilai muncul paling banyak sekali, setelah dua minggu pemakaian.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/pengaturan.png" alt="Halaman Pengaturan"></td>
    <td width="50%"><img src="docs/screenshots/saran.png" alt="Formulir saran dan nilai"></td>
  </tr>
  <tr>
    <td align="center"><sub>Pengaturan</sub></td>
    <td align="center"><sub>Saran & nilai</sub></td>
  </tr>
</table>

### 13. Di HP
Tata letaknya menyesuaikan layar kecil, dengan navigasi di bawah. Langkah bisa **dipasang sebagai aplikasi** (PWA) dengan ikon sendiri dan tetap terbuka tanpa internet.

<table>
  <tr>
    <td width="25%"><img src="docs/screenshots/hp-hari-ini.png" alt="Hari Ini di HP"></td>
    <td width="25%"><img src="docs/screenshots/hp-fokus.png" alt="Fokus di HP"></td>
    <td width="25%"><img src="docs/screenshots/hp-catatan.png" alt="Detail catatan di HP"></td>
    <td width="25%"><img src="docs/screenshots/hp-lainnya.png" alt="Menu Lainnya di HP"></td>
  </tr>
  <tr>
    <td align="center"><sub>Hari Ini</sub></td>
    <td align="center"><sub>Fokus</sub></td>
    <td align="center"><sub>Detail catatan</sub></td>
    <td align="center"><sub>Lainnya</sub></td>
  </tr>
</table>

---

## Di mana data disimpan

Langkah tidak punya server dan tidak butuh akun. Pengaturannya ada di **Pengaturan → Penyimpanan & cadangan** (di HP: **Lainnya → Penyimpanan & cadangan**).

```mermaid
flowchart TB
    A["<b>Browser perangkat ini</b><br>selalu ada, juga tanpa internet<br>(salinan kerja)"]
    A <-->|"dibaca dan ditulis terus,<br>digabung per item"| B["<b>File data di komputer</b><br>opsional, Chrome/Edge"]
    A -->|kapan saja kamu mau| C["File cadangan<br>(unduhan manual)"]
    A <-->|"disamakan dua arah"| D["<b>Repo privat di GitHub milikmu</b><br>opsional, untuk beberapa perangkat"]
    D <-->|"disamakan dua arah"| E["Browser perangkat lain"]
```

| Tempat | Kapan dipakai | Cara kerjanya |
|---|---|---|
| **Browser perangkat ini** | Selalu. | Setiap perubahan langsung tersimpan di `localStorage`. Ini salinan kerja yang membuat aplikasi cepat dan tetap jalan tanpa internet. Membersihkan data situs atau memakai mode penyamaran menghapusnya. |
| **Simpan data di file** | Opsional, Chrome atau Edge di komputer. | Kamu memilih satu file `.json` sebagai tempat data. Langkah **membaca** file itu saat dibuka, saat kamu kembali ke aplikasi, dan setiap 30 detik, lalu **menulis** ke sana setiap ada perubahan. Isi file dan browser digabung per item. Taruh filenya di folder OneDrive, Google Drive, atau Dropbox, dan komputer lain yang memakai folder itu ikut mendapat data yang sama. |
| **Cadangkan data** | Kapan saja. | Satu file cadangan berformat JSON. Di HP, **Kirim cadangan** membuka menu Bagikan, jadi file bisa langsung disimpan ke Google Drive, email, atau WhatsApp (sebagai `.txt`, karena menu Bagikan di Android tidak menerima `.json`). |
| **Sinkron antar perangkat** | Opsional, untuk laptop dan HP sekaligus. | Salinan di browser disamakan dua arah dengan satu file di repo GitHub privat milikmu. Lihat bagian berikut. |

Jadi:
- **Tanpa pengaturan apa pun**: data tersimpan di browser perangkat itu saja. Cadangkan sesekali supaya aman.
- **Dengan file data**: data tersimpan di file pilihanmu, dan browser memegang salinan kerjanya. Setelah browser dibuka ulang, Chrome biasanya meminta izin lagi untuk membuka file itu. Langkah menampilkan tombol **Buka file data** di atas halaman, dan perubahan yang dibuat sebelum izin diberikan tetap ditulis begitu file terbuka.
- **Dengan sinkron**: setiap perangkat menyimpan salinannya sendiri, dan semuanya disamakan lewat GitHub. Kalau satu perangkat hilang, datanya masih ada di perangkat lain dan di GitHub.

File data, sinkron, dan cadangan boleh dipakai bersamaan. Semuanya memakai cara penggabungan yang sama, jadi tidak saling menimpa.

Di browser yang mendukungnya, Langkah juga meminta **penyimpanan persisten** (`navigator.storage.persist()`) supaya browser tidak menghapus datanya sendiri saat memori hampir penuh. Chrome biasanya memberikannya setelah Langkah dipasang sebagai aplikasi atau notifikasi diizinkan. Statusnya terlihat di halaman Penyimpanan data.

### Memulihkan data dengan aman

Memulihkan bisa mengubah data di banyak tempat sekaligus, jadi alurnya dibuat supaya tidak ada yang berubah tanpa disadari:

1. **Pulihkan data**, lalu pilih file cadangan. Belum ada yang berubah.
2. Layar pemulihan menampilkan isi file dibanding data sekarang, lalu menawarkan dua cara:
   - **Gabungkan (disarankan)**: isi file ditambahkan, dan untuk item yang sama, versi yang terakhir diubah yang dipakai. Tidak ada yang dihapus.
   - **Ganti semuanya**: data dibuat persis seperti isi file. Layar ini menyebut apa saja yang ikut berubah, yaitu perangkat ini, file data, serta GitHub dan perangkat lain kalau sinkron aktif, lalu meminta konfirmasi kedua.
3. Sebelum mengganti, data yang sekarang disimpan dulu. Tombol **Urungkan** muncul setelahnya, dan **Batalkan pemulihan terakhir** tetap ada di halaman Penyimpanan data selama 7 hari.

Kalau sinkron aktif, **Riwayat versi** di halaman sinkron juga bisa mengembalikan data ke keadaan sebelumnya. Setiap sinkron tersimpan sebagai commit di repo datamu. Daftarnya menampilkan 5 versi terbaru lalu satu versi per hari, dan versi yang dipilih melewati layar pemulihan yang sama.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/pulihkan.png" alt="Layar pemulihan: Gabungkan atau Ganti semuanya"></td>
    <td width="50%"><img src="docs/screenshots/riwayat.png" alt="Riwayat versi di halaman sinkron"></td>
  </tr>
  <tr>
    <td align="center"><sub>Gabungkan atau ganti semuanya</sub></td>
    <td align="center"><sub>Riwayat versi dari GitHub</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/screenshots/penyimpanan.png" alt="Halaman Penyimpanan data" width="820"></p>

---

## Pakai di beberapa perangkat (opsional)

Lewati bagian ini kalau kamu hanya memakai satu perangkat. Kalau semua perangkatmu komputer, cara yang lebih sederhana adalah **Simpan data di file** dengan file di folder OneDrive atau Google Drive.

Karena tidak ada server Langkah, data dari beberapa perangkat disamakan lewat **satu repositori privat di akun GitHub milikmu sendiri**. GitHub di sini hanya dipakai sebagai tempat penitipan file yang gratis dan privat. Kamu tidak perlu bisa coding. Cukup punya akun GitHub (gratis) dan melakukan persiapan sekali, sekitar 5 menit.

### Persiapan, sekali saja
1. Daftar di [github.com](https://github.com/signup) kalau belum punya akun.
2. Buat [repositori baru](https://github.com/new): beri nama `langkah-data`, pilih **Private**, centang **Add a README file**, lalu **Create repository**.
3. Buat [token akses](https://github.com/settings/personal-access-tokens/new), semacam kunci khusus untuk Langkah:
   - **Expiration**: pilih masa berlaku, misalnya 1 tahun.
   - **Repository access**: **Only select repositories**, lalu pilih `langkah-data`.
   - **Permissions**: tambahkan **Contents**, lalu pilih **Read and write**.
   - Tekan **Generate token**, lalu salin tokennya (diawali `github_pat_`). Token hanya ditampilkan sekali, jadi simpan di tempat aman.
4. Di Langkah buka **Sinkron antar perangkat**, isi `nama-akun/langkah-data` dan token tadi, lalu tekan **Hubungkan dan sinkron**.
5. Di perangkat lain, buka Langkah dan ulangi langkah 4 dengan nama repo dan token yang sama.

Data yang sudah ada di perangkat itu **digabung**, tidak ditimpa. Saat token kedaluwarsa, buat token baru dan hubungkan lagi.

Petunjuk yang sama, lengkap dengan tautan langsungnya, juga ada di halaman sinkron di dalam aplikasi.

<p align="center"><img src="docs/screenshots/sinkron.png" alt="Petunjuk sinkron di aplikasi" width="820"></p>

### Cara kerjanya

```mermaid
sequenceDiagram
    participant L as Laptop
    participant G as GitHub (repo privat)
    participant H as HP
    L->>L: kamu menambah tugas (tersimpan di browser)
    L->>G: kirim perubahan (beberapa detik kemudian)
    H->>G: cek perubahan (saat dibuka / berkala)
    G-->>H: data terbaru
    H->>H: gabung per item, yang terbaru dipakai
```

- **Kapan disamakan**: saat aplikasi dibuka, saat kamu kembali ke aplikasi, beberapa detik setelah ada perubahan, dan secara berkala selama aplikasi terbuka. Perubahan yang belum terkirim juga dikirim saat kamu pindah ke aplikasi lain.
- **Digabung per item**: setiap tugas, catatan, projek, dan kerjaan dibandingkan satu per satu. Yang terakhir diubah yang dipakai. Dua perangkat yang mengubah hal berbeda tidak saling menimpa.
- **Penghapusan ikut tersinkron**: item yang dihapus di satu perangkat tidak muncul lagi dari perangkat lain.
- **Sesi fokus ikut tersinkron**: tugas yang dimulai di laptop terlihat sedang berjalan di HP.
- **Offline tidak masalah**: perubahan tetap tersimpan di perangkat dan dikirim saat tersambung lagi.

### Pengaturan sinkron

Setelah tersambung, halaman sinkron punya dua pengaturan. Keduanya berlaku per perangkat, jadi HP bisa diatur lebih hemat daripada laptop.

| Pengaturan | Pilihan | Penjelasan |
|---|---|---|
| **Kirim otomatis setelah ada perubahan** | Nyala (bawaan) / Mati | Nyala: setiap perubahan, termasuk Mulai dan Akhiri sesi fokus, dikirim beberapa detik kemudian. Mati: perubahan dikumpulkan dan dikirim saat jadwal cek berikutnya atau saat kamu menekan **Sinkron sekarang**. Aplikasi menandai kalau ada perubahan yang belum terkirim. |
| **Cek perubahan dari perangkat lain** | Tiap 1, 2 (bawaan), 5, 15, atau 30 menit, atau Tidak berkala | Hanya berjalan saat aplikasi terbuka dan terlihat. Dengan **Tidak berkala**, data tetap disamakan saat aplikasi dibuka, saat kamu kembali ke aplikasi, dan saat menekan Sinkron sekarang. |

<p align="center"><img src="docs/screenshots/sinkron-pengaturan.png" alt="Pengaturan sinkron" width="820"></p>

<details>
<summary><b>Detail teknis sinkron</b></summary>

- Memakai GitHub Contents API (`GET` dan `PUT` satu file `data.json`) langsung dari browser.
- Penggabungan per item berdasarkan `updatedAt`. Penghapusan dicatat sebagai *tombstone* selama 60 hari.
- Konflik tulis (HTTP 409/422) dicoba ulang otomatis sampai 3 kali.
- Pengecekan memakai `ETag` dan permintaan bersyarat. Kalau tidak ada perubahan, GitHub membalas `304` tanpa isi, dan itu tidak menghabiskan batas API. Pengecekan beruntun dalam 20 detik diabaikan.
- Kalau token ditolak atau kedaluwarsa (HTTP 401/403), aplikasi berhenti mencoba sendiri sampai kamu menekan **Sinkron sekarang**.
- Token disimpan di `localStorage` perangkat itu saja dan hanya dikirim ke `api.github.com`. Token tidak ikut dalam file cadangan.

</details>

---

## Memakai Langkah

| Cara | Langkah |
|---|---|
| **Langsung di web** | Buka **https://farhanimaduddin.me/langkah/** |
| **Pasang di HP (Android)** | Buka alamat di atas di Chrome, pilih ⋮ lalu **Pasang aplikasi**. Saat pertama menekan **Mulai**, izinkan notifikasi. |
| **Pasang di laptop** | Di Chrome atau Edge, klik ikon pasang di kolom alamat. |
| **iPhone** | Safari → Bagikan → **Tambahkan ke Layar Utama**. Notifikasi butuh iOS 16.4 ke atas, dan tombol aksi notifikasi tidak tersedia. |
| **Coba data contoh** | **Pengaturan → Penyimpanan & cadangan → Pulihkan data**, lalu pilih `data-contoh.json` dari repo ini dan pilih **Gabungkan** atau **Ganti semuanya**. |
| **Membuka file `index.html` langsung** | Bisa, tapi browser membatasi beberapa fitur untuk file lokal: tombol di notifikasi, notifikasi yang muncul lagi, dan pemasangan aplikasi tidak tersedia, dan izin notifikasi bisa tidak terbaca dengan benar. Data di versi file juga terpisah dari versi web. Untuk pemakaian sehari-hari, pakai alamat web. |

### Pintasan keyboard
| Tombol | Fungsi |
|---|---|
| `/` | Tangkap cepat |
| `Ctrl+K` | Cari |
| `Enter` | Simpan sebagai tugas |
| `Ctrl+Enter` | Simpan sebagai catatan, atau simpan perubahan catatan |
| `Esc` | Batalkan pengeditan |

---

## Cara kerja

### Alur sebuah tugas

```mermaid
flowchart LR
    A([Tangkap pikiran]) --> B{Dipilah}
    B -->|Hari ini| C[Hari Ini]
    B -->|Nanti| D[Nanti]
    B -->|Buang| E[Sampah]
    B -.->|Tidak dipilah,<br>besok pagi| D
    C -->|Mulai| F((Fokus))
    F -->|Selesai| G[Selesai]
    C -->|Tunda| D
    D -->|Ke Hari Ini| C
    G -->|Buka lagi| C
    E -->|Pulihkan, 30 hari| B
```

### Struktur data

```mermaid
erDiagram
    KERJAAN ||--o{ PROJEK : berisi
    PROJEK  ||--o{ TUGAS  : mengelompokkan
    CATATAN ||--o{ TUGAS  : melahirkan
    TUGAS   ||--o{ LANGKAH : "dipecah jadi"
    TUGAS   ||--o| SESI_FOKUS : "sedang dikerjakan"
```

Semuanya disimpan sebagai satu objek JSON di `localStorage` browser (kunci `langkah.v1`). Setiap item punya `updatedAt` yang otomatis diperbarui saat isinya berubah, dan itu yang dipakai untuk menggabungkan data saat sinkron.

### Notifikasi di latar

```mermaid
sequenceDiagram
    participant H as Halaman Langkah
    participant SW as Service worker
    participant N as Notifikasi HP
    H->>SW: daftar sesi yang berjalan
    H->>N: "Sedang dikerjakan" + tombol Selesai / Akhiri
    N-->>SW: digeser pengguna
    SW->>N: tampilkan lagi (tanpa bunyi) selama sesi berjalan
    N-->>SW: tombol ditekan
    SW->>H: buka aplikasi, jalankan aksinya
```

### Teknologi
- **Satu file `index.html`**: HTML, CSS, dan JavaScript murni. Tanpa framework, tanpa build, tanpa dependensi.
- Tampilan dibuat dari string HTML, dengan satu pendengar event untuk semua klik (event delegation).
- **Simpan data di file** memakai File System Access API. Izin file disimpan di IndexedDB, dan isi file digabung dengan fungsi yang sama dengan sinkron.
- `manifest.webmanifest` dan `sw.js` membuatnya bisa dipasang, terbuka tanpa internet, dan menangani tombol notifikasi. Service worker memakai strategi jaringan dulu, jadi versi baru langsung terambil.
- Bunyi dibuat langsung dengan Web Audio, tanpa berkas suara.

---

## Privasi dan keamanan

- **Tanpa server, tanpa akun, tanpa analitik.** Tidak ada data yang dikirim ke pihak lain, kecuali ke GitHub dan hanya bila kamu mengaktifkan sinkron.
- **Repositori ini tidak berisi data pribadi siapa pun.** Isinya hanya kode dan data contoh.
- **Token GitHub** disimpan di browser perangkat itu saja. Pakai token **fine-grained** yang dibatasi ke satu repo data, hanya izin Contents, dan beri masa berlaku. Jangan memakai token berizin luas.
- Untuk memutus akses di sebuah perangkat, pakai **Putuskan di perangkat ini**, lalu cabut tokennya di GitHub bila perlu.
- Di komputer bersama, sebaiknya jangan menghubungkan sinkron atau menyimpan data di browser itu.

## Batasan yang perlu diketahui

- **Notifikasi di latar.** Bunyi di aplikasi hanya terdengar selama aplikasinya terbuka. Kalau Android membekukan aplikasi, notifikasi "Waktu habis" bisa terlambat sampai aplikasi dibuka lagi, tapi jamnya tetap benar. Atur baterai ke **Tidak dibatasi** untuk mengurangi hal ini.
- **Hitung mundur di notifikasi** tidak tersedia untuk aplikasi web, jadi notifikasi menampilkan jam selesainya.
- **Notifikasi yang benar-benar tidak bisa digeser** tidak tersedia untuk web. Sebagai gantinya, notifikasi muncul lagi setelah digeser.
- **Tombol aksi di notifikasi** didukung Chrome di Android serta Chrome dan Edge di komputer, tidak di iOS.
- **Simpan data di file** hanya ada di Chrome dan Edge di komputer, dan browser biasanya meminta izin lagi setiap kali dibuka ulang.
- **Formulir masukan** tidak punya perlindungan spam selain batas satu kiriman per 30 detik di aplikasi, dan rata-rata nilai belum ditampilkan di aplikasi.
- **Sinkron tidak real-time**: perangkat lain menerima perubahan sesuai jadwal cek, atau saat aplikasinya dibuka.

---

## Kontribusi dan saran

Langkah terbuka untuk siapa saja.

### Fork dan pakai sendiri
Silakan **fork** repo ini dan ubah sesukamu, misalnya mengganti bahasa, warna, atau menambah fitur untuk kebutuhanmu sendiri. Untuk meng-hosting versimu:
1. Tekan **Fork** di kanan atas halaman repo ini.
2. Di repo hasil fork, buka **Settings → Pages**, pilih cabang `main` dan folder `/ (root)`, lalu **Save**.
3. Beberapa menit kemudian aplikasimu bisa dibuka di `https://nama-akun.github.io/langkah/`.

### Saran fitur, laporan masalah, dan nilai
- **Pengguna biasa**: di aplikasi buka **Pengaturan → Kirim saran atau beri nilai**. Tidak perlu akun apa pun.
- **Developer**: buka tab **[Issues](https://github.com/dudin12/langkah/issues/new/choose)** dan pilih **Saran fitur** atau **Laporan masalah**. Ini cocok untuk laporan teknis dan diskusi kode.

### Formulir masukan di fork-mu
Formulir masukan mengirim ke Google Form milik pengelola repo ini. Kalau kamu meng-hosting fork sendiri, ganti tujuannya supaya masukan pengguna versimu masuk ke formulirmu:
1. Buat Google Form dengan 5 pertanyaan **Jawaban singkat**, semuanya tidak wajib: Jenis masukan, Nilai (1-5), Pesan, Email (opsional), dan Info perangkat. Biarkan "Kumpulkan alamat email" pada **Jangan kumpulkan**, lalu **Publikasikan** untuk siapa saja yang memiliki link.
2. Ambil ID setiap pertanyaan lewat **⋮ → Dapatkan link yang sudah diisi otomatis**. Isi setiap kolom, ambil linknya, dan ID-nya berbentuk `entry.123456789`.
3. Di `index.html`, cari `var FB=` lalu ganti `action` dengan `https://docs.google.com/forms/d/e/<ID-formulir>/formResponse` dan isi kelima `entry`-nya. Kosongkan `action` untuk menyembunyikan formulir dan hanya menampilkan tautan GitHub.

### Mengirim perubahan kode
1. Fork repo ini dan buat cabang baru untuk perubahanmu.
2. Ubah `index.html`, lalu buka langsung di browser untuk mencoba. Tidak ada build atau dependensi.
3. Coba di layar lebar dan layar HP (DevTools → mode perangkat), dan pastikan data lama tetap terbaca.
4. Kirim **Pull Request** dengan penjelasan singkat: apa yang berubah, kenapa, dan tangkapan layar bila tampilannya berubah.

Beberapa pegangan supaya Langkah tetap konsisten:
- **Tetap satu file dan JavaScript murni**, tanpa framework, build, atau layanan pihak ketiga.
- **Tetap tenang**: tidak ada warna merah untuk "terlambat", tidak ada angka yang menghakimi, dan setiap aksi bisa dibatalkan.
- **Teks antarmuka berbahasa Indonesia** yang ramah dan sederhana.
- **Data pengguna adalah prioritas**: perubahan struktur data harus tetap bisa membaca data versi lama.
- Kalau mengubah `sw.js`, naikkan versi cache di dalamnya supaya pengguna mendapat versi baru.

## Lisensi

[MIT](LICENSE). Bebas dipakai, diubah, dan dibagikan, termasuk untuk keperluan komersial, selama pemberitahuan lisensinya tetap disertakan.

## Isi repositori

```
index.html              seluruh aplikasi (HTML + CSS + JS)
manifest.webmanifest    metadata pemasangan sebagai aplikasi
sw.js                   service worker: cache offline, tombol notifikasi, notifikasi yang muncul lagi
icon-192.png, icon-512.png
data-contoh.json        data contoh untuk mencoba
docs/screenshots/       tangkapan layar di README ini
docs/panduan/           gambar untuk halaman Panduan di dalam aplikasi
.github/ISSUE_TEMPLATE/ formulir saran fitur dan laporan masalah
LICENSE                 lisensi MIT
```

---

<div align="center">
<sub>Satu langkah kecil sudah cukup untuk mulai.</sub>
</div>
