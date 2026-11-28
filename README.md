# Matriks Pengawas Ujian

Aplikasi web untuk membantu admin menyusun jadwal pengawas ujian dengan cara **seret dan lepas (drag and drop)** atau **ketik nama langsung**, lengkap dengan pengecekan bentrok, ringkasan per pengawas, dan ekspor ke Excel.

Semua proses berjalan **di browser**. File Excel Anda tidak diunggah ke server mana pun.

**Buka aplikasi:** https://yudhapriaw.github.io/matriks-pengawas/

---

## Fitur

- Menyusun jadwal dengan **drag and drop** dari daftar pengawas ke kotak jadwal, atau **mengetik nama** di kotak (ada saran nama otomatis).
- **Pencegah bentrok:** satu pengawas tidak bisa ditempatkan di dua ruang pada hari dan jam yang sama, termasuk jam yang saling beririsan dan lintas program (S1 dan S2).
- **Jadwal dikelompokkan per hari** dan jam diurutkan dari pagi sampai sore.
- **Dukungan beberapa program** (misalnya S1 dan S2) dengan warna berbeda: S1 biru, S2 oranye. Pengawas yang sudah terisi dari data (misalnya S1) bisa dimuat langsung.
- **Ringkasan per pengawas:** melihat setiap orang mengawas di hari, jam, dan ruang mana, serta jumlah tugasnya.
- **Ekspor Excel:** matriks pengawas x sesi, daftar per ruang, dan ringkasan per pengawas.
- **Tersimpan otomatis** di browser, dan bisa **disimpan sebagai file cadangan (.json)** untuk dipindahkan ke perangkat lain.

---

## Mulai cepat

1. Buka aplikasi, klik **Unduh Contoh** untuk mendapatkan file Excel contoh, lalu isi dengan data Anda.
2. Klik **Unggah Excel** dan pilih file tersebut.
3. Seret nama pengawas dari panel kiri ke kotak jadwal (atau ketik namanya di kotak).
4. Klik **Ekspor Excel** untuk menyimpan hasilnya.

---

## Format file Excel

Satu file Excel dengan **dua sheet** bernama `Jadwal` dan `Pengawas`. Nama kolom tidak membedakan huruf besar/kecil, dan spasi atau garis bawah diabaikan.

### Sheet `Jadwal`

| Kolom | Wajib | Keterangan |
|---|---|---|
| `Tanggal` | Ya | Tanggal ujian, misalnya `2026-12-01`, `1/12/2026`, atau `1 Desember 2026`. Boleh juga berisi hari dan jam sekaligus, misalnya `Senin, 12 Oktober 2026, 07:30 - 09:00` (akan dipecah otomatis). |
| `Ruang` | Ya | Nama ruang ujian. |
| `Sesi` | Tidak* | Nomor sesi atau jam, misalnya `1` atau `08.00-10.00`. |
| `Jam` | Tidak | Jam ujian, misalnya `08.00-10.00`. Dipakai untuk mengurutkan dan menampilkan jam. |
| `Mata_Kuliah` | Tidak | Ditampilkan tebal di kartu ujian. |
| `Dosen` | Tidak | Jika dosen pengampu ditempatkan mengawas ujiannya sendiri, muncul peringatan kuning. |
| `Jumlah_Pengawas` | Tidak | Jumlah pengawas per ruang. Bawaan: 2. |
| `Program` | Tidak | Misalnya `S1` atau `S2`. Memunculkan tab dan warna per program. |
| `Pengawas_1`, `Pengawas_2`, ... | Tidak | Isi bila pengawasnya sudah ada (misalnya data S1). Beberapa nama dalam satu sel dipisah titik koma. |

\* Jika kolom `Sesi` tidak ada, jam diambil dari kolom `Jam` atau dari isi kolom `Tanggal`.

Contoh:

| Tanggal | Sesi | Jam | Ruang | Mata_Kuliah | Jumlah_Pengawas | Program | Pengawas_1 |
|---|---|---|---|---|---|---|---|
| 2026-12-01 | 1 | 08.00-10.00 | R101 | Agronomi | 2 | S1 | Pak Joko |
| 2026-12-01 | 2 | 08.30-10.30 | R201 | Manajemen Lahan | 2 | S2 | |

### Sheet `Pengawas`

| Kolom | Wajib | Keterangan |
|---|---|---|
| `Nama` | Ya | Nama pengawas. |
| `Maks_Per_Hari` | Tidak | Batas jumlah sesi per hari. Bawaan: 2. |
| `Tidak_Bisa` | Tidak | Tanggal atau waktu yang tidak tersedia, dipisah titik koma. Contoh: `2026-12-02` (seharian) atau `2026-12-01\|2` (hanya sesi tertentu, ditulis persis seperti kolom `Sesi`). |

> Nama pengawas yang muncul di kolom `Pengawas_x` tetapi belum ada di sheet `Pengawas` akan ditambahkan otomatis ke daftar.

---

## Cara menyusun jadwal

| Cara | Langkah |
|---|---|
| **Seret dan lepas** | Seret nama dari panel kiri ke kotak "ketik / seret nama". Nama yang sudah terisi juga bisa diseret ke kotak lain. |
| **Ketik nama** | Klik kotak, ketik nama, lalu tekan **Enter** atau klik di luar kotak. Pilih dari saran bila muncul. Nama yang belum ada ditambahkan sebagai pengawas baru. |
| **Ubah nama** | Klik dua kali nama yang sudah terisi, ketik nama baru, lalu **Enter** (batal dengan **Esc**). |
| **Layar sentuh** | Ketuk nama di panel kiri (akan disorot), lalu ketuk kotak tujuan. Ketuk lagi nama yang disorot untuk membatalkan pilihan. |
| **Hapus tugas** | Klik **×** di sebelah nama pada kotak jadwal atau pada halaman ringkasan. |
| **Hapus pengawas dari daftar** | Arahkan kursor ke nama di panel kiri, lalu klik **×** kecil. Jika pengawas itu punya tugas, akan ada konfirmasi dan tugasnya ikut dikosongkan. |
| **Kosongkan semua** | Tombol **Kosongkan Semua** menghapus seluruh penugasan (daftar pengawas tetap). |

---

## Aturan bentrok dan peringatan

| Tampilan | Arti |
|---|---|
| **Kartu memudar dengan bingkai merah** saat menyeret | Pengawas itu sudah bertugas di waktu yang sama (atau jam yang beririsan) di ruang lain, sehingga tidak bisa ditempatkan di sana. Penempatan ditolak dan muncul pesan. |
| **Kotak merah** | Bentrok yang sudah ada di data awal (misalnya dari kolom `Pengawas_x`). |
| **Kotak kuning dengan tanda ⚠** | Penempatan tetap diizinkan, tetapi melanggar salah satu aturan lunak: tanggal ditandai `Tidak_Bisa`, pengawas adalah tendik atau dosen pengampu ujian itu, atau melebihi `Maks_Per_Hari`. Arahkan kursor ke kotak untuk melihat alasannya. |

Jam yang hanya bersambung (misalnya selesai 10.00 dan mulai 10.00) tidak dianggap bentrok.

---

## Ringkasan per pengawas

Klik **Ringkasan Pengawas** untuk melihat kartu tiap pengawas berisi jumlah tugas dan jadwalnya per hari (jam, ruang, mata kuliah, dan program). Dari halaman ini Anda juga bisa menghapus tugas dan menyembunyikan pengawas yang belum bertugas. Klik **Kembali ke Jadwal** untuk kembali.

---

## Ekspor Excel

Tombol **Ekspor Excel** menghasilkan file `jadwal_pengawas.xlsx` dengan sheet:

- **Matrix**: baris berisi pengawas, kolom berisi sesi, sel berisi ruang, ditambah total tugas.
- **Daftar**: setiap ujian beserta pengawasnya.
- **Ringkasan**: satu baris per tugas (pengawas, hari, jam, ruang, mata kuliah, program).
- **Matrix S1**, **Matrix S2**, dan seterusnya: matriks per program (jika kolom `Program` dipakai).

---

## Penyimpanan dan cadangan

- Setiap perubahan **tersimpan otomatis di browser** Anda. Saat halaman dibuka lagi, jadwal akan dimuat kembali.
- Data tersimpan per browser dan per alamat halaman. Data tidak muncul di perangkat lain, di browser lain, atau di jendela InPrivate/Incognito (hilang saat ditutup). Menghapus data situs di browser juga menghapusnya.
- Mengunggah Excel baru **menimpa** isi yang tersimpan.
- Gunakan **Simpan Cadangan** untuk mengunduh seluruh isi jadwal sebagai file `.json`, dan **Buka Cadangan** untuk memuatnya kembali (di perangkat mana pun, termasuk untuk bergantian dengan rekan).
- Sebagai pengaman tambahan, klik **Ekspor Excel** secara berkala dan simpan file hasilnya.

---

## Menjalankan sendiri

Aplikasi ini hanya satu file HTML.

**Di komputer:** simpan file sebagai `index.html`, lalu buka dengan browser (klik dua kali).

**Di GitHub Pages:**
1. Unggah `index.html` ke repositori (jangan di dalam folder).
2. Buka **Settings**, **Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
3. Setelah 1 sampai 2 menit, situs aktif di `https://NAMA-AKUN.github.io/NAMA-REPO/`.

> Untuk pembaruan, unggah ulang seluruh `index.html` (disarankan dibanding mengedit satu baris di editor GitHub, karena satu karakter yang salah bisa menghentikan seluruh skrip). Tulisan versi kecil (misalnya `v15-nov`) di judul halaman membantu memastikan file terbaru sudah aktif.

Aplikasi memuat pustaka pembaca Excel (SheetJS) dari CDN, jadi **perlu koneksi internet** saat pertama dibuka.

---

## Pemecahan masalah

| Masalah | Solusi |
|---|---|
| Halaman 404 di GitHub Pages | Pastikan nama file tepat `index.html` dan berada di akar repositori. Tunggu 1 sampai 2 menit setelah perubahan. |
| Tombol tidak bereaksi, Excel tidak terbaca | Tekan F12, buka tab **Console**. Pesan merah (misalnya `SyntaxError`) berarti file rusak; unggah ulang file asli. Pesan `XLSX is not defined` berarti pustaka Excel gagal dimuat (cek koneksi internet). |
| Tampilan tidak berubah setelah pembaruan | Muat ulang paksa dengan **Ctrl+Shift+R** dan cek tulisan versi di judul. |
| Jam tidak muncul | Pastikan ada kolom yang namanya mengandung `Jam`, `Waktu`, atau `Pukul`, atau tulis jam di kolom `Tanggal` (misalnya `Senin, 12 Oktober 2026, 07:30 - 09:00`). |
| Tanggal `Tidak_Bisa` tidak dikenali | Gunakan format `2026-12-01`, `1/12/2026` (hari/bulan/tahun), atau `1 Desember 2026`. Untuk sesi tertentu, tulis `tanggal\|sesi` persis seperti kolom `Sesi`. |
| Jadwal hilang setelah ditutup | Kemungkinan memakai jendela InPrivate/Incognito, browser berbeda, atau data situs dihapus. Pulihkan dari file cadangan (`.json`) atau Excel hasil ekspor. |

---

## Privasi

Seluruh data diproses dan disimpan hanya di browser Anda. Aplikasi tidak mengirim file Excel atau isi jadwal ke server. Tetap hindari menyimpan data pribadi sungguhan di repositori publik (misalnya jangan mengunggah file Excel berisi nama asli ke GitHub).

---

## Batasan

- Penyusunan dilakukan **manual** (tidak ada pembagian otomatis).
- Tidak ada kerja bersama secara langsung. Untuk bergantian, saling kirim file cadangan `.json`.
- Seret dan lepas paling nyaman di komputer. Di layar sentuh, gunakan cara ketuk nama lalu ketuk kotak.

---

## Kredit

Dibuat dengan bantuan Claude (Anthropic) melalui proses *vibe coding* berbasis prompt sederhana.
