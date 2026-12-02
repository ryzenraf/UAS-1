# 📚 Aplikasi Perpustakaan Mini (Java Console)

Proyek Ujian Akhir Semester (UAS) Mata Pelajaran Kejuruan **Pengembangan Perangkat Lunak dan Gim (PPLG)**.

---

## 👤 Identitas Pembuat

| Keterangan | Detail |
| :--- | :--- |
| **Nama Lengkap** | Rafi Rami Farugki |
| **Nomor Absen** | 28 |
| **Kelas** | X-PPLG |
| **Bahasa Pemrograman** | Java (Console / CLI) |
| **File Utama** | `PerpustakaanMini.java` |

---

## 📖 Deskripsi Aplikasi

**Aplikasi Perpustakaan Mini** adalah program manajemen perpustakaan berbasis konsol (*Command Line Interface*) yang dibangun menggunakan bahasa pemrograman **Java**. Aplikasi ini dirancang untuk membantu petugas perpustakaan dalam mengelola inventaris buku dan transaksi sirkulasi peminjaman secara terstruktur menggunakan struktur data *Array of Objects* (`Buku[] daftarBuku = new Buku[25]`).

### Fitur & Aturan Utama Sistem
* **Kapasitas Penyimpanan & Manajemen Rak:** Mampu menampung maksimal **25 buku** yang terbagi ke dalam **5 rak fisik** (`A1`, `A2`, `A3`, `A4`, dan `A5`), di mana setiap rak dibatasi maksimal **5 buku**.
* **Otomatisasi Status Ketersediaan:** Setiap buku baru yang ditambahkan otomatis memiliki status **`Tersedia`**. Status hanya dapat berubah menjadi **`Dipinjam`** melalui menu Peminjaman dan kembali menjadi **`Tersedia`** melalui menu Pengembalian.
* **Proteksi Data Buku Dipinjam:** Sistem memblokir penghapusan buku (`hapusBuku`) maupun peminjaman ganda (`pinjamBuku`) apabila buku sedang berstatus **`Dipinjam`**.
* **Pencarian Fleksibel (`cariBuku`):** Pencarian data buku pada menu Ubah, Hapus, Pinjam, dan Pengembalian dapat dilakukan menggunakan **nomor urut**, **kode buku**, maupun **judul buku**.
* **Perhitungan Denda Otomatis:** Menghitung denda keterlambatan pengembalian buku secara otomatis dengan tarif **`Rp 2.000 / hari`** (`telat * dendaPerHari`).

---

## 📂 Struktur Repository

```text
├── PerpustakaanMini.java       # Kode sumber utama aplikasi Java
├── README.md                   # Dokumentasi proyek
└── assets/                     # Folder penyimpanan gambar diagram, UI, dan output
    ├── use-case-diagram.png    # Gambar Use Case Diagram (Draw.io)
    ├── flowchart.png           # Gambar Flowchart Program (Draw.io)
    ├── ui-figma.png            # Gambar Rancangan Antarmuka / UI Mockup (Figma)
    └── screenshot-output.png   # Tangkapan layar hasil eksekusi program
```

---

## 🧩 Use Case Diagram

Diagram berikut menggambarkan interaksi antara aktor **Petugas Perpustakaan** dengan seluruh fungsi utama dan validasi yang ada di dalam **Sistem Aplikasi Perpustakaan Mini**:

![Use Case Diagram Aplikasi Perpustakaan Mini](assets/use-case-diagram.png)

* **Aktor:** Petugas Perpustakaan
* **Use Case Utama:** Menambah Data Buku, Menampilkan Data Buku, Mengubah Data Buku, Menghapus Data Buku, Meminjam Buku, dan Mengembalikan Buku.
* **Relasi Validasi (`<<include>>` & `<<extend>>`):** Validasi Kapasitas Rak (`A1–A5`), Pencarian Data Buku, Pesan Buku Tidak Ditemukan, Penolakan Aksi saat Status `Dipinjam`, serta Perhitungan Denda Keterlambatan.

---

## 🔄 Flowchart Program

Bagan alir berikut menjelaskan alur logika utama perulangan menu (`do-while`) dan percabangan (`switch-case`) dari program dimulai (`MULAI`) hingga ditutup (`SELESAI`):

![Flowchart Aplikasi Perpustakaan Mini](assets/flowchart.png)

---

## 🎨 Rancangan UI (Figma)

Rancangan antarmuka (*UI Mockup*) berikut memvisualisasikan tampilan setiap menu pada **Aplikasi Perpustakaan Mini** ke dalam bentuk antarmuka desktop modern:

![Rancangan UI Aplikasi Perpustakaan Mini](assets/ui-figma.png)

---

## ⚙️ Cara Menjalankan Program

1. Pastikan **Java Development Kit (JDK)** sudah terpasang di perangkat (atau gunakan aplikasi **Jvdroid** jika dijalankan melalui perangkat Android).
2. Unduh atau clone repository ini, lalu buka terminal/command prompt pada folder proyek.
3. Lakukan kompilasi file Java:
   ```bash
   javac PerpustakaanMini.java
   ```
4. Jalankan program:
   ```bash
   java PerpustakaanMini
   ```

> **Catatan Teknis:** Jika melakukan *copy-paste* kode, pastikan tidak ada karakter titik koma (`;`) sebelum baris `import java.util.Scanner;` di baris paling atas agar proses kompilasi berjalan tanpa error.

---

## 🛠️ Cara Menggunakan Setiap Fitur (Menu 1 – 7)

Saat program dijalankan, sistem akan menampilkan 7 pilihan menu utama. Masukkan angka `1` hingga `7` lalu tekan **Enter**:

### 1. Menu `1` — Tambah Data Buku (`tambahBuku()`)
Digunakan untuk mendaftarkan koleksi buku baru ke dalam sistem.
* Masukkan **Kode Buku** (contoh: `B01`), **Judul Buku**, **Nama Penulis**, **Tahun Rilis** (jika diisi `0` atau huruf, otomatis diisi `2026`), dan **Kategori Buku**.
* Sistem akan menampilkan sisa kapasitas setiap rak (`A1(0/5) | A2(0/5) | ...`). Pilih kode rak antara `A1` sampai `A5` yang belum penuh (kurang dari 5 buku).
* Buku tersimpan dengan status awal otomatis **`Tersedia`**.

### 2. Menu `2` — Tampilkan Data Buku (`tampilkanBuku()`)
Digunakan untuk melihat seluruh daftar buku yang tersimpan di perpustakaan.
* Menampilkan nomor urut, `[Kode Buku]`, judul, penulis, tahun rilis, kategori, lokasi rak, dan status buku.
* Jika buku berstatus **`Dipinjam`**, sistem turut menampilkan nama peminjam, kelas/NIS, tanggal pinjam, dan lama pinjam.
* Di bagian bawah daftar, sistem menampilkan ringkasan: `Total: X/25 | Tersedia: Y | Dipinjam: Z`.

### 3. Menu `3` — Ubah Data Buku (`ubahBuku()`)
Digunakan untuk memperbarui informasi buku yang sudah terdaftar.
* Masukkan **nomor urut**, **kode buku**, atau **judul buku** yang ingin diubah.
* Masukkan data baru untuk kode, judul, penulis, tahun rilis, kategori, dan lokasi rak baru (`A1–A5`).
* **Catatan:** Status buku (`Tersedia` atau `Dipinjam`) terkunci dan tidak dapat diubah melalui menu ini.

### 4. Menu `4` — Hapus Data Buku (`hapusBuku()`)
Digunakan untuk menghapus data buku dari daftar koleksi.
* Masukkan **nomor urut**, **kode buku**, atau **judul buku** yang akan dihapus.
* **Validasi:** Jika buku berstatus **`Dipinjam`**, sistem akan menolak penghapusan dan menampilkan peringatan bahwa buku harus dikembalikan terlebih dahulu.
* Jika berstatus **`Tersedia`**, ketik `y` untuk mengonfirmasi penghapusan atau `n` untuk membatalkan.

### 5. Menu `5` — Peminjaman Buku (`pinjamBuku()`)
Digunakan untuk mencatat transaksi peminjaman buku oleh siswa/anggota.
* Masukkan **nomor urut**, **kode buku**, atau **judul buku** yang ingin dipinjam.
* Pastikan buku berstatus **`Tersedia`** (buku yang sudah `Dipinjam` tidak dapat dipinjam kembali).
* Isi formulir peminjaman: **Nama Peminjam**, **Kelas / NIS**, **No. HP Peminjam**, **Tanggal Pinjam (`DD-MM-YY`)**, dan **Lama Pinjam (hari)** (default `7 hari` jika diisi `<= 0`).
* Status buku otomatis berubah menjadi **`Dipinjam`** dan sistem mencetak **Bukti Peminjaman**.

### 6. Menu `6` — Pengembalian Buku (`kembalikanBuku()`)
Digunakan untuk memproses pengembalian buku yang sedang dipinjam dan menghitung denda.
* Masukkan **nomor urut**, **kode buku**, atau **judul buku** yang dikembalikan (harus berstatus `Dipinjam`).
* Masukkan jumlah **keterlambatan dalam hari** (isi `0` jika tepat waktu). Sistem otomatis menghitung denda sebesar **`Rp 2.000 × hari keterlambatan`**.
* Ketik `y` untuk mengonfirmasi pengembalian. Status buku akan kembali menjadi **`Tersedia`** dan seluruh data peminjam di-reset menjadi `-`.

### 7. Menu `7` — Keluar (`Pilihan 7`)
Digunakan untuk mengakhiri perulangan menu utama, menutup `Scanner`, dan keluar dari program dengan aman.

---

## 📸 Screenshot Output Program

![Screenshot Output Aplikasi Perpustakaan Mini](assets/screenshot-output.png)