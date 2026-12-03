# Panduan Penggunaan Sistem SiBELA

**SiBELA (Sistem Belajar Bela Negara)** adalah media pembelajaran interaktif berbasis web (*Single Page Application*) untuk mata pelajaran **Pendidikan Pancasila Kelas X (Fase E) Kurikulum Merdeka** di **MA Palattae**. Aplikasi ini dirancang ringan, responsif untuk perangkat ponsel maupun laptop/komputer, serta tidak memerlukan akun atau kata sandi bagi siswa.

---

## Daftar Isi

1. [Gambaran Umum & Alur Belajar](#1-gambaran-umum--alur-belajar)
2. [Navigasi & Pengaturan Profil Siswa](#2-navigasi--pengaturan-profil-siswa)
3. [Pop-up Capaian & Tujuan Pembelajaran](#3-pop-up-capaian--tujuan-pembelajaran)
4. [Panduan Siswa per Tahap Pembelajaran](#4-panduan-siswa-per-tahap-pembelajaran)
   - [Tahap 1: Materi 1 — Sishankamnas Semesta (`#/modul1`)](#tahap-1-materi-1--sishankamnas-semesta-modul1)
   - [Tahap 2: Materi 2 — Peran Indonesia di Dunia (`#/modul2`)](#tahap-2-materi-2--peran-indonesia-di-dunia-modul2)
   - [Tahap 3: Kuis Evaluasi Bela Negara (`#/kuis`)](#tahap-3-kuis-evaluasi-bela-negara-kuis)
   - [Tahap 4: Mind Map Digital & Presentasi (`#/mindmap`)](#tahap-4-mind-map-digital--presentasi-mindmap)
5. [Pengiriman Rekap Nilai ke Guru](#5-pengiriman-rekap-nilai-ke-guru)
6. [Panduan Portal Guru (`#/portal-guru`)](#6-panduan-portal-guru-portal-guru)
7. [Menjalankan Secara Lokal & Konfigurasi](#7-menjalankan-secara-lokal--konfigurasi)
8. [Pemecahan Masalah Umum (Troubleshooting)](#8-pemecahan-masalah-umum-troubleshooting)

---

## 1. Gambaran Umum & Alur Belajar

SiBELA memandu peserta didik melalui 4 tahap pembelajaran berurutan yang selaras dengan Tujuan Pembelajaran (TP):

| Tahap | Menu / Rute | Tujuan Pembelajaran | Fokus Aktivitas |
| :--- | :--- | :--- | :--- |
| **Beranda** | `#/` atau `#/beranda` | — | Profil nama panggilan, pintasan modul, dan persentase progres (`0%–100%`). |
| **Tahap 1** | **Materi 1** (`#/modul1`) | **TP 10.D.6** | Video Sishankamnas, Infografik komponen & ciri Sishankamrata, Studi Kasus Interaktif, dan Lembar Analisis Kasus Lokal. |
| **Tahap 2** | **Materi 2** (`#/modul2`) | **TP 10.D.7** | Peta Geopolitik Interaktif (5 organisasi/misi), Infografik Politik Luar Negeri Bebas-Aktif, dan Studi Kasus (Tugas Cari Sumber Resmi). |
| **Tahap 3** | **Kuis** (`#/kuis`) | **TP 10.D.6 & 10.D.7** | Asesmen sumatif pilihan ganda (20 soal per paket modul), timer 30 detik/soal, pembahasan instan, dan kirim rekap nilai. |
| **Tahap 4** | **Mind Map** (`#/mindmap`) | **TP 10.D.8** | Kanvas peta pikiran interaktif (minimal 3 cabang ke topik utama), ekspor PNG, dan Form Simpulan Presentasi berbasis UUD 1945. |
| **Pendidik** | **Portal Guru** (`#/portal-guru`) | **TP 10.D.6 – 10.D.8** | Akses terlindungi PIN (`1234`), Sintaks Pembelajaran, Modul Ajar & Rubrik Penilaian, serta Rekap Nilai Google Sheets. |

> **Catatan Penyimpanan Data Siswa:** Seluruh nama panggilan, progres belajar, jawaban studi kasus, skor kuis, dan mind map disimpan secara lokal di browser perangkat menggunakan `localStorage`. Siswa tidak perlu login atau membuat akun.

---

## 2. Navigasi & Pengaturan Profil Siswa

### Tampilan Desktop / Laptop
- **Navbar Atas:** Menampilkan logo **SiBela**, menu utama (**Beranda**, **Materi 1**, **Materi 2**, **Kuis**, **Mind Map**), tombol **Portal Guru**, serta pill **Nama Siswa** di pojok kanan atas.
- Klik pill **Nama Siswa** kapan saja untuk mengubah nama panggilan.

### Tampilan Mobile / Ponsel
- **Bottom Navigation Bar:** Berisi 5 menu utama di bagian bawah layar (**Beranda**, **Materi 1**, **Materi 2**, **Kuis**, **Mind Map**).
- **Menu Drawer (Tombol Hamburger `☰`):** Berada di pojok kanan atas halaman Beranda untuk melihat kartu **Profil Siswa**, menekan tombol **Ubah** nama, berpindah halaman, atau membuka **Portal Guru (Pendidik)**.

### Mengisi Nama Panggilan Pertama Kali
1. Saat pertama kali membuka Beranda, pop-up **"Selamat Datang di SiBELA!"** akan muncul otomatis.
2. Ketik **Nama Panggilan** (minimal `2` karakter, maksimal `20` karakter).
3. Klik **Simpan & Lanjutkan**.

---

## 3. Pop-up Capaian & Tujuan Pembelajaran

Pada keempat halaman belajar (**Materi 1**, **Materi 2**, **Kuis**, dan **Mind Map**), sistem menyediakan pop-up **Sasaran Belajar** yang langsung muncul saat halaman dibuka.

Isi pop-up mencakup:
1. **Apa yang Akan Kamu Pelajari?** — Ringkasan materi atau aktivitas pada halaman tersebut.
2. **Capaian Pembelajaran (CP) - Elemen NKRI** — Kompetensi utama yang dituju.
3. **Tujuan Pembelajaran (TP) & KKTP** — Kode TP terkait beserta kriteria ketercapaiannya.

**Cara Menggunakan Pop-up:**
- Untuk menutup pop-up dan mulai belajar: klik tombol aksi di bagian bawah pop-up (misalnya **Mulai Belajar Sekarang**, **Mulai Kuis Sekarang**, atau **Buka Kanvas Mind Map**), klik tombol tutup **✕**, klik area gelap di luar kartu, atau tekan tombol **`Escape`** pada keyboard.
- Untuk membuka kembali informasi CP/TP kapan saja: klik tombol emas **"Capaian & Tujuan"** di bagian kanan header halaman.

---

## 4. Panduan Siswa per Tahap Pembelajaran

### Tahap 1: Materi 1 — Sishankamnas Semesta (`#/modul1`)

Halaman ini memiliki **3 sub-tab** utama di bawah header:

#### A. Tab Video
1. Putar video pembelajaran **Pertahanan Semesta** yang disematkan pada pemutar YouTube.
2. Setelah selesai menonton, klik tombol **"Tandai Telah Menonton"** di bawah pemutar video hingga status berubah menjadi **Sudah Ditonton** dan muncul banner **Target Tonton Tercapai! (100%)**.
3. Di bawah kartu video terdapat ringkasan **Tiga komponen Sishankamnas** (Utama, Cadangan, Pendukung). Klik **"Ketuk detail"** pada masing-masing kartu untuk membaca tugas pokok dan dasar hukumnya.

#### B. Tab Infografik
- Memuat informasi terstruktur mengenai **Tiga Ciri Sishankamrata** (*Kerakyatan*, *Kesemestaan*, *Kewilayahan*) dan rincian **3 Komponen Pertahanan**.
- Gunakan tombol **"Buka / Tutup Semua Detail"** di pojok kanan atas seksi untuk memperluas atau meringkas seluruh kartu sekaligus.

#### C. Tab Studi Kasus
Di dalam tab Studi Kasus tersedia **2 metode aktivitas**:

1. **1. Studi Kasus Interaktif (Penilaian Sistem)** *(aktif secara default)*
   - Baca narasi kasus kontekstual berjudul *"Operasi Kesiapsiagaan Pertahanan Semesta di Wilayah Pesisir Kepulauan"* yang terdiri dari 8 kalimat bernomor `[1]` s.d. `[8]`.
   - **Ketuk atau klik kalimat** di dalam teks narasi yang menurut Anda merupakan penerapan Sishankamrata yang tepat. Kalimat yang dipilih akan tersorot **warna hijau** dan penghitung pilihan (`X kalimat dipilih`) akan bertambah.
   - Klik **"Periksa Jawaban"** untuk mendapatkan evaluasi otomatis dari sistem:
     - Skor dihitung otomatis pada rentang `0–100` (`+20` poin untuk setiap kalimat benar yang dipilih, dan penalti `-15` poin untuk setiap pilihan keliru/distraktor).
     - Panel sebelah kanan (**Hasil Jawaban**) menampilkan **Skor**, predikat capaian, jumlah **Betul** dan **Salah**, daftar kalimat beserta alasan/pembahasannya, serta kalimat benar yang terlewat (jika ada).
   - Klik **"Reset Pilihan"** jika ingin mengulang pemilihan kalimat dari awal.

2. **2. Lembar Analisis Kasus Lokal (Penilaian Guru)**
   - **Langkah 1:** Pilih 1 dari 5 kategori ancaman nirmiliter (*Hoaks & Disinformasi*, *Penyalahgunaan Narkoba*, *Intoleransi & Ekstremisme*, *Kerusakan Lingkungan*, atau *Kemiskinan & Kesenjangan*).
   - **Langkah 2:** Tuliskan **Deskripsi Contoh Nyata di Sekitar** (minimal `50` karakter).
   - **Langkah 3:** Tuliskan **Gagasan Solusi Aksi Bela Negara** (minimal `50` karakter).
   - Klik **"Pratinjau Jawaban"** untuk memeriksa ringkasan isian sebelum disimpan.
   - Klik **"Simpan Lembar Analisis Guru"**. Data tersimpan pada perangkat dan menandai progres **Materi 1** selesai. Siswa tetap dapat mengubahnya melalui tombol **"Edit Jawaban"**.

---

### Tahap 2: Materi 2 — Peran Indonesia di Dunia (`#/modul2`)

Halaman ini memiliki **3 sub-tab** utama:

#### A. Tab Peta Interaktif
1. Halaman menampilkan peta dunia interaktif (**Leaflet.js**) beserta 5 titik organisasi/misi internasional Indonesia: **ASEAN**, **PBB**, **OKI**, **G20**, dan **Pasukan Garuda**.
2. **Ketuk marker pada peta** atau klik salah satu kartu pada bagian **Pilih Organisasi Internasional** di bawah peta.
3. Panel detail akan terbuka dari sisi kanan peta berisi informasi peran strategis Indonesia pada organisasi tersebut.
4. Setiap organisasi yang dibuka otomatis tercatat pada **Progress Eksplorasi** hingga mencapai `5 / 5` (`100%`).
5. Gunakan tombol **"Pusat Peta Dunia"** di pojok kiri atas peta jika ingin mengembalikan sudut pandang peta ke posisi awal.

#### B. Tab Infografik
- Mempelajari doktrin Politik Luar Negeri **Bebas Aktif** (Drs. Mohammad Hatta, *"Mendayung di Antara Dua Karang"*) serta tonggak sejarah diplomasi Indonesia (KAA 1955 & Gerakan Non-Blok, Pendiri & Episentrum ASEAN, Kontingen Garuda PBB, dan Presidensi G20 Bali).

#### C. Tab Studi Kasus
1. Siswa diminta menuliskan **3 Peran Diplomasi Indonesia** beserta tautan **Sumber Rujukan Resmi (URL)**.
2. Tersedia tombol pintasan **Rekomendasi Domain Resmi Terpercaya** (`kemlu.go.id`, `un.org`, `asean.org`, `g20.org`, `peacekeeping.un.org`) yang dapat diklik untuk membantu pengisian sumber.
3. Syarat validasi tiap nomor (`1` s.d. `3`):
   - **Uraian Peran Diplomasi:** minimal `30` karakter.
   - **URL Rujukan:** wajib diawali `http://` atau `https://` dengan format domain yang valid. Sistem otomatis memberi indikator apabila domain berasal dari sumber resmi terpercaya.
4. Klik **"Pratinjau Laporan"** untuk meninjau tabel ringkasan, lalu klik **"Simpan & Tuntaskan Modul 2"** untuk menyimpan tugas dan menandai progres **Materi 2** selesai.

---

### Tahap 3: Kuis Evaluasi Bela Negara (`#/kuis`)

#### 1. Layar Pembuka Kuis
- Menampilkan nama siswa aktif, aturan evaluasi (**KKTP ≥ 75**, **30 detik/soal**, **Instant Feedback**), serta pilihan paket evaluasi:
  - **Khusus Materi Modul 1: Sishankamnas** (`20` Soal)
  - **Khusus Materi Modul 2: Peran Internasional** (`20` Soal)
- Pilih paket yang diinginkan, lalu klik **"Mulai Pengerjaan Kuis"**.

#### 2. Saat Mengerjakan Soal
- Setiap soal memiliki batas waktu **30 detik** (indikator timer berubah warna menjadi kuning saat `≤ 10` detik dan merah berkedip saat `≤ 5` detik).
- Klik salah satu kartu opsi **A / B / C / D**, lalu klik tombol **"Jawab"**.
- **Pintasan Keyboard (Desktop):**
  - Tekan **`A`**, **`B`**, **`C`**, **`D`** (atau angka **`1`**, **`2`**, **`3`**, **`4`**) untuk memilih opsi.
  - Tekan **`Enter`** untuk mengirim jawaban yang dipilih.
  - Setelah pembahasan kunci jawaban muncul, tekan **`Enter`** atau **`Spasi`** untuk berpindah ke soal berikutnya.
- Jika waktu habis sebelum menjawab, sistem otomatis mengunci soal (mengirim opsi yang sempat dipilih, atau mencatat status **Waktu Habis**).
- Klik ikon keluar di kanan atas bar kuis jika ingin membatalkan sesi kuis.

#### 3. Layar Hasil & Review Pembahasan
- Menampilkan **Skor Akhir (`0–100`)**, status ketuntasan terhadap **KKTP ≥ 75** (*HASIL EVALUASI TUNTAS* atau *SARAN REMEDIAL PEMBELAJARAN*), statistik **Benar**, **Salah**, **Waktu Habis**, dan **Akurasi**.
- Tersedia filter review pembahasan (**Semua**, **Benar**, **Salah**) untuk meninjau kunci jawaban dan penjelasan tiap soal.
- Jika belum tuntas, klik **"Ulangi Kuis Evaluasi Sekarang"** atau pelajari kembali Modul 1 / Modul 2.

---

### Tahap 4: Mind Map Digital & Presentasi (`#/mindmap`)

#### 1. Menyusun Peta Pikiran pada Kanvas
- Di tengah kanvas terdapat topik utama **"Peran Indonesia di Dunia"**.
- **Menambahkan Gagasan:**
  - Seret (*drag*) kartu dari panel **Kartu Gagasan** (seperti *Pendiri ASEAN*, *Anggota Aktif PBB*, *Misi Pasukan Garuda*, dll.) ke area kanvas, atau **ketuk/klik** kartu gagasan untuk menempatkannya langsung ke kanvas.
  - Untuk membuat ide sendiri, isi kolom **"Tambah gagasan sendiri..."** (maksimal `48` karakter) lalu klik **Tambah**.
- **Mengatur Posisi & Tampilan Kanvas:**
  - Seret kartu gagasan di atas kanvas untuk mengatur tata letak.
  - Seret area kanvas yang kosong untuk menggeser tampilan (*pan*).
  - Gunakan tombol **`+` / `-`** untuk *zoom in/out*, **Pusatkan** untuk kembali ke tengah, dan **Reset** untuk mengosongkan kanvas.
- **Menghubungkan & Menghapus Cabang:**
  - Aktifkan tombol **"Mode Hubungkan"** pada toolbar kanvas (atau klik tombol hubungkan pada kartu), lalu klik **node tujuan** (misalnya node pusat **"Peran Indonesia di Dunia"** atau kartu gagasan lain) hingga garis cabang terbentuk.
  - Untuk menghapus garis cabang, cukup **klik langsung pada garis koneksi** tersebut.

#### 2. Validasi, Ekspor PNG & Simpulan Presentasi
1. Klik **"Simpan sebagai Gambar (PNG)"** kapan saja untuk mengunduh hasil mind map ke perangkat.
2. Pastikan minimal **3 cabang gagasan** terhubung langsung ke topik utama (**"Peran Indonesia di Dunia"**), terpantau melalui indikator `X / 3 Minimal Cabang`.
3. Klik **"Periksa Mind Map"**. Jika valid (`≥ 3` cabang ke topik utama), bagian **Form Simpulan Presentasi (Berbasis UUD 1945)** akan terbuka.
4. Lengkapi kedua kolom pada form:
   - **Simpulan peran Indonesia di dunia:** minimal `100` karakter.
   - **Dasar hukum UUD 1945:** klik tombol **"Lihat Contoh Pasal UUD 1945"** jika membutuhkan referensi konstitusional (Pembukaan UUD 1945 Alinea ke-4, Pasal 11, Pasal 13).
5. Klik **"Simpan & Selesai"** untuk menyimpan karya dan menandai progres **Tahap 4 (TP 10.D.8)** tuntas.

---

## 5. Pengiriman Rekap Nilai ke Guru

Widget **Kirim Rekap ke Guru** tersedia pada halaman **Hasil Kuis** (dan ringkasan progres terkait).

1. **Syarat Pengiriman:** Siswa harus menyelesaikan minimal 1 sesi kuis evaluasi (`#/kuis`) agar tombol kirim aktif (jika belum, status widget bertuliskan **Terkunci**).
2. **Data yang Dikirimkan (6 kolom):**
   - `nama`: Nama panggilan siswa (`sibela_nama`)
   - `skor`: Skor kuis tertinggi (`bestScore`)
   - `studiKasus`: Status pengisian Lembar Analisis Studi Kasus Modul 1 (`Sudah Diisi` / `Belum Diisi`)
   - `mindMap`: Status penyelesaian Mind Map Modul 4 (`Sudah Selesai` / `Belum Selesai`)
   - `organisasiPeta`: Jumlah organisasi peta yang telah dibuka di Modul 2 (misal `5/5 Organisasi`)
   - `timestamp`: Waktu pengiriman dari perangkat siswa
3. Klik tombol **"Kirim Rekap ke Guru"**. Jika berhasil, status berubah menjadi **Terkirim** (*"Data berhasil dikirim ke guru!"*) dan sistem otomatis mengunci tombol untuk mencegah pengiriman ganda.
4. Jika gagal karena koneksi terputus, sambungkan kembali internet lalu tekan **"Coba Lagi"**.

---

## 6. Panduan Portal Guru (`#/portal-guru`)

Portal Guru ditujukan khusus untuk pendidik guna mengakses perangkat ajar, rubrik asesmen, serta memantau rekap nilai siswa.

### A. Masuk ke Portal Guru (Verifikasi PIN)
1. Buka menu **Portal Guru** di navbar atas (desktop) atau di menu Drawer `☰` (mobile).
2. Masukkan **4 digit PIN keamanan guru** pada 4 kotak input PIN (PIN pengujian default: **`1234`**). Kotak PIN mendukung ketik langsung, navigasi tombol panah/`Backspace`, maupun *paste* 4 digit sekaligus.
3. Klik **"Buka Dashboard Guru"** (atau otomatis terverifikasi saat digit ke-4 terisi).
4. **Keamanan:** Jika salah memasukkan PIN sebanyak **5 kali**, akses akan dikunci sementara selama **30 detik**.
5. Sesi autentikasi tersimpan di `sessionStorage` selama tab browser aktif. Klik tombol **"Keluar"** di pojok kanan atas header Portal Guru apabila ingin mengakhiri sesi dan kembali ke mode siswa.

### B. Menu di dalam Dashboard Portal Guru

1. **Tab 1 — Petunjuk Pembelajaran**
   - Menampilkan **Sintaks Pembelajaran SiBELA di Kelas** (4 tahap pertemuan dengan pendekatan *Problem-Based Learning* dan pembelajaran berdiferensiasi, alokasi `2 x 45 Menit` per tahap).
   - Klik **"Cetak Panduan"** untuk mencetak halaman atau menyimpannya sebagai PDF melalui dialog cetak browser.

2. **Tab 2 — Modul Ajar & Rubrik**
   - **Alur Capaian & Tujuan Pembelajaran (ATP):** Rincian `TP 10.D.6`, `TP 10.D.7`, dan `TP 10.D.8` beserta KKTP masing-masing.
   - **Rubrik Asesmen Formatif (Presentasi Lisan & Studi Kasus):** Tabel skala `1–4` lengkap dengan bobot penilaian, rumus nilai akhir `(Total Skor Diperoleh / 20) x 100`, dan KKM `75.0`.
   - **Rubrik Asesmen Produk (Mind Map):** Tabel penilaian skala `1–4` untuk portofolio peta pikiran siswa.
   - Klik **"Cetak Rubrik (PDF)"** untuk mencetak atau mengekspor seluruh instrumen asesmen ke PDF.

3. **Tab 3 — Rekap Nilai Siswa (Google Sheets)**
   - Menampilkan pratinjau langsung (*live embed*) lembar kerja Google Sheets nilai kelas.
   - **Cara Menghubungkan Google Sheets:**
     1. Buka file Google Sheets rekap nilai di Google Drive.
     2. Publikasikan lembar kerja melalui **File > Share > Publish to web** (atau salin URL spreadsheet).
     3. Di Portal Guru tab **Rekap Nilai Siswa**, klik **"Konfigurasi Link"** (atau **"Ubah URL Spreadsheet"**).
     4. Tempel URL Google Sheets ke kolom **URL Google Sheets atau URL Publikasi Web (PubHTML)** lalu klik **"Simpan & Hubungkan"**. Sistem otomatis mengonversi URL Google Sheets standar menjadi format `pubhtml` embed.
   - Gunakan **"Segarkan Lembar"** untuk memuat ulang data terbaru dari spreadsheet atau **"Buka di Tab Baru"** untuk membuka Google Sheets secara penuh.

---

## 7. Menjalankan Secara Lokal & Konfigurasi

### A. Menjalankan Aplikasi di Komputer Lokal
Pastikan [Node.js](https://nodejs.org/) telah terpasang jika ingin mengompilasi CSS Tailwind:

```bash
# 1. Instal dependensi proyek
npm install

# 2. Kompilasi CSS Tailwind (build produksi)
npm run build:css

# Atau jalankan watch mode saat mengembangkan tampilan
npm run watch:css

# 3. Jalankan web server lokal (pilih salah satu)
npx serve .
```
Setelah server berjalan, buka alamat lokal yang ditampilkan (misalnya `http://localhost:3000`).

> **Penting:** Karena SiBELA menggunakan JavaScript ES Modules (`type="module"`), aplikasi harus dijalankan melalui web server lokal (seperti `npx serve .` atau ekstensi *Live Server*), bukan dengan membuka `index.html` langsung via protokol `file://`.

### B. Mengatur Endpoint Pengiriman Nilai Siswa (`config.js`)
Pengaturan tujuan pengiriman rekap nilai siswa berada di [`config.js`](../config.js):
- `METHOD`: Pilih `'apps-script'` (webhook JSON `doPost`) atau `'google-form'` (hidden form submit bebas CORS, direkomendasikan).
- `APPS_SCRIPT_URL`: Diisi URL Web App Google Apps Script (`/exec`) jika memakai metode `'apps-script'`.
- `GOOGLE_FORM_ACTION` & `GOOGLE_FORM_ENTRIES`: Diisi URL `/formResponse` dan ID `entry.xxxxxxx` Google Form jika memakai metode `'google-form'`.

Panduan teknis langkah demi langkah penyiapan Google Form dan Google Apps Script tersedia di [`docs/setup-google-sheets.md`](setup-google-sheets.md).

---

## 8. Pemecahan Masalah Umum (Troubleshooting)

| Kendala | Penyebab Umum | Solusi |
| :--- | :--- | :--- |
| **Halaman kosong / modul gagal dimuat saat dibuka lokal** | Membuka `index.html` langsung lewat `file://` sehingga ES Module diblokir CORS browser. | Jalankan melalui web server lokal (`npx serve .` atau VS Code Live Server). |
| **Nama atau progres belajar siswa hilang** | Data disimpan per browser/perangkat di `localStorage`, atau siswa membuka mode *Incognito/Private*. | Gunakan browser yang sama secara reguler tanpa mode penyamaran dan jangan hapus data situs sebelum mengirim rekap. |
| **Tombol "Kirim Rekap ke Guru" terkunci** | Siswa belum menyelesaikan sesi kuis evaluasi minimal 1 kali. | Selesaikan 1 paket soal di halaman **Kuis** (`#/kuis`) hingga layar hasil muncul. |
| **Gagal mengirim rekap ke guru** | Perangkat sedang offline, koneksi timeout (> 10 detik), atau URL di `config.js` belum dikonfigurasi benar. | Pastikan internet aktif lalu klik **Coba Lagi**. Jika tetap gagal, minta guru memeriksa konfigurasi [`config.js`](../config.js). |
| **Spreadsheet tidak tampil di Portal Guru** | URL Google Sheets belum dipublikasikan ke web atau masih berstatus privat. | Di Google Sheets pilih **File > Share > Publish to web**, lalu simpan ulang URL-nya lewat tombol **Ubah URL Spreadsheet** di Portal Guru. |
| **Pin Portal Guru terkunci 30 detik** | Salah memasukkan 4 digit PIN sebanyak 5 kali berturut-turut. | Tunggu hitungan mundur 30 detik selesai, lalu masukkan PIN yang benar (`1234` untuk PIN default pengujian). |
| **Form Simpulan di Mind Map masih terkunci** | Jumlah kartu gagasan yang terhubung langsung ke node pusat *"Peran Indonesia di Dunia"* kurang dari 3, atau tombol validasi belum diklik. | Hubungkan minimal 3 kartu gagasan langsung ke node tengah, lalu klik **"Periksa Mind Map"**. |
