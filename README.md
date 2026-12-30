# Praktikum 6 – Dasar Pemrograman (Bahasa C)

Repositori ini berisi kumpulan kode program C untuk **Praktikum 6** mata kuliah Dasar Pemrograman. Fokus utama praktikum ini adalah penerapan **array 1 dimensi** dan **array 2 dimensi**, mulai dari perhitungan statistik dasar, pencarian data, pengurutan (*sorting*), hingga pengolahan data berbentuk tabel.

## Identitas Mahasiswa

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Billy Arliansyah |
| **NIM** | 12046126024 |
| **Program Studi** | S1 Sistem Informasi |
| **Fakultas / Kampus** | Fakultas Teknologi dan Bisnis, Universitas Bakti Tunas Husada (BTH) Tasikmalaya |
| **Mata Kuliah** | Dasar Pemrograman (Daspro) |

## Daftar Kasus

| Kasus | Nama Program | File | Konsep Utama |
| :---: | :--- | :--- | :--- |
| 1 | Statistik Nilai 10 Mahasiswa | `kasus1.c` | Array 1D (`nilai[10]`), akumulasi total, `max`/`min`, *type casting* ke `float` |
| 2 | Pencarian Data Mahasiswa | `kasus2.c` | Array 1D (`nim[10]`), algoritma *Linear Search*, penggunaan `break` |
| 3 | Pengurutan Nilai Mahasiswa (*Descending*) | `kasus3.c` | Array 1D (`nilai[8]`), algoritma *Bubble Sort*, pertukaran nilai (`temp`) |
| 4 | Sistem Penilaian Kelas (3 MHS x 4 MK) | `kasus4.c` | Array 2D (`nilai[3][4]`), *nested loop*, format tabel & rata-rata per baris |

## Ringkasan Tiap Kasus

### 1. Statistik Nilai 10 Mahasiswa (`kasus1.c`)
- Menerima input 10 nilai mahasiswa ke dalam array `int nilai[10]`.
- Menghitung jumlah total nilai saat proses input berlangsung.
- Mencari nilai tertinggi (`max`) dan terendah (`min`) dengan inisialisasi awal dari `nilai[0]`.
- Menghitung rata-rata menggunakan `(float)total / 10.0` agar hasil pembagian desimal tidak terpotong.
- Menampilkan kembali seluruh daftar nilai beserta total, rata-rata (2 angka di belakang koma), nilai tertinggi, dan nilai terendah.

### 2. Pencarian Data Mahasiswa (`kasus2.c`)
- Menerima input 10 NIM mahasiswa ke dalam array `int nim[10]`, lalu meminta satu NIM sebagai kunci pencarian (`kunci`).
- Melakukan pencarian berurutan (*linear search*) dari indeks `0` hingga `9`.
- Jika ditemukan, status `ketemu` diubah menjadi `1`, posisi disimpan, dan perulangan dihentikan dengan `break`.
- Menampilkan lokasi ditemukan dalam format urutan posisi (`posisi + 1`) sekaligus indeks array (`posisi`), atau pesan bahwa NIM tidak ditemukan.

### 3. Pengurutan Nilai Mahasiswa – *Descending* (`kasus3.c`)
- Menerima input 8 nilai mahasiswa ke dalam array `int nilai[8]` dan menampilkannya sebelum diurutkan.
- Mengurutkan nilai dari terbesar ke terkecil (*descending*) menggunakan metode *bubble sort* dengan kondisi penukaran `nilai[j] < nilai[j + 1]`.
- Menampilkan kembali urutan nilai setelah proses pengurutan selesai.

### 4. Sistem Penilaian Kelas (`kasus4.c`)
- Menggunakan array 2 dimensi `int nilai[3][4]` untuk menyimpan nilai dari 3 mahasiswa pada 4 mata kuliah.
- Mengisi seluruh data menggunakan *nested loop* (perulangan bersarang baris dan kolom).
- Menampilkan hasil dalam bentuk tabel rapi (`Mahasiswa`, `MK1`–`MK4`, `Rata-rata`) sekaligus menghitung rata-rata tiap mahasiswa (`total / 4.0`).

## Struktur Direktori

```text
praktikum_6/
├── kasus1.c
├── kasus2.c
├── kasus3.c
├── kasus4.c
└── README.md
```

## Prasyarat & Cara Menjalankan

Semua program hanya menggunakan pustaka standar `<stdio.h>`, sehingga bisa dikompilasi dengan compiler C standar seperti **GCC** (termasuk MinGW di Windows).

1. **Clone repositori**
   ```bash
   git clone [https://github.com/nommrvyn/praktikum_6.git](https://github.com/nommrvyn/praktikum_6.git)
   cd praktikum_6
   ```

2. **Kompilasi program** (contoh untuk Kasus 1)
   ```bash
   gcc kasus1.c -o kasus1
   ```
   Untuk kasus lainnya, cukup ganti `kasus1` menjadi `kasus2`, `kasus3`, atau `kasus4`.

3. **Jalankan program**
   - **Windows (Command Prompt / PowerShell):**
     ```cmd
     kasus1.exe
     ```
   - **Linux / macOS / Git Bash:**
     ```bash
     ./kasus1
     ```

## Catatan

- Seluruh kode ditulis menggunakan bahasa C standar untuk kebutuhan praktikum Dasar Pemrograman.
- Indeks array pada bahasa C dimulai dari `0`, sehingga pada Kasus 2 ditampilkan keduanya: urutan posisi manusia (`indeks + 1`) dan indeks asli di memori.
