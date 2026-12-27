# Server Usage
### Definisi
Server Usage adalah bagian yang membahas cara menggunakan dan mengelola MariaDB Server untuk kebutuhan database sehari-hari. Materi ini mencakup berbagai perintah SQL, fungsi bawaan, serta fitur-fitur yang digunakan untuk membuat, mengatur, menyimpan, mencadangkan, dan mengelola data di dalam database.
### Basics
Bagian ini memperkenalkan konsep-konsep dasar, perintah SQL yang sering digunakan, serta operasi penting sebagai langkah awal untuk mulai menggunakan database.
### Basic Queries
Membahas dasar-dasar dalam membuat struktur database, memasukkan data, dan mengambil informasi menggunakan MariaDB Client bawaan.

MariaDB merupakan sebuah sistem database yang berfungsi sebagai server database. Untuk terhubung dan berkomunikasi dengan MariaDB Server, kita bisa menggunakan program client. Selain itu, kita juga bisa membuat program atau script menggunakan bahasa pemrograman populer, seperti PHP, dengan bantuan API (Application Programming Interface).

Pada materi ini, kita akan fokus menggunakan program client bawaan MariaDB yang bernama mariadb. Dengan client ini, kita bisa memasukkan perintah SQL langsung melalui command line atau menggunakan mode terminal yang disebut monitor mode.
### 1. Login ke MariaDB Server
Untuk mulai menggunakan MariaDB, kita harus masuk terlebih dahulu melalui command line Linux. Berikut perintah yang digunakan untuk login sebagai pengguna root dan masuk ke monitor mode:
### Contoh
SQL

mariadb -u root -p -h localhost

Perintah tersebut digunakan untuk menghubungkan MariaDB Client ke MariaDB Server menggunakan akun root.

Keterangan dari setiap pilihan perintah:
- -u: Digunakan untuk menentukan nama pengguna MariaDB.
- root: Nama pengguna yang digunakan untuk login. Bisa diganti dengan nama pengguna lain.
- -p: Digunakan agar sistem meminta password saat login.
- -h: Digunakan untuk menentukan nama host atau alamat IP server.
- localhost: Menunjukkan bahwa server berada di komputer yang sama.

Username dan password MariaDB berbeda dari username dan password Linux. Sebaiknya, akun root hanya digunakan untuk pekerjaan yang membutuhkan hak akses administrator.

Jika password root belum pernah diatur, biasanya password masih kosong sehingga kita cukup menekan Enter saat diminta memasukkan password.

Setelah berhasil login, kita sudah bisa menjalankan perintah SQL melalui MariaDB Client. Untuk keluar, ketik quit atau exit, lalu tekan Enter.
### 2. Creating a Structure
Sebelum memasukkan dan mengolah data, kita harus membuat struktur database terlebih dahulu. Struktur database digunakan sebagai tempat untuk menyimpan tabel, sedangkan tabel nantinya digunakan untuk menyimpan data.

Membuat database di MariaDB cukup mudah. Kita bisa menggunakan perintah CREATE DATABASE seperti berikut:
### Contoh
SQL

CREATE DATABASE bookstore;

USE bookstore;

Pada contoh tersebut, terdapat dua perintah SQL:
- CREATE DATABASE bookstore; digunakan untuk membuat database baru dengan nama bookstore.
- USE bookstore; digunakan untuk memilih database bookstore agar menjadi database aktif yang digunakan.
Setelah database dibuat, database tersebut belum berisi tabel maupun data. Kita perlu membuat tabel terlebih dahulu sebagai tempat untuk menyimpan data.
### Membuat Tabel
Setelah membuat database, langkah berikutnya adalah membuat tabel. Misalnya, kita ingin membuat tabel bernama books untuk menyimpan informasi buku.
### Contoh
SQL

CREATE TABLE books (
  isbn CHAR(20) PRIMARY KEY,
  title VARCHAR(50),
  author_id INT,
  publisher_id INT,
  year_pub CHAR(4),
  description TEXT
);

Perintah tersebut digunakan untuk membuat tabel bernama books yang memiliki enam kolom, yaitu:
- isbn CHAR(20) PRIMARY KEY: Digunakan untuk menyimpan nomor ISBN buku dengan panjang tetap 20 karakter. Kolom ini menjadi primary key sehingga setiap baris memiliki identitas yang unik.
- title VARCHAR(50): Digunakan untuk menyimpan judul buku dengan panjang maksimal 50 karakter.
- author_id INT: Digunakan untuk menyimpan ID atau nomor identitas penulis dalam bentuk angka.
- publisher_id INT: Digunakan untuk menyimpan ID atau nomor identitas penerbit dalam bentuk angka.
- year_pub CHAR(4): Digunakan untuk menyimpan tahun penerbitan buku sebanyak 4 karakter.
- description TEXT: Digunakan untuk menyimpan deskripsi buku dengan panjang data yang dapat mencapai 65.535 byte.
Setiap kolom memiliki tipe data yang berbeda sesuai dengan jenis informasi yang akan disimpan.
### Melihat Struktur Tabel
Untuk melihat struktur tabel yang sudah dibuat, kita bisa menggunakan perintah DESCRIBE.
### Contoh
SQL

DESCRIBE books;

Perintah tersebut digunakan untuk menampilkan struktur tabel books. Hasilnya akan memperlihatkan nama kolom, tipe data, apakah kolom boleh berisi NULL, key, nilai default, dan informasi tambahan lainnya.

Dengan perintah ini, kita bisa memeriksa apakah tabel sudah dibuat sesuai dengan struktur yang diinginkan.
### Mengubah dan Menghapus Tabel
Selain membuat tabel, MariaDB juga menyediakan perintah untuk mengubah dan menghapus tabel.
- ALTER TABLE: Digunakan untuk mengubah struktur tabel, misalnya menambahkan atau mengubah kolom.
- DROP TABLE: Digunakan untuk menghapus tabel beserta seluruh data yang ada di dalamnya.

Hati-hati saat menggunakan DROP TABLE karena tabel dan datanya akan terhapus secara permanen dan perintah ini tidak bisa dibatalkan secara langsung.
### Membuat Tabel Authors
Selain tabel books, kita juga bisa membuat tabel authors untuk menyimpan informasi penulis buku.
### Contoh
SQL

CREATE TABLE authors (
  author_id INT AUTO_INCREMENT PRIMARY KEY,
  name_last VARCHAR(50),
  name_first VARCHAR(50),
  country VARCHAR(50)
);

Perintah tersebut digunakan untuk membuat tabel authors yang memiliki empat kolom:
- author_id INT AUTO_INCREMENT PRIMARY KEY: Digunakan sebagai ID penulis yang akan bertambah secara otomatis setiap kali data baru ditambahkan. Kolom ini juga menjadi primary key.
- name_last VARCHAR(50): Digunakan untuk menyimpan nama belakang penulis.
- name_first VARCHAR(50): Digunakan untuk menyimpan nama depan penulis.
- country VARCHAR(50): Digunakan untuk menyimpan negara asal penulis.

Tabel authors nantinya bisa dihubungkan dengan tabel books. Dengan begitu, kita tidak perlu menuliskan nama penulis berulang kali untuk setiap buku yang ditulisnya. Cara ini juga membantu menjaga agar data penulis tetap konsisten.
### 3. Minor Items
Sebelum melanjutkan ke proses memasukkan data, ada beberapa hal penting yang perlu diketahui saat menggunakan perintah SQL di MariaDB.

Pertama, setiap perintah SQL harus diakhiri dengan tanda titik koma (;) atau \G. Kita juga bisa menuliskan satu perintah SQL dalam beberapa baris. Namun, perintah tersebut baru akan dikirim ke server setelah diakhiri dengan tanda titik koma dan menekan Enter.

Jika ingin membatalkan perintah SQL yang sedang diketik, gunakan perintah \c, lalu tekan Enter.

Ada beberapa aturan penulisan yang perlu diperhatikan:
- Kata-kata khusus SQL (reserved words) biasanya ditulis menggunakan huruf kapital, seperti SELECT, INSERT, UPDATE, dan DELETE. Namun, penggunaan huruf kapital sebenarnya tidak wajib.
- MariaDB tidak membedakan huruf besar dan kecil pada reserved words. Jadi, SELECT dan select memiliki fungsi yang sama.
- Nama database dan tabel di Linux membedakan huruf besar dan kecil (case-sensitive).
- Nama kolom tidak membedakan huruf besar dan kecil pada konteks yang dijelaskan dalam materi ini.
- Nama database, tabel, dan struktur lainnya biasanya ditulis menggunakan huruf kecil agar lebih mudah dibaca.

Aturan-aturan tersebut perlu diperhatikan agar kita tidak mengalami kesalahan saat menulis perintah SQL. Penggunaan huruf kecil untuk nama database dan tabel juga bisa membantu membuat penulisan kode lebih konsisten.
### 4. Entering Data
Setelah database dan tabel berhasil dibuat, langkah berikutnya adalah memasukkan data ke dalam tabel.

Perintah utama yang digunakan untuk memasukkan data adalah INSERT. Dengan perintah ini, kita bisa menambahkan informasi baru ke dalam tabel.

Misalnya, kita ingin memasukkan informasi seorang penulis ke tabel authors.
### Contoh
SQL

INSERT INTO authors
(name_last, name_first, country)
VALUES('Kafka', 'Franz', 'Czech Republic');

Perintah tersebut digunakan untuk menambahkan data penulis bernama Franz Kafka yang berasal dari Czech Republic ke dalam tabel authors.

- INSERT INTO authors: Menentukan tabel tempat data akan dimasukkan.
- (name_last, name_first, country): Menentukan kolom yang akan diisi.
- VALUES: Menentukan nilai yang akan dimasukkan ke setiap kolom.
- 'Kafka': Nilai untuk kolom nama belakang.
- 'Franz': Nilai untuk kolom nama depan.
- 'Czech Republic': Nilai untuk kolom negara.
Kolom author_id tidak perlu diisi karena sudah menggunakan AUTO_INCREMENT. Jadi, MariaDB akan memberikan nomor ID secara otomatis.

Jika kita hanya ingin mengisi beberapa kolom saja, kita cukup menuliskan nama kolom yang ingin diisi beserta nilainya. Urutan nilai harus sesuai dengan urutan nama kolom yang dituliskan.
### Memasukkan Data ke Tabel Books
Setelah data penulis dimasukkan, kita bisa menambahkan informasi buku ke dalam tabel books.
### Contoh
SQL

INSERT INTO books
(title, author_id, isbn, year_pub)
VALUES('The Castle', '1', '0805211063', '1998');

Perintah tersebut digunakan untuk menambahkan data buku berjudul The Castle ke dalam tabel books.

Data yang dimasukkan terdiri dari judul buku, ID penulis, nomor ISBN, dan tahun penerbitan.

Nilai author_id diisi dengan 1 karena ID tersebut merupakan nomor yang diberikan MariaDB kepada Franz Kafka saat data penulis dimasukkan sebelumnya.

Meskipun urutan kolom berbeda dari urutan saat tabel dibuat, perintah ini tetap berjalan karena nilai yang dimasukkan sudah sesuai dengan urutan kolom yang ditentukan.
### Memasukkan Beberapa Data Sekaligus
MariaDB juga memungkinkan kita memasukkan beberapa data dalam satu perintah INSERT. Cara ini lebih praktis karena kita tidak perlu menuliskan perintah INSERT berulang kali.
### Contoh
SQL

INSERT INTO books
(title, author_id, isbn, year_pub)
VALUES('The Trial', '1', '0805210407', '1995'),
('The Metamorphosis', '1', '0553213695', '1995'),
('America', '1', '0805210644', '1995');

Digunakan untuk memasukkan tiga data buku sekaligus ke dalam tabel books, yaitu The Trial, The Metamorphosis, dan America.

Setiap data ditulis di dalam tanda kurung dan dipisahkan menggunakan tanda koma. Nama kolom dan kata VALUES cukup ditulis satu kali saja.

Cara ini membuat proses memasukkan banyak data menjadi lebih cepat dan tidak perlu menulis perintah SQL yang sama berulang kali.
### 5. Retrieving Data
Setelah data berhasil dimasukkan ke dalam tabel, kita bisa mengambil atau menampilkan data tersebut menggunakan perintah SELECT.

Perintah SELECT merupakan perintah utama yang digunakan untuk mengambil informasi dari tabel database.
### Menampilkan Data dari Tabel
Misalnya, kita ingin menampilkan daftar judul buku yang tersimpan di tabel books.
### Contoh
SQL

SELECT title
FROM books;

Perintah tersebut digunakan untuk menampilkan semua judul buku dari kolom title yang terdapat dalam tabel books.
- SELECT title: Menentukan kolom yang ingin ditampilkan.
- FROM books: Menentukan tabel tempat data diambil.
Jika tabel memiliki ribuan data, semua judul buku akan ditampilkan.
### Membatasi Jumlah Data dengan LIMIT
Jika kita hanya ingin menampilkan beberapa data saja, kita bisa menggunakan perintah LIMIT.
### Contoh
SQL

SELECT title
FROM books
LIMIT 5;

Perintah tersebut digunakan untuk menampilkan maksimal lima judul buku dari tabel books.

LIMIT 5 berfungsi membatasi jumlah baris yang ditampilkan agar hasil query tidak terlalu banyak.
### Menggabungkan Dua Tabel dengan JOIN
Jika ingin menampilkan judul buku sekaligus nama belakang penulisnya, kita perlu menggabungkan tabel books dan authors menggunakan perintah JOIN.
### Contoh
SQL

SELECT title, name_last
FROM books
JOIN authors USING (author_id);

Perintah tersebut digunakan untuk menampilkan judul buku beserta nama belakang penulisnya dengan menggabungkan tabel books dan authors.
- SELECT title, name_last: Menentukan kolom yang ingin ditampilkan.
- FROM books: Menentukan tabel utama yang digunakan.
- JOIN authors: Menggabungkan tabel books dengan tabel authors.
- USING (author_id): Menentukan kolom yang digunakan untuk menghubungkan kedua tabel.
Kedua tabel bisa digabungkan karena memiliki kolom yang sama, yaitu author_id.
### Menampilkan Data Berdasarkan Kondisi dengan WHERE
Jika kita hanya ingin menampilkan buku yang ditulis oleh penulis tertentu, kita bisa menggunakan perintah WHERE untuk menentukan kondisi data yang ingin ditampilkan.
### Contoh
SQL

SELECT title AS 'Kafka Books'
FROM books
JOIN authors USING (author_id)
WHERE name_last = 'Kafka';

Perintah tersebut digunakan untuk menampilkan judul buku yang ditulis oleh penulis dengan nama belakang Kafka.
- SELECT title: Mengambil data dari kolom judul buku.
- AS 'Kafka Books': Memberikan nama lain (alias) pada kolom hasil agar tampil dengan judul Kafka Books.
- JOIN authors USING (author_id): Menggabungkan tabel buku dan penulis berdasarkan kolom author_id.
- WHERE name_last = 'Kafka': Menampilkan hanya buku yang ditulis oleh penulis dengan nama belakang Kafka.
Dengan menggunakan WHERE, kita bisa menyaring data sesuai kondisi yang diinginkan tanpa harus menampilkan seluruh isi tabel.
### 6. Changing & Deleting Data
Selain menambahkan dan menampilkan data, kita juga bisa mengubah atau menghapus data yang sudah tersimpan di dalam tabel.

Untuk mengubah data, kita bisa menggunakan perintah UPDATE. Sedangkan untuk menghapus data, kita bisa menggunakan perintah DELETE.
### Mengubah Data dengan UPDATE
Misalnya, terdapat kesalahan penulisan judul buku. Kita ingin mengubah judul buku America menjadi Amerika.
### Contoh
SQL

UPDATE books
SET title = 'Amerika'
WHERE isbn = '0805210644';

Perintah tersebut digunakan untuk mengubah judul buku pada tabel books dari America menjadi Amerika.
- UPDATE books: Menentukan tabel yang datanya ingin diubah.
- SET title = 'Amerika': Mengubah nilai kolom title menjadi Amerika.
- WHERE isbn = '0805210644': Menentukan baris buku yang ingin diubah berdasarkan nomor ISBN.
Penggunaan WHERE sangat penting agar hanya data yang sesuai dengan kondisi tersebut yang diubah. Jika tidak menggunakan WHERE, semua baris dalam tabel bisa ikut diperbarui.
### Menghapus Data dengan DELETE
Selain mengubah data, kita juga bisa menghapus baris tertentu dari tabel menggunakan perintah DELETE.

Misalnya, sebuah toko buku tidak lagi menjual buku-buku karya penulis John Grisham. Setelah mencari ID penulis tersebut menggunakan SELECT, kita mendapatkan ID 2034.
### Contoh
SQL

DELETE FROM books
WHERE author_id = '2034';

Perintah tersebut digunakan untuk menghapus semua data buku dari tabel books yang memiliki author_id bernilai 2034.
- DELETE FROM books: Menentukan tabel tempat data akan dihapus.
- WHERE author_id = '2034': Menentukan data yang ingin dihapus berdasarkan ID penulis.
Dengan menggunakan kondisi tersebut, hanya buku yang memiliki ID penulis 2034 yang akan dihapus, sedangkan data buku milik penulis lain tetap tersimpan.

Jika ingin menghapus data penulis tersebut sepenuhnya, kita juga perlu menghapus data yang sesuai dari tabel authors.

### 5 contoh Basic Queries pada MariaDB
### 1. Membuat Database
Perintah CREATE DATABASE digunakan untuk membuat database baru.

SQL

CREATE DATABASE sekolah;

Perintah tersebut membuat database bernama sekolah yang nantinya digunakan untuk menyimpan data sekolah.
### 2. Membuat Tabel
Perintah CREATE TABLE digunakan untuk membuat tabel di dalam database.

SQL

CREATE TABLE siswa (
    id INT PRIMARY KEY,
    nama VARCHAR(100),
    kelas VARCHAR(20),
    umur INT
);

Kode tersebut membuat tabel siswa dengan empat kolom, yaitu id, nama, kelas, dan umur. Kolom id digunakan sebagai identitas unik setiap siswa.
### Memasukkan Data
Perintah INSERT INTO digunakan untuk menambahkan data ke dalam tabel.

SQL

INSERT INTO siswa (id, nama, kelas, umur)
VALUES (1, 'Andi', '10A', 16);

Menambahkan satu data siswa bernama Andi, dari kelas 10A, dengan umur 16 tahun.
### 4. Menampilkan Data
Perintah SELECT digunakan untuk mengambil atau menampilkan data dari tabel.

SQL

Perintah tersebut menampilkan seluruh kolom dan data yang ada di dalam tabel siswa.
### Mengubah Data
Perintah UPDATE digunakan untuk mengubah data yang sudah tersimpan di dalam tabel. Perintah WHERE digunakan untuk menentukan data yang ingin diubah.

SQL

UPDATE siswa
SET kelas = '10B'
WHERE id = 1;

mengubah kelas siswa dengan id 1 dari 10A menjadi 10B. Data siswa lainnya tidak ikut berubah.

# Backup & Restore (Pencadangan dan Pemulihan)
### Definisi
Backup & Restore adalah proses mencadangkan dan memulihkan database pada MariaDB Server. Bagian ini membahas berbagai cara dan alat penting untuk menjaga keamanan data serta memulihkan data dengan cepat jika terjadi kehilangan data atau kerusakan.
# Backup and Restore Overview

