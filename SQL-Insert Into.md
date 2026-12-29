### Title : SQL INSERT INTO 
### group : SQL
### Sort  : 1
### Terms : SQL, INSERT INTO 
### Owner : Naura Poppy Kirana
### Description : Dokumentasi perintah INSERT INTO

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



























































































































































