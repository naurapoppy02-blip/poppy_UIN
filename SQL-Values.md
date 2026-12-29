### Tittle : SQL VALUES
### group  : SQL
### Sort   : 2
### Terms  : SQL, VALUES
### Owner  : Naura Poppy Kirana
### Description : Dokumentasi perintah Insert Values

# SQL NULL Values

Dalam SQL, NULL digunakan untuk menunjukkan bahwa suatu kolom di dalam tabel tidak memiliki data atau nilainya belum diketahui.

Penggunaan NULL biasanya ditemukan pada kolom yang tidak wajib diisi, sehingga ketika sebuah data baru ditambahkan, kolom tersebut boleh dibiarkan tanpa nilai.
### 1. Apa Itu NULL Value?
### General
NULL Value merupakan kondisi ketika suatu kolom di dalam database tidak memiliki informasi yang tersedia, baik karena datanya belum dimasukkan, belum diketahui, maupun tidak berlaku.

Perlu diketahui bahwa NULL berbeda dengan angka 0 (0) atau teks kosong (''). Ketiganya memiliki arti yang berbeda.
### 2.  Bagaimana Cara Memeriksa NULL Values?
Untuk memeriksa nilai NULL di dalam SQL, kita tidak bisa menggunakan operator perbandingan biasa seperti:

= (sama dengan)

< (lebih kecil dari)

<> (tidak sama dengan)
Sebagai gantinya, SQL menyediakan dua operator khusus, yaitu IS NULL dan IS NOT NULL.

Keduanya digunakan untuk mengetahui apakah suatu kolom memiliki nilai NULL atau sudah berisi data.
### 3. Menggunakan IS NULL
IS NULL digunakan untuk mencari data pada kolom yang tidak memiliki nilai atau berisi NULL.

### Sintaks:

sql

SELECT nama_kolom

FROM nama_tabel

WHERE nama_kolom IS NULL;
### Contoh :
Misalnya, kita ingin menampilkan pelanggan yang belum memiliki informasi alamat.

sql

SELECT NamaPelanggan, Alamat, Kota

FROM Pelanggan

WHERE Alamat IS NULL;

Dari perintah tersebut, SQL hanya akan menampilkan pelanggan yang kolom alamatnya memiliki nilai NULL.

Dengan begitu, kita bisa mengetahui pelanggan mana saja yang informasi alamatnya belum tersedia.
Jika ingin mencari data yang bernilai NULL, selalu gunakan IS NULL, bukan = NULL.

Jika ingin mencari data yang bernilai NULL, selalu gunakan IS NULL, bukan = NULL.
### Menggunakan IS NOT NULL
Kebalikan dari IS NULL, operator IS NOT NULL digunakan untuk mencari data yang sudah memiliki nilai atau tidak bernilai NULL.
### Sintaks :
sql

SELECT nama_kolom

FROM nama_tabel

WHERE nama_kolom IS NOT NULL;
### Contoh :
Misalnya, kita ingin menampilkan seluruh pelanggan yang sudah memiliki informasi alamat.

sql

SELECT NamaPelanggan, Alamat, Kota

FROM Pelanggan

WHERE Alamat IS NOT NULL;

Perintah tersebut akan menampilkan pelanggan yang kolom alamatnya sudah berisi data dan mengabaikan pelanggan yang alamatnya masih NULL.
### 5. Perbedaan IS NULL dan IS NOT NULL
### IS NULL
Digunakan untuk mencari data yang bernilai NULL.
Menampilkan kolom yang belum memiliki nilai.
Contohnya mencari pelanggan yang belum memiliki alamat.
### IS NOT NULL
Digunakan untuk mencari data yang tidak bernilai NULL. 
Menampilkan kolom yang sudah memiliki nilai.
Contohnya mencari pelanggan yang sudah memiliki alamat.
### Attribute
Beberapa elemen penting yang digunakan dalam SQL NULL Values:

NULL: Menunjukkan bahwa suatu kolom tidak memiliki nilai atau nilainya belum diketahui.

IS NULL: Operator untuk memeriksa apakah suatu kolom memiliki nilai NULL.

IS NOT NULL: Operator untuk memeriksa apakah suatu kolom tidak memiliki nilai NULL.

WHERE: Klausa untuk menentukan kondisi data yang ingin ditampilkan.

SELECT: Perintah untuk mengambil atau menampilkan data dari tabel.

FROM: Menentukan tabel tempat data diambil.
### Example
### Code Snippet 1 — Mencari Mahasiswa yang Belum Memiliki Nomor Telepon
sql

SELECT NIM, NamaMahasiswa, NoTelepon
FROM Mahasiswa
WHERE NoTelepon IS NULL;

menggunakan IS NULL untuk mencari mahasiswa yang belum memiliki nomor telepon. SQL hanya akan menampilkan mahasiswa yang kolom NoTelepon-nya bernilai NULL.
### 2. Code Snippet 2 — Mencari Buku yang Belum Memiliki Nama Penerbit
sql

SELECT KodeBuku, JudulBuku, Penerbit
FROM Buku
WHERE Penerbit IS NULL;

digunakan untuk mencari buku yang belum memiliki informasi penerbit. Dengan menggunakan IS NULL, hanya buku yang kolom Penerbit-nya bernilai NULL yang akan ditampilkan.
### Code Snippet 3 - Menampilkan Barang yang Sudah Memiliki Harga
sql

SELECT KodeBarang, NamaBarang, Harga
FROM Barang
WHERE Harga IS NOT NULL;

menggunakan IS NOT NULL untuk menampilkan barang yang sudah memiliki harga. Barang yang kolom harganya masih bernilai NULL tidak akan ditampilkan.
### Code Snippet 4 - Menampilkan Pelanggan yang Sudah Memiliki Alamat
sql

SELECT IDPelanggan, NamaPelanggan, Alamat
FROM Pelanggan
WHERE Alamat IS NOT NULL;

digunakan untuk menampilkan pelanggan yang sudah memiliki informasi alamat. Dengan menggunakan IS NOT NULL, pelanggan yang alamatnya masih NULL tidak akan ikut ditampilkan.
###   Code Snippet 5 - Mencari Transaksi yang Belum Memiliki Keterangan
sql

SELECT NoTransaksi, NamaPembeli, Keterangan
FROM Transaksi
WHERE Keterangan IS NULL;

Pada contoh ini, menggunakan IS NULL untuk mencari transaksi yang belum memiliki keterangan. Hasilnya hanya menampilkan transaksi yang kolom Keterangan-nya bernilai NULL.
### Security and Privacy
Materi SQL NULL Values membahas cara memeriksa data yang tidak memiliki nilai. Tidak terdapat pembahasan khusus mengenai dampak keamanan dan privasi dalam penggunaan operator IS NULL dan IS NOT NULL.
### Compatibility
Operator IS NULL dan IS NOT NULL digunakan dalam SQL untuk memeriksa nilai NULL pada berbagai sistem database relasional. Detail implementasi dapat bergantung pada sistem database yang digunakan.
### Reference
W3Schools. (n.d.). SQL NULL Values. https://www.w3schools.com/sql/sql_null_values.asp
