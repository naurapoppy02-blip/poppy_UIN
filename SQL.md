### Title : SQL INSERT INTO dan SQL VALUES
### Sort  : 1
### Terms : SQL, INSERT INTO, VALUES
### Owner : Naura Poppy Kirana
### Description : Dokumentasi perintah INSERT INTO dan VALUES

# SQL INSERT INTO Statement
### Definisi
Perintah INSERT INTO digunakan untuk menambahkan data atau record baru ke dalam sebuah tabel di database.
Dalam SQL, ada beberapa cara untuk menggunakan perintah INSERT INTO, tergantung pada data yang ingin dimasukkan.

### 1.  INSERT INTO dengan Menentukan Nama Kolom
Cara pertama adalah menuliskan nama kolom terlebih dahulu, kemudian memasukkan nilai yang sesuai dengan masing-masing kolom tersebut.
### Sintaks :

sql
INSERT INTO nama_tabel (kolom1, kolom2, kolom3, ...)

VALUES (nilai1, nilai2, nilai3,  ...);
### Penjelasan:
INSERT INTO digunakan untuk menentukan tabel tempat data akan ditambahkan.

nama_tabel merupakan nama tabel yang akan diisi.

Nama kolom menunjukkan bagian mana saja yang akan menerima data.

VALUES digunakan untuk memasukkan nilai atau isi dari setiap kolom.

### Contoh :
Misalnya kita memiliki tabel bernama Pelanggan. Kita ingin menambahkan data pelanggan baru seperti berikut:

sql

INSERT INTO Pelanggan

(NamaPelanggan, NamaKontak, Alamat, Kota, KodePos, Negara)

VALUES

('Andi Pratama', 'Andi', 'Jl. Melati No. 12', 'Jakarta', '12345', 'Indonesia');

Pada contoh tersebut, kita tidak memasukkan nilai untuk kolom IDPelanggan karena kolom tersebut menggunakan fitur AUTO_INCREMENT.

Artinya, database akan membuat nomor ID secara otomatis ketika ada data pelanggan baru yang ditambahkan.

### 2. INSERT INTO Tanpa Menuliskan Nama Kolom
Cara kedua adalah memasukkan data tanpa perlu menuliskan nama kolom satu per satu.

Cara ini bisa digunakan apabila kita ingin mengisi seluruh kolom yang ada di dalam tabel.

### Sintaks:

sql

INSERT INTO nama_tabel

VALUES (nilai1, nilai2, nilai3, ...);

Hal yang perlu diperhatikan adalah urutan nilai yang dimasukkan harus sesuai dengan urutan kolom yang sudah dibuat di dalam tabel.

### Contoh :

INSERT INTO Pelanggan

VALUES

(NULL, 'Andi Pratama', 'Andi', 'Jl. Melati No. 12', 'Jakarta', '12345', 'Indonesia');

Pada contoh di atas, kita menggunakan NULL pada bagian pertama karena kolom IDPelanggan dibuat secara otomatis oleh database.

Dengan begitu, database akan menghasilkan ID baru tanpa perlu kita tentukan sendiri.

### 3. INSERT INTO Hanya pada Kolom Tertentu

Selain memasukkan data ke seluruh kolom, kita juga bisa menambahkan data hanya pada beberapa kolom yang diperlukan.

Kolom lainnya tidak harus diisi selama aturan tabel mengizinkannya. Jika tidak memiliki nilai default, kolom tersebut biasanya akan berisi NULL apabila diperbolehkan.

### Contoh :

Kita hanya ingin memasukkan nama pelanggan, kota, dan negara.

sql

INSERT INTO Pelanggan

(NamaPelanggan, Kota, Negara)

VALUES

('Budi Santoso', 'Bandung', 'Indonesia');

Dari contoh tersebut, hanya tiga kolom yang kita isi secara langsung, yaitu NamaPelanggan, Kota, dan Negara.

Sementara itu, IDPelanggan dibuat otomatis oleh database dan kolom lainnya berisi NULL.

### 4. INSERT INTO untuk Menambahkan Banyak Data Sekaligus

SQL juga memungkinkan kita memasukkan beberapa data sekaligus ke dalam satu tabel menggunakan satu perintah INSERT INTO.

Dengan cara ini, kita tidak perlu menulis perintah INSERT berulang kali untuk setiap data baru.

### Sintaks:

sql

INSERT INTO nama_tabel (kolom1, kolom2, kolom3, ...)

VALUES

(nilai1, nilai2, nilai3, ...),

(nilai1, nilai2, nilai3, ...),

(nilai1, nilai2, nilai3, ...);

### Contoh:
Misalnya kita ingin menambahkan tiga pelanggan baru ke dalam tabel Pelanggan.

sql

INSERT INTO Pelanggan

(NamaPelanggan, NamaKontak, Alamat, Kota, KodePos, Negara)

VALUES

('Rina Amelia', 'Rina', 'Jl. Anggrek No. 5', 'Surabaya', '60123', 'Indonesia'),

('Doni Saputra', 'Doni', 'Jl. Kenanga No. 8', 'Yogyakarta', '55281', 'Indonesia'),

('Siti Rahma', 'Siti', 'Jl. Mawar No. 10', 'Semarang', '50123', 'Indonesia');

setiap kelompok data dipisahkan menggunakan tanda koma (,). Dengan begitu, SQL dapat membedakan satu data dengan data lainnya.
### Attribute
Beberapa elemen penting yang digunakan dalam perintah INSERT INTO:

INSERT INTO: Perintah untuk menambahkan data baru ke dalam tabel.

VALUES: Menentukan nilai yang akan dimasukkan ke dalam kolom.

nama_tabel: Menentukan tabel tujuan penyimpanan data.

Nama Kolom: Menentukan kolom yang akan menerima data.

AUTO_INCREMENT: Fitur yang memungkinkan database menghasilkan nilai angka secara otomatis untuk suatu kolom.

NULL: Menunjukkan bahwa suatu kolom tidak memiliki nilai yang diberikan.
### Example
### Code Snippet 1 — Menambahkan Data Mahasiswa
sql

INSERT INTO Mahasiswa
(NIM, NamaMahasiswa, Jurusan, Kota)
VALUES
('23001', 'Aulia Putri', 'Informatika', 'Tangerang');

Pada contoh ini, saya menambahkan satu data mahasiswa baru ke dalam tabel Mahasiswa. Data yang dimasukkan terdiri dari NIM, nama mahasiswa, jurusan, dan kota asal.
### Code Snippet 2 — Menambahkan Data Buku Tanpa Menuliskan Nama Kolom
sql

INSERT INTO Buku
VALUES
('BK001', 'Laskar Pelangi', 'Andrea Hirata', 2005);

Pada contoh ini, saya memasukkan data buku tanpa menuliskan nama kolom. Urutan nilai yang dimasukkan harus sesuai dengan urutan kolom yang terdapat pada tabel Buku.
### Code Snippet 3 - Menambahkan Data Barang pada Kolom Tertentu
sql

INSERT INTO Barang
(KodeBarang, NamaBarang, Harga)
VALUES
('BR001', 'Mouse Wireless', 85000);

Pada contoh ini, saya hanya memasukkan data ke dalam tiga kolom, yaitu KodeBarang, NamaBarang, dan Harga. Kolom Stok tidak diisi sehingga akan bernilai NULL jika kolom tersebut memperbolehkannya dan tidak memiliki nilai default.
### Code Snippet 4 - Menambahkan Beberapa Data Pelanggan Sekaligus
sql

INSERT INTO Pelanggan
(IDPelanggan, NamaPelanggan, Kota)
VALUES
('P001', 'Rani Amelia', 'Jakarta'),
('P002', 'Dimas Pratama', 'Bandung'),
('P003', 'Salsa Putri', 'Bogor');

digunakan untuk menambahkan tiga data pelanggan sekaligus ke dalam tabel Pelanggan. Setiap kelompok data dipisahkan menggunakan tanda koma agar SQL dapat membedakan setiap record.
###  5. Menambahkan Data Transaksi
sql

INSERT INTO Transaksi
(NoTransaksi, NamaPembeli, TotalBelanja)
VALUES
('TR001', 'Andi Saputra', 150000);

Pada contoh ini, saya menambahkan data transaksi baru ke dalam tabel Transaksi. Data yang dimasukkan berupa nomor transaksi, nama pembeli, dan total belanja.
### Security and Privacy
Security and Privacy

Perintah INSERT INTO digunakan untuk menambahkan data ke dalam database. Oleh karena itu, data yang dimasukkan perlu diperhatikan agar tidak menyimpan informasi yang tidak seharusnya.

Jika data berasal dari input pengguna, penggunaan prepared statements atau parameterized queries dapat membantu mencegah SQL Injection.
### Compatibility
Perintah INSERT INTO merupakan bagian dari SQL yang digunakan pada berbagai sistem database relasional. Namun, beberapa fitur dan detail sintaks dapat berbeda tergantung pada sistem database yang digunakan.
### Reference
W3Schools. (n.d.). SQL INSERT INTO Statement. https://www.w3schools.com/sql/sql_insert.asp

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



























































































































































