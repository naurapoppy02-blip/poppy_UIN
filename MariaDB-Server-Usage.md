### title : Server Usage
### group : MariaDB
### sorts : 1
### terms : MariaDB, Server Usage, Basics, Backup and Restore, Tables, Partitioning Tables, Stored Routines, Storage Engines, Triggers and Events, User-Defined Functions, Views
### owner : Naura Poppy Kirana
### description : Dokumentasi mengenai penggunaan MariaDB Server yang mencakup dasar penggunaan server, pengelolaan database dan tabel, pencadangan data, serta fitur-fitur untuk mengelola dan mengoptimalkan database.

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
### Attribute
Beberapa perintah dan istilah penting yang digunakan dalam Basic Queries MariaDB:

mariadb: Program client bawaan MariaDB yang digunakan untuk terhubung ke MariaDB Server.

CREATE DATABASE: Membuat database baru.

USE: Memilih database yang akan digunakan.

CREATE TABLE: Membuat tabel baru.

DESCRIBE: Menampilkan struktur tabel.

ALTER TABLE: Mengubah struktur tabel.

DROP TABLE: Menghapus tabel beserta isinya.

INSERT INTO: Memasukkan data baru ke dalam tabel.

VALUES: Menentukan nilai data yang akan dimasukkan.

AUTO_INCREMENT: Membuat nilai angka bertambah secara otomatis.

SELECT: Mengambil atau menampilkan data dari tabel.

FROM: Menentukan tabel sumber data.

LIMIT: Membatasi jumlah baris hasil query.

JOIN: Menggabungkan data dari beberapa tabel.

USING: Menentukan kolom yang sama untuk menghubungkan tabel.

WHERE: Menentukan kondisi untuk menyaring data.

UPDATE: Mengubah data yang sudah tersimpan.

SET: Menentukan nilai baru pada kolom.

DELETE: Menghapus data dari tabel.

PRIMARY KEY: Menentukan kolom yang menjadi identitas unik setiap baris.

;: Mengakhiri perintah SQL.

\G: Mengakhiri perintah SQL dan menampilkan hasil dalam format vertikal.

\c: Membatalkan perintah yang sedang diketik di MariaDB Client.

### 5 Example Basic Queries pada MariaDB
### Code Snippet 1 - Membuat Database
Perintah CREATE DATABASE digunakan untuk membuat database baru.

SQL

CREATE DATABASE sekolah;

Perintah tersebut membuat database bernama sekolah yang nantinya digunakan untuk menyimpan data sekolah.
### Code Snippet 2 - Membuat Tabel
Perintah CREATE TABLE digunakan untuk membuat tabel di dalam database.

SQL

CREATE TABLE siswa (
    id INT PRIMARY KEY,
    nama VARCHAR(100),
    kelas VARCHAR(20),
    umur INT
);

Kode tersebut membuat tabel siswa dengan empat kolom, yaitu id, nama, kelas, dan umur. Kolom id digunakan sebagai identitas unik setiap siswa.
### Code Snippet 3 - Memasukkan Data
Perintah INSERT INTO digunakan untuk menambahkan data ke dalam tabel.

SQL

INSERT INTO siswa (id, nama, kelas, umur)
VALUES (1, 'Andi', '10A', 16);

Menambahkan satu data siswa bernama Andi, dari kelas 10A, dengan umur 16 tahun.
### Code Snippet 4 - Menampilkan Data
Perintah SELECT digunakan untuk mengambil atau menampilkan data dari tabel.

SQL

Perintah tersebut menampilkan seluruh kolom dan data yang ada di dalam tabel siswa.
### Code Snippet 5 - Mengubah Data
Perintah UPDATE digunakan untuk mengubah data yang sudah tersimpan di dalam tabel. Perintah WHERE digunakan untuk menentukan data yang ingin diubah.

SQL

UPDATE siswa
SET kelas = '10B'
WHERE id = 1;

mengubah kelas siswa dengan id 1 dari 10A menjadi 10B. Data siswa lainnya tidak ikut berubah.
### Security and Privacy

Dalam menggunakan MariaDB, terdapat beberapa hal yang perlu diperhatikan untuk menjaga keamanan data:

Batasi penggunaan akun root: Akun root memiliki hak akses administrator. Gunakan akun tersebut hanya untuk pekerjaan yang membutuhkan hak akses khusus.

Gunakan akun sesuai kebutuhan: Berikan hak akses database sesuai tugas pengguna agar tidak semua pengguna dapat mengubah atau menghapus data.

Berhati-hati menggunakan DROP TABLE: Perintah ini menghapus tabel beserta seluruh data di dalamnya.

Perhatikan penggunaan WHERE: Sebelum menjalankan UPDATE atau DELETE, pastikan kondisi WHERE sudah benar agar data lain tidak ikut berubah atau terhapus.

Jaga informasi login: Jangan membagikan username dan password MariaDB kepada orang yang tidak berwenang.
### Technical Summary

Basic Queries merupakan kumpulan perintah SQL dasar yang digunakan untuk mengelola database MariaDB.

Melalui materi ini, kita mempelajari cara login ke MariaDB Server, membuat database dan tabel, memasukkan data, mengambil data, menggabungkan tabel, mengubah data, serta menghapus data.

Perintah-perintah utama yang digunakan adalah CREATE DATABASE, CREATE TABLE, INSERT, SELECT, UPDATE, dan DELETE.
### Specifications

Beberapa ketentuan dasar dalam penulisan perintah SQL MariaDB:

Setiap perintah SQL umumnya diakhiri dengan tanda titik koma (;).

Perintah SQL dapat ditulis dalam satu baris atau beberapa baris.

Kata khusus SQL tidak membedakan huruf besar dan kecil.

Tipe data kolom harus disesuaikan dengan jenis informasi yang disimpan.

Primary key digunakan untuk memberikan identitas unik pada setiap baris.

AUTO_INCREMENT dapat digunakan untuk menghasilkan nomor ID secara otomatis.

WHERE digunakan untuk menentukan kondisi pada proses pencarian, perubahan, dan penghapusan data.
### Compatibility

MariaDB Client dapat digunakan untuk terhubung dan menjalankan perintah SQL pada MariaDB Server.

Selain melalui MariaDB Client, MariaDB Server juga dapat diakses menggunakan program atau script dari bahasa pemrograman seperti PHP dengan bantuan API atau driver yang sesuai.

Perintah SQL dasar seperti CREATE, INSERT, SELECT, UPDATE, dan DELETE juga dikenal dalam sistem database relasional lainnya, meskipun beberapa sintaks dan fitur tertentu dapat berbeda.
### Reference

MariaDB Documentation – Basic Queries

MariaDB Documentation

# Backup & Restore (Pencadangan dan Pemulihan)
### Definisi
Backup & Restore adalah proses mencadangkan dan memulihkan database pada MariaDB Server. Bagian ini membahas berbagai cara dan alat penting untuk menjaga keamanan data serta memulihkan data dengan cepat jika terjadi kehilangan data atau kerusakan.
# Backup and Restore Overview
sumber informasi lengkap tentang metode backup, penggunaan mariabackup, penjadwalan backup, dan pemulihan database untuk penggunaan di lingkungan produksi.
### Forming a Backup Strategy
cara merancang strategi backup yang andal dan disesuaikan dengan kebutuhan bisnis, dengan mempertimbangkan target waktu pemulihan (Recovery Time Objective) dan kebijakan penyimpanan data.
### Overview (Gambaran Umum)
Strategi yang diterapkan dalam pelaksanaan pencadangan data bergantung pada kebutuhan bisnis.

Strategi pencadangan data bergantung pada kebutuhan bisnis. Kebutuhan bisnis dapat dievaluasi dengan melakukan inventarisasi data, menentukan tujuan pemulihan data, mempertimbangkan lingkungan replikasi, serta memperhatikan persyaratan enkripsi. Selain itu, strategi penyimpanan backup dan pengujian prosedur pencadangan serta pemulihan juga merupakan hal yang sangat penting.
### Data Inventory (Inventarisasi Data)
Persyaratan strategi backup ditentukan berdasarkan pemahaman yang diperoleh melalui proses inventarisasi data. Inventarisasi data dilakukan dengan mengajukan beberapa pertanyaan, seperti:
- Data apa saja yang tersimpan di dalam database?
- Apa tujuan bisnis dari penggunaan data tersebut?
- Berapa lama data perlu disimpan agar tujuan bisnis tersebut dapat terpenuhi?
- Apakah terdapat persyaratan hukum atau peraturan yang membatasi jangka waktu penyimpanan data?
### Recovery Objectives (Tujuan Pemulihan)
Kebutuhan pemulihan data biasanya ditentukan berdasarkan Recovery Point Objective (RPO) dan Recovery Time Objective (RTO). RTO dan RPO dipertimbangkan berdasarkan data yang telah diidentifikasi dalam proses inventarisasi data
### Recovery Point Objective (RPO)
menentukan jumlah maksimum data yang bersedia hilang oleh suatu bisnis. Sebagai contoh, sebuah bisnis dapat menetapkan RPO selama 24 jam.
### Recovery Time Objective (RTO) 
menentukan seberapa cepat sebuah bisnis perlu memulihkan layanan ketika terjadi gangguan. Sebagai contoh, sebuah bisnis dapat menetapkan RTO selama 8 jam.

Strategi backup memiliki peran penting dalam mencapai target RPO dan RTO.
### Achieving RPO (Mencapai RPO)
RPO bergantung pada keberhasilan penyelesaian proses backup yang menyediakan titik pemulihan yang dapat digunakan. Karena RPO dihitung berdasarkan waktu selesainya backup, bukan waktu dimulainya backup, pekerjaan pencadangan harus dijadwalkan dengan interval yang lebih singkat daripada target RPO.

Teknik untuk mencapai RPO meliputi:
- Melakukan incremental backup secara sering dan full backup dengan frekuensi yang lebih jarang.
- Melakukan backup bersamaan dengan replikasi dan clustering untuk menghilangkan dampak terhadap beban kerja sistem produksi, sehingga pencadangan dapat dilakukan lebih sering.
- Melakukan pemantauan status backup secara otomatis.
- Melakukan pengujian backup secara otomatis.
### Achieving RTO (Mencapai RTO)
Perhitungan waktu RTO biasanya dimulai ketika bisnis memutuskan untuk melakukan pemulihan dari backup, bukan ketika suatu insiden mulai terjadi.

Teknik untuk mencapai RTO meliputi:

- Memanfaatkan informasi yang dihasilkan selama proses penanganan insiden. Informasi tersebut dapat membantu mengurangi jumlah data yang perlu dipulihkan dari backup atau mengidentifikasi persyaratan validasi data tertentu berdasarkan jenis insiden yang terjadi.
- Memastikan akses cepat ke data backup. Kebutuhan kinerja infrastruktur backup harus dipahami, baik untuk proses pencadangan maupun pemulihan.
- Menggunakan delayed replication, baik di dalam pusat data yang sama maupun di pusat data yang berbeda, untuk menyediakan jalur pemulihan yang lebih singkat. Hal ini terutama bermanfaat jika dikombinasikan dengan pemantauan aplikasi yang baik sehingga tindakan dapat dilakukan sebelum periode penundaan berakhir.
- Menerapkan prosedur pemulihan tertulis yang telah diuji dan menentukan sistem serta perintah yang akan digunakan selama proses pemulihan.
- Melakukan simulasi dan latihan secara berkala untuk menguji prosedur pemulihan serta memastikan kesiapan sistem.
### Replication Considerations (Pertimbangan Replikasi)
MariaDB Enterprise Server mendukung beberapa penerapan replikasi yang dapat menyalin data secara akurat dari satu server ke satu atau beberapa server lainnya. Penggunaan server replika khusus sebagai sumber backup dapat meminimalkan dampak beban kerja terhadap server utama.

MariaDB Enterprise Cluster menerapkan replikasi yang hampir sinkron (virtually synchronous replication), yaitu setiap instance server memiliki salinan dari seluruh data dalam cluster. Proses backup dapat dilakukan dari node mana pun di dalam cluster.
### Encryption Considerations (Pertimbangan Enkripsi)
MariaDB Enterprise Server mendukung enkripsi pada media penyimpanan (data-at-rest encryption) dan pada jaringan (data-in-transit encryption).

MariaDB Enterprise Backup menyalin tablespace dari disk. Ketika enkripsi data saat disimpan (data-at-rest encryption) diaktifkan, file backup akan berisi data yang telah dienkripsi.

MariaDB Enterprise Backup mendukung enkripsi TLS untuk komunikasi dengan MariaDB Enterprise Server. Untuk mengaktifkan enkripsi TLS, atur opsi TLS melalui command line atau di dalam file konfigurasi.
### Contoh:
Bash

mariadb-backup --backup \
      --target-dir=/data/backups/full \
      --user=mariadb-backup \
      --password=mbu_passwd \
      --ssl-ca=/etc/my.cnf.d/certs/ca.pem \
      --ssl-cert=/etc/my.cnf.d/certs/client-cert.pem \
      --ssl-key=/etc/my.cnf.d/certs/client-key.pem

Perintah tersebut digunakan untuk menjalankan proses backup MariaDB dengan mengaktifkan enkripsi TLS pada komunikasi dengan server.

- --backup: Menjalankan proses pencadangan database.
- --target-dir: Menentukan direktori tempat hasil backup disimpan.
- --user: Menentukan nama pengguna MariaDB yang digunakan.
- --password: Menentukan password pengguna MariaDB.
- --ssl-ca: Menentukan lokasi file sertifikat CA (Certificate Authority).
- --ssl-cert: Menentukan lokasi sertifikat milik client.
- --ssl-key: Menentukan lokasi file private key milik client.
### Backup Storage Considerations (Pertimbangan Penyimpanan Backup)
Cara penyimpanan backup dapat memengaruhi kelayakan dan keberhasilan proses pemulihan. Penyimpanan backup juga memiliki risiko tersendiri. Risiko-risiko tersebut perlu dipertimbangkan dengan cermat:

- Data backup harus selalu disimpan secara terpisah dari sistem yang dicadangkan dan terpisah dari sistem yang digunakan untuk melakukan pemulihan.
- Data backup harus mendapatkan perlindungan keamanan yang sama atau lebih ketat dibandingkan data pada database produksi. Sebagai contoh, data backup umumnya harus dienkripsi meskipun database produksi diputuskan untuk tidak menggunakan enkripsi data saat disimpan (data-at-rest encryption).
- Kebutuhan bisnis mungkin mengharuskan backup disimpan di lokasi lain (offsite storage) sebagai cara untuk menjamin pencapaian RPO. Dalam kondisi tersebut, penyimpanan backup di lokasi yang sama (onsite storage) juga perlu dipertimbangkan untuk membantu memenuhi target RTO.
- Persyaratan penyimpanan data (retention requirements) dan tingkat pertumbuhan data baru dapat membantu dalam merencanakan kapasitas penyimpanan yang dibutuhkan.
### Backup Testing (Pengujian Backup)
Pengujian telah diidentifikasi sebagai salah satu faktor penting untuk memastikan keberhasilan pengoperasian sistem data.

File backup harus diuji. Proses pemulihan menggunakan file backup serta prosedur pemulihannya juga harus diuji.
### Attribute
Beberapa istilah dan fitur penting dalam materi Forming a Backup Strategy:

Backup Strategy: Rencana pencadangan data yang disesuaikan dengan kebutuhan bisnis.

Data Inventory: Proses mengumpulkan informasi mengenai data yang tersimpan di dalam database.

Recovery Objectives: Tujuan yang digunakan untuk menentukan kebutuhan pemulihan data.

Recovery Point Objective (RPO): Jumlah maksimum data yang bersedia hilang ketika terjadi gangguan.

Recovery Time Objective (RTO): Target waktu yang dibutuhkan untuk memulihkan layanan setelah terjadi gangguan.

Incremental Backup: Metode backup yang mencadangkan perubahan data sejak pencadangan sebelumnya.

Replication: Proses menyalin data dari satu server ke server lainnya.

Clustering: Penggunaan beberapa server yang bekerja sebagai satu kesatuan untuk mendukung ketersediaan layanan.

Delayed Replication: Replikasi yang dilakukan dengan jeda waktu tertentu sebelum perubahan diterapkan pada server replika.

Data-at-Rest Encryption: Enkripsi untuk melindungi data yang sedang disimpan.

Data-in-Transit Encryption: Enkripsi untuk melindungi data yang sedang dikirim melalui jaringan.

TLS (Transport Layer Security): Protokol keamanan untuk melindungi komunikasi melalui jaringan.

Tablespace: Struktur penyimpanan yang digunakan oleh database untuk menyimpan data tabel dan indeks.

Offsite Storage: Penyimpanan file backup di lokasi yang berbeda dari lokasi sistem utama.

Onsite Storage: Penyimpanan file backup di lokasi yang sama dengan lingkungan sistem utama.

Retention Requirements: Persyaratan mengenai jangka waktu penyimpanan data backup.
### Example
Contoh berikut merupakan perintah dari dokumentasi MariaDB untuk menjalankan backup menggunakan MariaDB Enterprise Backup dengan enkripsi TLS.
### Code Sneppit 1 - Melakukan Backup dengan Enkripsi TLS
Perintah mariadb-backup digunakan untuk menjalankan proses pencadangan database. Pada contoh ini, komunikasi dengan MariaDB Enterprise Server dilindungi menggunakan enkripsi TLS.
### Kode program:
mariadb-backup --backup \
      --target-dir=/data/backups/full \
      --user=mariadb-backup \
      --password=mbu_passwd \
      --ssl-ca=/etc/my.cnf.d/certs/ca.pem \
      --ssl-cert=/etc/my.cnf.d/certs/client-cert.pem \
      --ssl-key=/etc/my.cnf.d/certs/client-key.pem

mariadb-backup: Tools yang digunakan untuk melakukan backup MariaDB.

--backup: Menjalankan proses pencadangan database.

--target-dir: Menentukan direktori tempat hasil backup disimpan.

--user: Menentukan nama pengguna MariaDB yang digunakan.

--password: Menentukan password pengguna MariaDB.

--ssl-ca: Menentukan lokasi file sertifikat CA.

--ssl-cert: Menentukan lokasi sertifikat milik client.

--ssl-key: Menentukan lokasi file private key milik client.

Perintah tersebut menjalankan proses backup dan menggunakan sertifikat TLS untuk melindungi komunikasi antara MariaDB Enterprise Backup dan MariaDB Enterprise Server.
### Security and Privacy
Dalam merancang strategi backup, terdapat beberapa hal yang perlu diperhatikan untuk menjaga keamanan dan kerahasiaan data:

Pisahkan lokasi penyimpanan backup: Simpan file backup secara terpisah dari sistem utama agar tetap tersedia ketika sistem utama mengalami kerusakan.

Lindungi file backup: Berikan perlindungan keamanan yang sama atau lebih ketat dibandingkan database produksi.

Gunakan enkripsi: Enkripsi data backup untuk menjaga kerahasiaan informasi, terutama jika file disimpan di lokasi lain.

Gunakan enkripsi TLS: Lindungi komunikasi antara tools backup dan server database ketika proses pencadangan berlangsung.

Batasi akses pengguna: Pastikan hanya pengguna yang berwenang yang dapat mengakses file backup.

Lakukan pengujian pemulihan: Uji file backup dan prosedur restore secara berkala untuk memastikan data dapat dipulihkan dengan benar.
### Technical Summary

Forming a Backup Strategy membahas cara merancang strategi pencadangan database berdasarkan kebutuhan bisnis dan tujuan pemulihan data.

Strategi backup perlu mempertimbangkan inventarisasi data, Recovery Point Objective (RPO), Recovery Time Objective (RTO), replikasi, enkripsi, penyimpanan backup, serta pengujian backup.

Dengan strategi yang tepat, risiko kehilangan data dapat dikurangi dan proses pemulihan database dapat dilakukan secara lebih cepat, aman, dan terencana.
### Specifications
ketentuan dan konsep teknis dalam materi Forming a Backup Strategy:

RPO menentukan jumlah maksimum data yang dapat ditoleransi untuk hilang.

RTO menentukan target waktu pemulihan layanan setelah terjadi gangguan.

Interval backup harus lebih pendek daripada target RPO.

Incremental backup dapat dilakukan lebih sering dibandingkan full backup.

Replikasi dapat digunakan untuk mengurangi beban backup pada server utama.

MariaDB Enterprise Server mendukung enkripsi data saat disimpan dan saat dikirim melalui jaringan.

MariaDB Enterprise Backup mendukung enkripsi TLS untuk komunikasi dengan MariaDB Enterprise Server.

File backup perlu disimpan secara terpisah dan dilindungi dengan baik.

Prosedur backup dan restore harus diuji secara berkala.
### Compatibility
Strategi backup dapat diterapkan dengan memanfaatkan berbagai fitur dan teknologi yang didukung MariaDB.

MariaDB Enterprise Server: Mendukung beberapa penerapan replikasi serta enkripsi data saat disimpan dan dikirim melalui jaringan.

MariaDB Enterprise Cluster: Mendukung replikasi yang hampir sinkron dan memungkinkan backup dilakukan dari node mana pun dalam cluster.

MariaDB Enterprise Backup: Digunakan untuk mencadangkan tablespace dan mendukung enkripsi TLS dalam komunikasi dengan MariaDB Enterprise Server.

TLS: Digunakan untuk melindungi komunikasi jaringan antara tools backup dan server database.

Penggunaan fitur-fitur tersebut perlu disesuaikan dengan konfigurasi server dan kebutuhan strategi pencadangan yang diterapkan.
### Reference

 W3school MariaDB Documentation – Forming a Backup Strategy

 ### Backup Optimization
 ### Definisi
Membahas berbagai teknik untuk mengoptimalkan proses pencadangan dan pemulihan database MariaDB. Optimalisasi backup bertujuan untuk mengatasi kendala teknis yang dapat menghambat pemenuhan kebutuhan bisnis, seperti waktu pemulihan, keterbatasan ruang penyimpanan, penggunaan CPU, dan lamanya proses backup.

Setiap teknik optimalisasi memiliki kelebihan dan konsekuensi tertentu. Oleh karena itu, risiko yang mungkin terjadi perlu dipahami sebelum menerapkan teknik tersebut.
### 1. Overview
Penerapan teknik backup dan restore dapat membantu mengatasi berbagai tantangan teknis yang mungkin menghambat pemenuhan kebutuhan bisnis.

Setiap teknik memiliki konsekuensi atau pertukaran keuntungan dan risiko (trade-off). Oleh karena itu, risiko dari setiap teknik perlu dipahami sebelum diterapkan.
### 2. Scheduling of Restore Preparation
Scheduling of Restore Preparation membahas penjadwalan persiapan pemulihan data agar proses restore dapat dilakukan dengan lebih cepat.

Tantangan teknis: Waktu pemulihan yang lama.

Konsekuensi: Meningkatnya beban proses backup secara berkelanjutan.

Data backup dapat dipersiapkan untuk proses restore kapan saja setelah backup selesai dibuat dan sebelum data tersebut digunakan untuk pemulihan.

Untuk mempercepat proses pemulihan, incremental backup dapat diterapkan terlebih dahulu ke full backup sebelumnya. Dengan demikian, proses restore dapat berlangsung lebih cepat.

Proses ini dapat dilakukan dengan mengorbankan jumlah titik pemulihan (recovery points) atau menambah kebutuhan penyimpanan dengan mempertahankan salinan direktori full backup dan incremental backup yang belum digabungkan.
### 3. Moving Restored Data
Moving Restored Data membahas cara memindahkan data hasil pemulihan ke direktori data MariaDB.

Tantangan teknis: Keterbatasan ruang penyimpanan disk.

Konsekuensi: Perubahan isi direktori backup.

Metode yang disarankan untuk memindahkan data hasil restore adalah menggunakan opsi --copy-back karena metode ini memberikan keamanan tambahan.

Namun, jika lebih mengutamakan penghematan ruang disk, penggunaan sumber daya sistem, dan waktu, kita dapat menggunakan opsi --move-back dari MariaDB Enterprise Backup.

Peningkatan kecepatan dari opsi --move-back hanya dapat diperoleh ketika file backup berada pada partisi disk yang sama dengan direktori tujuan penyimpanan data.

Opsi --move-back akan menghapus seluruh file data dari direktori backup setelah dipindahkan. Oleh karena itu, opsi ini sebaiknya hanya digunakan jika kita memiliki salinan backup tambahan di lokasi lain.

Untuk melakukan restore dengan memindahkan file, gunakan perintah berikut:
### Contoh:
mariadb-backup --move-back --target-dir=/data/backups/full

Perintah tersebut digunakan untuk memindahkan file backup dari direktori /data/backups/full ke direktori data MariaDB.
### 4. Multithreading
Multithreading membahas penggunaan beberapa thread untuk meningkatkan kecepatan proses pencadangan database.

Tantangan teknis: Keterbatasan kinerja CPU (CPU bottlenecks).

Konsekuensi: Meningkatnya beban kerja selama proses backup.

MariaDB Enterprise Backup merupakan aplikasi yang mendukung multithreading, tetapi secara default hanya berjalan menggunakan satu thread.

Jika komputer atau server memiliki beberapa core CPU yang tersedia, kita dapat menentukan jumlah thread yang ingin digunakan untuk melakukan pemindahan file data secara paralel dengan opsi --parallel.
### Contoh:
mariadb-backup --backup \
      --target-dir=/data/backups/full \
      --user=mariadb-backup \
      --password=mbu_passwd \
      --parallel=12

Perintah tersebut menjalankan proses backup menggunakan 12 thread secara paralel.

Opsi --parallel=12 digunakan untuk menentukan jumlah thread yang digunakan dalam proses pemindahan file data. Penggunaan beberapa thread dapat membantu mempercepat proses backup, tetapi juga meningkatkan penggunaan sumber daya CPU.
### 5. Incrementing an Incremental Backup

Incrementing an Incremental Backup membahas cara membuat incremental backup berdasarkan incremental backup sebelumnya.

Tantangan teknis: Beban sumber daya backup dan durasi proses pencadangan.

Konsekuensi: Proses restore menjadi lebih rumit dan membutuhkan waktu lebih lama.

Dalam kondisi normal, incremental backup dibuat berdasarkan full backup yang sudah tersedia. Cara ini membantu mengurangi waktu penguncian MariaDB Enterprise Server ketika MariaDB Enterprise Backup menyalin tablespace.

Setelah incremental backup selesai dibuat, perubahan yang terdapat di dalamnya dapat diterapkan ke full backup menggunakan operasi --prepare pada waktu yang diinginkan tanpa mengganggu operasi database.

MariaDB Enterprise Backup juga mendukung pembuatan incremental backup berdasarkan incremental backup sebelumnya. Pada proses ini, opsi --incremental-basedir tidak menunjuk ke direktori full backup, tetapi menunjuk ke direktori incremental backup sebelumnya.
### Contoh:
mariadb-backup --backup \
      --incremental-basedir=/data/backups/inc1 \
      --target-dir=/data/backups/inc2 \
      --user=mariadb-backup \
      --password=mbu_passwd

Perintah tersebut digunakan untuk membuat incremental backup baru di direktori /data/backups/inc2 berdasarkan incremental backup sebelumnya yang tersimpan di /data/backups/inc1.
### Mempersiapkan Incremental Backup untuk Restore

Untuk mempersiapkan backup sebelum memulihkan direktori data, seluruh rangkaian incremental backup harus diterapkan ke full backup secara berurutan.

Artinya, incremental backup pertama (inc1) harus diterapkan terlebih dahulu, kemudian dilanjutkan dengan incremental backup kedua (inc2), dan seterusnya.
### Contoh:
mariadb-backup --prepare \
      --target-dir=/data/backups/full \
      --incremental-dir=/data/backups/inc1

Perintah tersebut digunakan untuk menerapkan perubahan dari incremental backup pertama ke full backup.

Selanjutnya, terapkan incremental backup kedua.

mariadb-backup --prepare \
      --target-dir=/data/backups/full \
      --incremental-dir=/data/backups/inc2

Perintah tersebut digunakan untuk menerapkan perubahan dari incremental backup kedua ke full backup yang sebelumnya sudah diperbarui menggunakan incremental backup pertama.

Proses tersebut harus dilanjutkan sampai seluruh incremental backup yang tersedia berhasil diterapkan.
### Memulihkan Data dari Backup
Setelah seluruh incremental backup berhasil diterapkan, proses pemulihan dapat dilakukan seperti biasa.
### Contoh:

mariadb-backup --copy-back --target-dir=/data/backups/full
chown -R mysql:mysql /var/lib/mysql

--copy-back: Menyalin file backup yang telah dipersiapkan ke direktori data MariaDB.

--target-dir: Menentukan direktori sumber backup.

chown -R mysql:mysql /var/lib/mysql: Mengubah kepemilikan direktori data MariaDB beserta seluruh isinya menjadi pengguna dan grup mysql.

Setelah proses pemulihan selesai, jalankan MariaDB Enterprise Server menggunakan direktori data yang telah dipulihkan.
### 6. Storage Snapshots

Storage Snapshots membahas penggunaan snapshot penyimpanan sebagai alternatif metode pencadangan database.

Tantangan teknis: Beban sumber daya backup dan lamanya proses pencadangan.

Konsekuensi: Hanya dapat digunakan pada platform yang mendukung snapshot tingkat volume dan mungkin memerlukan proses crash recovery.

MariaDB Enterprise Backup menghasilkan backup pada tingkat file. Namun, pengguna yang menggunakan solusi penyimpanan tertentu dapat memilih snapshot tingkat volume untuk mengurangi dampak penggunaan sumber daya sistem.

Kemampuan snapshot penyimpanan tersedia pada beberapa platform SAN, NAS, dan volume manager.

Snapshot dibuat berdasarkan kondisi penyimpanan pada suatu titik waktu tertentu (point-in-time). Oleh karena itu, tidak diperlukan langkah persiapan khusus untuk memastikan konsistensi internal data.

Snapshot dibuat ketika tablespace masih terbuka. Akibatnya, snapshot yang dipulihkan mungkin perlu menjalani proses crash recovery.

Sama seperti full backup, incremental backup, dan partial backup yang harus diuji, proses pemulihan menggunakan snapshot juga harus diuji secara berkala.
### Taking Snapshots

Taking Snapshots membahas langkah-langkah untuk mengambil snapshot penyimpanan database MariaDB.

Dokumentasi membedakan prosedur pengambilan snapshot berdasarkan versi MariaDB yang digunakan.
### Pada MariaDB 10.11 dan versi setelahnya:

MariaDB Server menyediakan fitur backup tingkat lanjut untuk mengurangi dampak operasi pencadangan terhadap sistem.

Langkah-langkah yang dilakukan adalah:

Langkah-langkah yang dilakukan adalah:

Hubungkan ke MariaDB Server menggunakan client, kemudian jalankan perintah BACKUP STAGE START dan BACKUP STAGE BLOCK_COMMIT.

Ambil snapshot penyimpanan.

Jalankan perintah BACKUP STAGE END.

Setelah proses backup selesai, hapus seluruh file yang namanya diawali dengan awalan #sql. File tersebut dihasilkan ketika perintah ALTER TABLE dijalankan selama proses staged backup.

Ambil, salin, atau simpan snapshot sesuai dengan prosedur platform penyimpanan yang digunakan dan kebutuhan bisnis agar backup dapat disimpan dengan aman. Proses ini mungkin memerlukan pemasangan (mounting) snapshot dengan cara tertentu.

### MariaDB Enterprise Backup
MariaDB Enterprise Backup adalah versi yang ditingkatkan dari mariadb-backup dengan optimasi khusus untuk kebutuhan perusahaan (enterprise) dan dukungan tambahan.

Pencadangan yang rutin dan andal sangat penting untuk memastikan keberhasilan pemulihan aplikasi yang sangat penting. Operasi pencadangan dan pemulihan pada MariaDB Enterprise Server dilakukan menggunakan MariaDB Enterprise Backup, yaitu versi khusus enterprise dari MariaDB Backup.

MariaDB Enterprise Backup kompatibel dengan MariaDB Enterprise Server.
### Jenis Storage Engine dan Backup
MariaDB Backup membuat cadangan pada tingkat file (file-level backup) dari data yang terdapat di direktori data MariaDB Enterprise Server. Cadangan ini mencakup data temporal serta tablespace terenkripsi dan tidak terenkripsi dari storage engine yang didukung, seperti InnoDB, MyRocks, dan Aria.

MariaDB Enterprise Server menerapkan beberapa jenis backup:
- Full Backup: Backup yang berisi seluruh data dalam database.
- Incremental Backup: Backup yang berisi perubahan data sejak backup terakhir.
- Partial Backup: Backup yang hanya berisi sebagian tabel dalam database.
Dukungan backup bergantung pada jenis storage engine. Semua storage engine yang didukung dapat melakukan full backup, sedangkan storage engine InnoDB juga mendukung incremental backup.
### Nonblocking Backups
Nonblocking Backups merupakan fitur MariaDB Enterprise Backup dan MariaDB Enterprise Server yang bertujuan meminimalkan dampak beban kerja selama proses pencadangan.

Ketika MariaDB Enterprise Backup terhubung ke MariaDB Enterprise Server, operasi staging akan dimulai untuk melindungi data selama proses pembacaan.

Fungsi non-blocking backup berbeda dari fungsi backup sebelumnya dalam beberapa hal:
- MariaDB Enterprise Backup pada MariaDB Enterprise Server memiliki optimasi khusus enterprise untuk proses backup staging, termasuk pelacakan pernyataan DDL (DDL statement tracking) yang mengurangi waktu penguncian (lock-time) selama pencadangan.
- MariaDB Backup akan memblokir operasi penulisan, tabel log, dan statistik.
### Memahami Recovery
MariaDB Enterprise Backup membuat backup lengkap maupun inkremental dari data MariaDB Enterprise Server. Selain itu, MariaDB Enterprise Backup juga digunakan untuk memulihkan data dari backup yang dihasilkan menggunakan MariaDB Enterprise Backup.
### Mempersiapkan Backup untuk Recovery
Full backup yang dihasilkan menggunakan MariaDB Enterprise Server pada awalnya belum konsisten berdasarkan titik waktu (point-in-time consistent). Jika pemulihan dilakukan langsung dari raw full backup, InnoDB dapat mengalami crash untuk melindungi data.

Incremental backup yang dihasilkan menggunakan MariaDB Enterprise Backup hanya berisi perubahan sejak backup terakhir sehingga tidak dapat digunakan secara mandiri untuk melakukan pemulihan.

Sebelum melakukan pemulihan, backup harus dipersiapkan terlebih dahulu agar konsisten berdasarkan titik waktu menggunakan perintah --prepare

- Menjalankan perintah --prepare pada full backup akan menyinkronkan tablespace sehingga konsisten berdasarkan titik waktu dan siap digunakan untuk pemulihan.
- Menjalankan perintah --prepare pada incremental backup akan menyinkronkan tablespace sekaligus menerapkan data yang diperbarui ke full backup sebelumnya sehingga menjadi backup lengkap yang siap digunakan untuk pemulihan.
- Menjalankan perintah --prepare pada data yang akan digunakan untuk partial restore (pemulihan satu atau beberapa tabel tertentu) mengharuskan penggunaan opsi --export untuk membuat file .cfg yang diperlukan dalam proses pemulihan.
### Restore Membutuhkan Direktori Data Kosong
Ketika MariaDB Enterprise Backup melakukan pemulihan dari backup, file backup akan disalin atau dipindahkan ke direktori data MariaDB Enterprise Server sesuai dengan lokasi yang ditentukan oleh variabel sistem datadir.

Agar MariaDB Backup dapat memulihkan data dari full backup dan incremental backup dengan aman, direktori data harus dalam keadaan kosong.

Salah satu cara untuk melakukannya adalah dengan memindahkan direktori data lama ke nama direktori yang berbeda dan unik.

Langkah-langkahnya:
1. Pastikan MariaDB Enterprise Server dalam keadaan berhenti.
2. Pindahkan direktori data ke nama yang unik, misalnya /var/lib/mysql-2020-01-01, atau hapus direktori data lama sesuai dengan kapasitas ruang penyimpanan yang tersedia.
3. Buat direktori data baru yang kosong, misalnya dengan perintah mkdir /var/lib/mysql.
4. Jalankan MariaDB Backup untuk memulihkan database ke direktori tersebut.
5. Ubah kepemilikan seluruh file hasil pemulihan ke pengguna sistem yang benar, misalnya menggunakan perintah chown -R mysql:mysql /var/lib/mysql.
6. Jalankan MariaDB Enterprise Server yang sekarang menggunakan direktori data hasil pemulihan.
7. Jika sudah siap dan belum dilakukan sebelumnya, hapus direktori data lama untuk mengosongkan ruang penyimpanan.
### Membuat Backup User
Ketika MariaDB Backup melakukan operasi pencadangan, program ini tidak hanya menyalin file dari direktori data, tetapi juga terhubung ke MariaDB Enterprise Server yang sedang berjalan.

Koneksi tersebut digunakan untuk mengelola lock atau penguncian yang mencegah Server menulis ke suatu file ketika file tersebut sedang dibaca untuk proses backup.

MariaDB Backup membuat koneksi berdasarkan kredensial pengguna yang ditentukan melalui opsi --user dan --password saat menjalankan pencadangan.

Disarankan untuk membuat pengguna khusus yang memiliki izin untuk melakukan backup.

MariaDB Backup membutuhkan pengguna tersebut untuk memiliki hak akses berikut:
- RELOAD
- PROCESS
- LOCK TABLES
- REPLICATION CLIENT
### Contoh pembuatan pengguna dan pemberian hak akses
SQL

CREATE USER 'mariadb-backup'@'localhost'
IDENTIFIED BY 'mbu_passwd';

GRANT RELOAD, PROCESS, LOCK TABLES, BINLOG MONITOR
ON *.*
TO 'mariadb-backup'@'localhost';

Pada contoh tersebut, MariaDB Backup dijalankan pada sistem lokal yang menjalankan MariaDB Enterprise Server. Jika pencadangan dilakukan terhadap server jarak jauh (remote server), autentikasi dan pemberian hak akses pengguna harus disesuaikan.

MariaDB Backup membutuhkan pengguna untuk melakukan operasi pencadangan. Namun, operasi pemulihan tidak memerlukan pengguna karena pemulihan dilakukan ketika MariaDB Enterprise Server sedang tidak berjalan.
### Full Backup dan Restore
Full backup yang dilakukan menggunakan MariaDB Backup berisi seluruh data tabel yang terdapat dalam database.

Ketika melakukan full backup, MariaDB Backup membuat salinan pada tingkat file (file-level copy) dari direktori data MariaDB Enterprise Server. Backup ini tidak menyertakan data log, seperti binary logs (binlog), error logs, general query logs, dan slow query logs.
### Melakukan Full Backup
Ketika melakukan full backup, MariaDB Backup menyimpan hasil backup ke lokasi yang ditentukan melalui opsi --target-dir.

Direktori tujuan harus kosong atau belum tersedia. Selain itu, akun pengguna sistem operasi harus memiliki izin untuk menulis ke direktori tersebut. Akun pengguna database juga diperlukan untuk menjalankan proses backup.

Versi mariadb-backup harus sama dengan versi MariaDB Enterprise Server. Jika versinya tidak sesuai, terkadang dapat terjadi kesalahan atau hasil backup tidak dapat digunakan.

Untuk membuat backup, jalankan mariadb-backup dengan opsi --backup, kemudian masukkan kredensial akun database menggunakan opsi --user dan --password.

BASH

sudo mariadb-backup --backup \
      --target-dir=/data/backups/full \
      --user=mariadb-backup \
      --password=mbu_passwd

 Setelah perintah tersebut dijalankan, hasil backup tersedia pada direktori yang ditentukan melalui --target-dir.
 ### Mempersiapkan Full Backup untuk Recovery
Raw full backup belum konsisten berdasarkan titik waktu sehingga harus dipersiapkan sebelum digunakan untuk pemulihan.

Backup dapat dipersiapkan kapan saja setelah proses pencadangan selesai dan sebelum pemulihan dilakukan. Namun, MariaDB merekomendasikan agar backup dipersiapkan segera setelah proses pencadangan untuk memastikan konsistensi data.

Backup harus dipersiapkan menggunakan versi MariaDB Backup yang sama dengan versi yang digunakan ketika membuat backup tersebut.

Untuk mempersiapkan backup, jalankan mariadb-backup dengan opsi --prepare.

Bash

sudo mariadb-backup --prepare \
   --use-memory=34359738368 \
   --target-dir=/data/backups/full

Untuk mendapatkan performa terbaik, nilai opsi --use-memory sebaiknya disesuaikan dengan nilai innodb_buffer_pool_size pada server.
### Memulihkan dari Full Backup
Setelah full backup dipersiapkan agar konsisten berdasarkan titik waktu, MariaDB Backup dapat digunakan untuk menyalin data backup ke direktori data MariaDB Enterprise Server.

Langkah-langkah pemulihannya:
1. Hentikan MariaDB Enterprise Server.
2. Kosongkan direktori data.
3. Pulihkan data dari direktori full menggunakan opsi --copy-back.

Bash

mariadb-backup --copy-back --target-dir=/data/backups/full

MariaDB Backup menulis file ke direktori data menggunakan pengguna yang sedang aktif. Pengguna tersebut dapat diubah dengan menggunakan sudo.

Untuk memastikan file hasil pemulihan memiliki kepemilikan yang sesuai dengan pengguna yang menjalankan MariaDB Enterprise Server, jalankan perintah berikut dengan menyesuaikan pengguna dan grup yang benar.

Bash

chown -R mysql:mysql /var/lib/mysql

Setelah selesai, jalankan MariaDB Enterprise Server.

Bash

sudo systemctl start mariadb

Ketika Server berjalan, Server akan menggunakan direktori data yang telah dipulihkan.
### Incremental Backup dan Restore
Full backup untuk kumpulan data berukuran besar dapat membutuhkan waktu dan sumber daya yang cukup banyak. MariaDB Backup mendukung penggunaan incremental backup untuk mengurangi dampak tersebut.

Meskipun full backup membutuhkan banyak sumber daya saat proses pencadangan, beban penggunaan sumber daya pada incremental backup lebih banyak terjadi ketika mempersiapkan pemulihan. Pertama, full backup dipersiapkan untuk pemulihan, kemudian setiap incremental backup diterapkan secara berurutan.
### Melakukan Incremental Backup
Ketika melakukan incremental backup, MariaDB Backup membandingkan backup penuh atau inkremental sebelumnya dengan data yang ditemukan pada MariaDB Enterprise Server. Kemudian, MariaDB Backup membuat backup baru yang hanya berisi perubahan data.

Incremental backup didukung untuk tabel InnoDB. Tabel yang menggunakan storage engine lain tetap mendapatkan full backup, meskipun proses yang dijalankan adalah incremental backup.

Untuk membuat backup inkremental berdasarkan full backup, gunakan opsi --incremental-basedir untuk menentukan lokasi full backup sebelumnya dan opsi --target-dir untuk menentukan lokasi penyimpanan incremental backup baru.

Incremental Backup dengan Streamed Output
Ketika melakukan backup menggunakan metode streaming, misalnya untuk mengirimkan data melalui alat kompresi atau enkripsi eksternal, file mariadb_backup_checkpoints yang mencatat posisi untuk backup inkremental berikutnya menjadi bagian dari hasil streaming. Akibatnya, file tersebut tidak tersedia secara langsung di disk untuk digunakan sebagai --incremental-basedir berikutnya.

Gunakan opsi --extra-lsndir untuk menyimpan salinan tambahan file tersebut ke direktori lokal. Kemudian, gunakan direktori tersebut sebagai nilai --incremental-basedir pada proses incremental backup berikutnya.

### Mempersiapkan Incremental Backup
Incremental backup harus diterapkan ke full backup yang telah dipersiapkan sebelum dapat digunakan dalam proses pemulihan.

Jika terdapat beberapa full backup yang dapat dipilih, gunakan full backup terdekat yang dibuat sebelum incremental backup yang ingin dipulihkan.

Direktori full backup juga sebaiknya dicadangkan terlebih dahulu karena isinya akan dimodifikasi ketika data inkremental diterapkan.

Jika direktori full backup belum dipersiapkan, jalankan perintah berikut agar data menjadi konsisten.
### Partial Backup dan Restore
Partial backup merupakan proses pencadangan sebagian tablespace tertentu dari direktori data MariaDB Enterprise Server menggunakan MariaDB Backup.

Partial backup berguna untuk meningkatkan frekuensi pencadangan pada data tertentu, tetapi dapat membuat proses pemulihan menjadi lebih kompleks.

Ketika memilih tablespace untuk partial backup, integritas referensial (referential integrity) perlu diperhatikan.
### Melakukan Partial Backup
Opsi pada baris perintah dapat digunakan untuk mempersempit kumpulan database atau tabel yang akan dimasukkan ke dalam backup.
- --databases: Daftar database yang akan dimasukkan ke dalam backup.
- --databases-exclude: Daftar database yang tidak disertakan dalam backup.
- --databases-file: Lokasi file yang berisi daftar database yang akan dimasukkan.
- --tables: Daftar tabel yang akan dimasukkan ke dalam backup.
- --tables-exclude: Daftar tabel yang tidak disertakan dalam backup.
- --tables-file: Lokasi file yang berisi daftar tabel yang akan dimasukkan.

### mariadb-backup Overview
### Definisi
mariadb-backup adalah alat open source dari MariaDB untuk melakukan pencadangan fisik (physical backup) secara online pada tabel InnoDB, Aria, dan MyISAM.

Sebelumnya, alat ini dikenal dengan nama mariabackup. mariadb-backup mendukung sistem operasi Linux dan Windows serta memungkinkan pencadangan ketika server sedang berjalan.
### Supported Features
Fitur yang didukung mariadb-backup meliputi:
- Backup dan restore tabel dengan enkripsi data (Data-at-Rest Encryption).
- Backup dan restore tabel dengan kompresi halaman InnoDB (InnoDB Page Compression).
- Backup menggunakan metode SST pada Galera Cluster.
- Dukungan sistem operasi Microsoft Windows.
- Backup dan restore tabel menggunakan storage engine MyRocks.
### Supported Features in MariaDB Enterprise Backup
Mulai MariaDB 10.11.8, MariaDB Backup memiliki fitur tambahan, yaitu:
- Mengurangi penguncian (lock) selama backup agar proses lebih cepat.
- Menggunakan perintah BACKUP STAGE dan pencatatan DDL.
- Mendukung pencadangan berbagai storage engine yang menyimpan data pada disk lokal.
### Backup Types
Jenis backup yang didukung:
- Full Backup: Mencadangkan seluruh data.
- Incremental Backup: Mencadangkan perubahan sejak backup sebelumnya.
- Partial Backup: Mencadangkan sebagian data.
- Point-in-Time Recovery (PITR): Memulihkan database ke titik waktu tertentu.
### Installing mariadb-backup
### Installing on Linux
mariadb-backup tersedia dalam paket instalasi MariaDB untuk Linux dan dapat dipasang menggunakan package manager.

Contoh instalasi berdasarkan distribusi Linux:

### 1. Menggunakan yum/dnf (RHEL, CentOS, Fedora)
Bash 

sudo yum install MariaDB-backup
### 2. Menggunakan apt-get (Debian, Ubuntu)
Bash

sudo apt-get install mariadb-backup
### 3. Menggunakan zypper (SLES, OpenSUSE)
Bash

sudo zypper install MariaDB-backup
### Installing on Windows
Pada Windows, mariadb-backup tersedia dalam paket instalasi MSI dan ZIP. Jika menggunakan installer MSI, pilih fitur Backup utilities.
### Usage
Perintah dasar untuk menjalankan mariadb-backup adalah:
### Bash
mariadb-backup <options>
Opsi digunakan untuk menentukan tindakan, lokasi backup, dan pengaturan lainnya.
### Options
Opsi mariadb-backup digunakan untuk mengatur proses pencadangan dan pemulihan. Daftar lengkap opsi tersedia pada dokumentasi resmi MariaDB.
### Option Files
Selain melalui command line, mariadb-backup dapat membaca pengaturan dari file konfigurasi (option files).

Beberapa opsi yang digunakan:
- --print-defaults: Menampilkan daftar argumen program.
- --no-defaults: Tidak membaca pengaturan dari file konfigurasi.
- --defaults-file: Membaca pengaturan dari file tertentu.
- --defaults-extra-file: Membaca file tambahan setelah file konfigurasi global.
- --defaults-group-suffix: Membaca grup opsi tambahan dengan akhiran tertentu.
### Server Option Groups
mariadb-backup dapat membaca pengaturan server dari beberapa grup konfigurasi, antara lain:
- [mariadb-backup]
- [xtrabackup]
- [server]
- [mysqld]
- [mariadb]
- [mariadbd]
- [client-server]
- [galera]

Grup tersebut digunakan untuk membaca pengaturan yang berkaitan dengan MariaDB Server dan proses backup.
### Client Option Groups
Grup konfigurasi yang digunakan untuk membaca pengaturan client meliputi:
- [mariadb-backup]
- [xtrabackup]
- [client]
- [client-server]
- [client-mariadb]
### Backup History Table
mariadb-backup dapat menyimpan riwayat pencadangan dalam tabel database. Fitur ini berguna untuk mencatat aktivitas backup dan mempermudah pengelolaan incremental backup.

Lokasi tabel berbeda berdasarkan versi MariaDB:
- MariaDB 10.11 ke atas: mysql.mariadb_backup_history dengan storage engine InnoDB.
- MariaDB 10.10 ke bawah: PERCONA_SCHEMA.xtrabackup_history dengan storage engine CSV.
### File System Permissions
Pengguna sistem operasi yang menjalankan mariadb-backup harus memiliki izin untuk membaca file database pada sistem file.

Jika MariaDB dipasang menggunakan package manager di Linux, file database biasanya dimiliki oleh pengguna dan grup mysql.
### Using mariadb-backup with Data-at-Rest Encryption
mariadb-backup mendukung enkripsi data yang tersimpan (Data-at-Rest Encryption).

Program ini dapat mendeteksi plugin enkripsi dan kunci yang digunakan server. Data yang sudah terenkripsi akan tetap terenkripsi dalam backup, sedangkan data yang tidak terenkripsi tetap dalam kondisi tidak terenkripsi.

Proses enkripsi dan dekripsi terutama diperlukan saat tahap --prepare untuk menjaga konsistensi data.
### Using mariadb-backup for Galera SSTs
mariadb-backup dapat digunakan sebagai metode SST (State Snapshot Transfer) pada Galera Cluster untuk menyalin data dari satu node ke node lainnya
### Files Backed up by mariadb-backup
mariadb-backup mencadangkan berbagai file database yang diperlukan untuk proses backup dan pemulihan, termasuk file data dari storage engine yang didukung.
### Files Created by mariadb-backup
Selama proses backup dan --prepare, mariadb-backup membuat beberapa file tambahan yang digunakan untuk menyimpan informasi backup dan membantu proses pemulihan.
### Binary Logs
mariadb-backup dapat menyimpan posisi binary log dalam backup melalui opsi --binlog-info.
Informasi tersebut berguna untuk melakukan Point-in-Time Recovery (PITR) dan mengatur replikasi dari backup.
### Known Issues
Beberapa masalah yang dapat terjadi saat menggunakan mariadb-backup:
### 1. No Default Data Directory

mariadb-backup secara default menggunakan lokasi datadir dari server. Jika lokasi tersebut tidak sesuai, direktori data perlu ditentukan dengan benar.
### 2. Too Many Open Files

Kesalahan ini terjadi ketika jumlah file yang dibuka melebihi batas sistem operasi.

Salah satu solusinya adalah meningkatkan batas file menggunakan opsi open_files_limit.
### contoh
INI

[mariadb-backup]
open_files_limit=65535

Batas tersebut juga dapat diatur melalui file /etc/security/limits.conf.
### Attribute
- --backup: Menjalankan proses pencadangan.
- --prepare: Mempersiapkan backup agar siap dipulihkan.
- --target-dir: Menentukan lokasi penyimpanan backup.
- --user: Menentukan akun database.
- --password: Menentukan kata sandi akun database.
- --binlog-info: Menyimpan informasi posisi binary log.
- --open-files-limit: Mengatur batas jumlah file yang dapat dibuka.
- --history: Mengaktifkan pencatatan riwayat backup.
### Security and Privacy
mariadb-backup mendukung enkripsi data dan membutuhkan akun khusus dengan hak akses yang sesuai. File backup harus dijaga keamanannya karena dapat berisi data penting dan sensitif.
### Technical Summary
mariadb-backup merupakan alat pencadangan fisik MariaDB yang mendukung full, incremental, dan partial backup. Alat ini dapat digunakan pada Linux dan Windows serta mendukung enkripsi, Galera Cluster, dan berbagai storage engine.
### Compatibility
- Mendukung MariaDB dengan storage engine InnoDB, Aria, dan MyISAM.
- Mendukung MyRocks.
- Tersedia untuk Linux dan Windows.
- Mendukung Galera Cluster.
- Versi MariaDB Backup sebaiknya disesuaikan dengan versi MariaDB Server yang digunakan.
### Reference
- MariaDB Documentation - mariadb-backup Overview

### MariaDB Backup Options
### Definisi 
mariadb-backup (sebelumnya bernama mariabackup) adalah alat untuk melakukan backup database MariaDB menggunakan perintah melalui terminal.

Dokumentasi ini membahas berbagai opsi atau perintah yang digunakan untuk membuat, menyiapkan, dan mengembalikan backup database, termasuk backup penuh, incremental, dan streaming.
### Referensi Perintah yang Sering Digunakan

--backup: Membuat backup database.

--target-dir: Menentukan folder tempat menyimpan hasil backup.

--prepare: Menyiapkan backup agar bisa digunakan untuk restore.

--copy-back: Mengembalikan backup dengan cara menyalin file.

--move-back: Mengembalikan backup dengan cara memindahkan file.

--incremental-basedir: Menentukan lokasi backup sebelumnya sebagai dasar backup incremental.

--incremental-dir: Menentukan lokasi backup incremental saat proses persiapan.

--slave-info, --binlog-info, --galera-info: Menyimpan informasi replikasi dan Galera Cluster.

--stream: Mengirim hasil backup dalam bentuk aliran data (stream).
### Contoh Penggunaan Umum

1. Membuat backup penuh

mariadb-backup --backup --target-dir=/backups/full \
  --user=mariadb-backup --password=...

2. Menyiapkan backup

mariadb-backup --prepare --target-dir=/backups/full

3. Mengembalikan backup

mariadb-backup --copy-back --target-dir=/backups/full

4. Membuat backup incremental

mariadb-backup --backup --target-dir=/backups/inc1 \
  --incremental-basedir=/backups/full

### Related Pages

MariaDB Backup Overview

Full Backup and Restore

Incremental Backup and Restore

Using Encryption and Compression Tools With mariadb-backup
### Options
### 1. Opsi Backup dan Restore
--backup: Membuat backup database. Bisa digunakan untuk backup penuh maupun incremental.

--prepare: Menyiapkan file backup agar datanya siap dikembalikan ke server.

--apply-log: Memiliki fungsi yang sama dengan --prepare.

--apply-log-only: Hanya menjalankan tahap penerapan redo log. Opsi ini sebelumnya digunakan untuk backup incremental, tetapi sekarang sudah tidak diperlukan dan tidak didukung.

--copy-back: Mengembalikan backup dengan menyalin file ke folder data MariaDB. File backup asli tetap tersimpan.

--move-back: Mengembalikan backup dengan memindahkan file ke folder data MariaDB. File backup tidak lagi tersimpan di lokasi sebelumnya.

--target-dir: Menentukan folder tujuan penyimpanan file backup.

--datadir: Menentukan lokasi folder data utama MariaDB.

--force-non-empty-directories: Mengizinkan proses restore dilakukan pada folder yang tidak kosong. Namun, opsi ini tidak mengizinkan file yang sudah ada untuk ditimpa.

--no-timestamp: Mencegah pembuatan folder backup dengan nama waktu. Hanya berlaku dalam mode innobackupex.

--export: Membuat file .cfg saat proses --prepare untuk membantu pemindahan tablespace InnoDB.
### 2. Opsi Backup Database dan Tabel

--databases: Menentukan database atau tabel tertentu yang ingin di-backup.

--databases-exclude: Mengecualikan database atau tabel tertentu dari backup.

--databases-file: Mengambil daftar database dan tabel dari sebuah file.

--tables: Menentukan tabel yang ingin disertakan dalam backup menggunakan pola regular expression (regex).

--tables-exclude: Menentukan tabel yang tidak ingin disertakan dalam backup.

--tables-file: Mengambil daftar tabel yang ingin di-backup dari sebuah file.

--include: Menentukan tabel berdasarkan pola nama tabel. Hanya berlaku dalam mode innobackupex.

--incremental: Mengaktifkan backup incremental dalam mode innobackupex.
### 3. Opsi Incremental Backup

Backup incremental hanya menyimpan perubahan data sejak backup sebelumnya. Beberapa opsi yang digunakan:

--incremental-basedir: Menentukan lokasi backup sebelumnya yang dijadikan dasar backup incremental.

--incremental-dir: Menentukan lokasi backup incremental yang akan diterapkan saat proses --prepare.

--incremental-lsn: Menentukan nilai LSN (Log Sequence Number) sebagai dasar backup. Nilai yang salah dapat menyebabkan backup tidak bisa digunakan.

--incremental-force-scan: Memaksa pemeriksaan seluruh halaman data saat backup incremental. Pada MariaDB, opsi ini tidak berguna karena fitur bitmap halaman yang berubah tidak didukung.

--incremental-history-name: Memberikan nama khusus untuk mengelompokkan riwayat backup.

--incremental-history-uuid: Menentukan UUID untuk mengenali backup sebelumnya yang akan dijadikan dasar incremental.
### --incremental-basedir: Menentukan lokasi backup sebelumnya yang dijadikan dasar backup incremental.

--incremental-dir: Menentukan lokasi backup incremental yang akan diterapkan saat proses --prepare.

--incremental-lsn: Menentukan nilai LSN (Log Sequence Number) sebagai dasar backup. Nilai yang salah dapat menyebabkan backup tidak bisa digunakan.

--incremental-force-scan: Memaksa pemeriksaan seluruh halaman data saat backup incremental. Pada MariaDB, opsi ini tidak berguna karena fitur bitmap halaman yang berubah tidak didukung.

--incremental-history-name: Memberikan nama khusus untuk mengelompokkan riwayat backup.

--incremental-history-uuid: Menentukan UUID untuk mengenali backup sebelumnya yang akan dijadikan dasar incremental.

Contoh backup incremental:

mariadb-backup --backup \
  --incremental-basedir=/data/backups/full \
  --target-dir=/data/backups/inc1

4. Opsi Informasi Backup dan Replikasi

--binlog-info: Mengatur pengambilan informasi posisi binary log saat backup.

OFF: Tidak mengambil informasi binary log.

ON: Mengambil informasi binary log dengan penguncian jika tersedia.

AUTO: Menggunakan metode yang didukung server.

LOCKLESS: Tidak didukung oleh MariaDB Server.

--slave-info: Menyimpan informasi server utama dan posisi binary log dari server replica ke file xtrabackup_slave_info.

--galera-info: Menyimpan informasi status node Galera Cluster ke file xtrabackup_galera_info.

--history: Menyimpan riwayat proses backup ke tabel MariaDB. Mulai MariaDB 10.11, informasi disimpan di mysql.mariadb_backup_history.

--incremental-history-name: Memberikan nama untuk riwayat backup incremental.
### 5. Opsi Streaming dan Kompresi

--stream: Mengirim file backup ke output standar (stdout) dalam format tertentu, seperti xbstream.

--extra-lsndir: Menyimpan salinan tambahan file informasi backup, seperti xtrabackup_checkpoints dan xtrabackup_info. Berguna saat menggunakan streaming dan backup incremental.

--compress: Mengompres file backup menggunakan algoritma QuickLZ. Opsi ini sudah tidak disarankan karena menggunakan pustaka yang tidak lagi dikembangkan.

--compress-chunk-size: Menentukan ukuran potongan data yang diproses oleh setiap thread kompresi. Nilai default-nya 64K.

--compress-threads: Menentukan jumlah thread yang digunakan untuk proses kompresi.

--decompress: Membuka kembali file backup yang sebelumnya dikompres menggunakan QuickLZ. Membutuhkan aplikasi qpress.
### 6. Opsi Koneksi ke Server

--user: Menentukan nama pengguna untuk terhubung ke MariaDB Server.

--password: Menentukan kata sandi pengguna.

--host: Menentukan alamat host atau IP server yang digunakan untuk koneksi. Opsi ini tidak membuat mariadb-backup bisa melakukan backup langsung dari server jarak jauh.

--port: Menentukan port MariaDB Server.

--socket: Menentukan lokasi file socket untuk koneksi ke server lokal.

--plugin-dir: Menentukan lokasi folder plugin server, terutama saat proses --prepare.

--ssl: Mengaktifkan koneksi aman menggunakan TLS.

--ssl-ca: Menentukan file sertifikat Certificate Authority (CA).

--ssl-capath: Menentukan folder yang berisi sertifikat CA.

--ssl-cert: Menentukan file sertifikat klien.

--ssl-key: Menentukan file kunci pribadi klien.

--ssl-cipher: Menentukan jenis cipher yang diizinkan untuk koneksi TLS.

--ssl-crl: Menentukan file daftar sertifikat yang sudah dicabut.

--ssl-crlpath: Menentukan folder yang berisi daftar sertifikat yang sudah dicabut.

--ssl-verify-server-cert: Mengaktifkan pemeriksaan sertifikat server.

--tls-version: Menentukan versi protokol TLS yang boleh digunakan.
### Security and Privacy

Gunakan akun database dengan hak akses yang sesuai saat menjalankan backup.

Lindungi file backup karena di dalamnya terdapat data database.

Gunakan TLS (--ssl) untuk mengamankan koneksi antara mariadb-backup dan server.

Simpan file sertifikat dan kunci pribadi TLS di lokasi yang aman.

Sebelum melakukan restore, pastikan file backup berasal dari sumber yang benar dan sudah melalui proses --prepare.
### Technical Summary

mariadb-backup menyediakan berbagai opsi untuk mengatur proses backup dan restore MariaDB. Opsi utamanya adalah --backup, --prepare, --copy-back, dan --move-back.

Selain itu, tersedia opsi untuk backup incremental, pemilihan database dan tabel, streaming, kompresi, koneksi aman, serta pengaturan InnoDB.
### Compatibility

mariadb-backup sebelumnya dikenal dengan nama mariabackup.

Beberapa opsi hanya berlaku pada mode kompatibilitas innobackupex.

Beberapa opsi lama sudah deprecated, dihapus, atau tidak lagi memiliki pengaruh pada versi MariaDB terbaru.

Dukungan opsi tertentu dapat berbeda tergantung versi MariaDB yang digunakan.

### Reference

MariaDB Backup Options

### Full Backup and Restore (mariadb-backup)
### Definisi
mariadb-backup (sebelumnya bernama mariabackup) adalah alat yang digunakan untuk membuat dan mengembalikan cadangan database MariaDB.

Ada dua jenis backup yang bisa dilakukan:

Full Backup: Membuat salinan seluruh database ke folder kosong.

Incremental Backup: Menyimpan perubahan data sejak backup sebelumnya.

Dokumentasi ini membahas cara membuat full backup, menyiapkannya, dan mengembalikannya.

### 1. Membuat Full Backup

Untuk membuat backup, gunakan perintah mariadb-backup dengan opsi berikut:

--backup: Menjalankan proses backup.

--target-dir: Menentukan folder tempat menyimpan hasil backup.

Folder tujuan harus kosong atau belum tersedia.

Contoh:

mariadb-backup --backup \
  --target-dir=/var/mariadb/backup/ \
  --user=mariadb-backup --password=mypassword

Lama proses backup bergantung pada ukuran database. Prosesnya juga bisa dihentikan kapan saja karena tidak mengubah isi database.

Jika folder tujuan belum ada, mariadb-backup akan membuatnya. Namun, jika folder sudah berisi file, proses backup akan gagal.

### 2. Menggunakan Fitur Riwayat Backup

Opsi --history digunakan untuk menyimpan informasi backup ke dalam database. Dengan begitu, backup dapat dikenali menggunakan nama tertentu tanpa harus menyebutkan lokasi foldernya.

Contoh:

mariadb-backup --backup \
  --target-dir=/var/mariadb/backup/ \
  --user=mariadb-backup --password=mypassword \
  --history=full_backup_weekly

Hak akses: Pengguna backup membutuhkan izin INSERT, CREATE, dan ALTER pada tabel riwayat backup.

MariaDB 10.11 ke atas menggunakan mysql.mariadb_backup_history.

Versi yang lebih lama menggunakan PERCONA_SCHEMA.xtrabackup_history.

Jika izin tidak mencukupi, proses penyalinan file backup bisa selesai, tetapi penyimpanan riwayatnya akan gagal.

### 3. Menyiapkan Backup untuk Restore

File hasil backup belum bisa langsung digunakan karena setiap file disalin pada waktu yang berbeda. Akibatnya, data belum tentu berada dalam kondisi konsisten.

Sebelum melakukan restore, backup harus disiapkan menggunakan opsi --prepare.

Contoh:

mariadb-backup --prepare \
  --target-dir=/var/mariadb/backup/

### 4. Tahapan Persiapan Backup

Saat membuat dan menyiapkan backup, gunakan versi mariadb-backup yang sesuai dengan versi MariaDB sumber.

Contohnya:

Jika melakukan upgrade dari MariaDB 10.6 ke 10.11, gunakan mariadb-backup versi 10.6.

Jika melakukan upgrade dari MariaDB 10.11 ke 11.4, gunakan mariadb-backup versi 10.11.

Tahapannya:

Jalankan mariadb-backup --backup untuk membuat backup.

Jalankan mariadb-backup --prepare untuk menyiapkan backup agar bisa dipulihkan.

### 5. Mengembalikan Backup (Restore)

Setelah proses backup dan persiapan selesai, gunakan salah satu opsi berikut:

--copy-back: Menyalin file backup ke folder data MariaDB. File backup asli tetap tersimpan.

--move-back: Memindahkan file backup ke folder data MariaDB. File backup asli tidak lagi berada di lokasi sebelumnya.

Sebelum restore:

Hentikan proses MariaDB Server.

Pastikan folder datadir dalam keadaan kosong.

Jalankan perintah restore.

Contoh menggunakan --copy-back:

mariadb-backup --copy-back \
  --target-dir=/var/mariadb/backup/

Setelah proses restore, kepemilikan file mungkin perlu disesuaikan dengan pengguna MariaDB Server. Biasanya pengguna dan grup yang digunakan adalah mysql.

Contoh:

chown -R mysql:mysql /var/lib/mysql/

Terakhir, jalankan kembali MariaDB Server.

### 6. Restore Menggunakan Alat Lain

Setelah melalui proses --prepare, hasil backup sudah menjadi folder data MariaDB yang siap digunakan.

Karena itu, proses restore juga bisa dilakukan menggunakan alat penyalinan file lain, seperti cp atau rsync, selama proses MariaDB Server di server tujuan sedang dihentikan.

Contoh menggunakan rsync:

rsync -avrP /var/mariadb/backup /var/lib/mysql/
chown -R mysql:mysql /var/lib/mysql/

### Security and Privacy

Gunakan akun backup dengan hak akses yang sesuai.

Lindungi folder backup karena berisi salinan data database.

Pastikan MariaDB Server dihentikan sebelum melakukan restore.

Pastikan kepemilikan file dan folder sudah sesuai setelah restore.

### Technical Summary

Full backup digunakan untuk membuat salinan lengkap database MariaDB. Prosesnya dilakukan dengan --backup, kemudian hasilnya disiapkan menggunakan --prepare.

Untuk mengembalikan database, gunakan --copy-back atau --move-back. Restore juga bisa dilakukan menggunakan alat lain seperti rsync, asalkan backup sudah disiapkan dan server tujuan dihentikan.

### Compatibility

mariadb-backup sebelumnya bernama mariabackup.

Gunakan versi mariadb-backup yang sesuai dengan versi MariaDB sumber saat membuat dan menyiapkan backup.

Fitur riwayat backup menggunakan tabel berbeda tergantung versi MariaDB.

### Reference

MariaDB - Full Backup and Restore

### Incremental Backup and Restore (mariadb-backup)
### Definisi
mariadb-backup (sebelumnya bernama mariabackup) menyediakan dua jenis backup, yaitu:

Full Backup: Membuat salinan lengkap database ke folder kosong.

Incremental Backup: Menyimpan perubahan data sejak backup sebelumnya.

Backup incremental membutuhkan full backup sebagai dasar.

Cara Kerja Incremental Backup

InnoDB menggunakan angka bernama LSN (Log Sequence Number) untuk mencatat perubahan data. Setiap kali data pada tabel InnoDB diubah, nilai LSN akan bertambah.

Saat melakukan incremental backup, mariadb-backup membandingkan LSN pada backup sebelumnya dengan LSN di database. Setelah itu, hanya halaman data InnoDB yang mengalami perubahan yang akan diperbarui.

Catatan penting:

Backup incremental hanya bekerja secara bertahap pada InnoDB.

Tabel dengan storage engine lain, seperti MyISAM, Aria, CSV, ARCHIVE, dan MyRocks, tetap disalin secara penuh setiap kali backup.

Jika sebagian besar data menggunakan storage engine selain InnoDB, ukuran incremental backup bisa hampir sama dengan full backup.

Karena itu, incremental backup lebih efektif jika tabel berukuran besar atau sering berubah menggunakan InnoDB.

### 1. Membuat Full Backup

Sebelum melakukan incremental backup, buat full backup terlebih dahulu menggunakan --backup dan --target-dir.

Contoh:

mariadb-backup --backup \
  --target-dir=/var/mariadb/backup/ \
  --user=mariadb-backup --password=mypassword

Perintah tersebut membuat salinan seluruh database ke folder /var/mariadb/backup.

Informasi LSN dapat dilihat pada file mariadb_backup_checkpoints.

Contoh isi file:

backup_type = full-backuped
from_lsn = 0
to_lsn = 1635102
last_lsn = 1635102
recover_binlog_info = 0

### 2. Membuat Incremental Backup

Setelah full backup selesai, buat incremental backup untuk menyimpan perubahan data berikutnya.

Gunakan opsi:

--backup: Menjalankan proses backup.

--target-dir: Menentukan folder penyimpanan incremental backup.

--incremental-basedir: Menentukan lokasi backup sebelumnya sebagai dasar.

Folder tujuan incremental backup harus kosong.

Contoh:

mariadb-backup --backup \
  --target-dir=/var/mariadb/inc1/ \
  --incremental-basedir=/var/mariadb/backup/ \
  --user=mariadb-backup --password=mypassword

Perintah tersebut menyimpan perubahan data ke folder /var/mariadb/inc1/.

Informasi LSN terbaru juga tersimpan dalam file mariadb_backup_checkpoints.

Contohnya:

backup_type = incremental
from_lsn = 1635102
to_lsn = 1635114
last_lsn = 1635114
recover_binlog_info = 0

Untuk backup berikutnya, gunakan folder incremental sebelumnya sebagai dasar.

Contoh:

mariadb-backup --backup \
  --target-dir=/var/mariadb/inc2/ \
  --incremental-basedir=/var/mariadb/inc1/ \
  --user=mariadb-backup --password=mypassword

Catatan: Pada MariaDB 11.0 dan versi sebelumnya, file informasi checkpoint bernama xtrabackup_checkpoints. Nama tersebut tetap dikenali untuk backup dari versi lama.

### 3. Menggunakan Tabel Riwayat Backup

Selain menggunakan lokasi folder, rangkaian backup juga bisa dikelola melalui tabel riwayat backup. Dengan cara ini, backup sebelumnya dapat dipanggil menggunakan nama.

Membuat full backup:

Gunakan --history untuk memberi nama pada backup.

mariadb-backup --backup --target-dir=/full \
  --history=full_backup_1

Membuat incremental backup:

Gunakan --incremental-history-name untuk menentukan nama backup dasar. Tambahkan --history untuk menyimpan riwayat incremental backup yang baru.

mariadb-backup --backup --target-dir=/inc1 \
  --incremental-history-name=full_backup_1 \
  --history=inc_backup_1

Hak akses:

SELECT: Membaca informasi backup sebelumnya.

INSERT: Menyimpan riwayat backup baru.

Selain nama backup, --incremental-history-uuid juga bisa digunakan untuk merujuk backup berdasarkan ID unik yang dibuat oleh mariadb-backup.

### 4. Menggabungkan Backup dengan --stream

Opsi --stream digunakan untuk mengirim hasil backup sebagai aliran data. Biasanya opsi ini digabungkan dengan alat eksternal untuk melakukan kompresi atau enkripsi.

File mariadb_backup_checkpoints juga ikut masuk ke dalam hasil stream sehingga tidak bisa langsung dibaca. Untuk menyimpan salinan file tersebut di folder terpisah, gunakan --extra-lsndir.

Contoh:

# Full backup
mariadb-backup --backup --stream=mbstream \
  --user=mariadb-backup --password=mypassword \
  --extra-lsndir=backup_base | gzip > backup_base.gz

# Incremental backup
mariadb-backup --backup --stream=mbstream \
  --incremental-basedir=backup_base \
  --user=mariadb-backup --password=mypassword \
  --extra-lsndir=backup_inc1 | gzip > backup-inc1.gz

Folder backup_base menyimpan informasi checkpoint yang dibutuhkan untuk membuat incremental backup berikutnya.

### 5. Menyiapkan Backup (Prepare)

Sebelum restore, semua incremental backup harus diterapkan ke full backup terlebih dahulu menggunakan opsi --prepare.

Tahapannya:

Pertama, siapkan full backup:

mariadb-backup --prepare \
  --target-dir=/var/mariadb/backup

Perintah ini menyelaraskan full backup dengan perubahan yang tercatat dalam InnoDB redo log.

Kedua, terapkan incremental backup pertama:

mariadb-backup --prepare \
  --target-dir=/var/mariadb/backup \
  --incremental-dir=/var/mariadb/inc1

Perintah tersebut menerapkan perubahan dari folder inc1 ke full backup.

Jika memiliki incremental backup berikutnya, ulangi proses yang sama sesuai urutan backup.

### 6. Mengembalikan Backup (Restore)

Setelah semua incremental backup diterapkan, hasil backup siap dikembalikan ke database.

Gunakan salah satu opsi berikut:

--copy-back: Menyalin file backup ke folder data MariaDB. File backup asli tetap tersimpan.

--move-back: Memindahkan file backup ke folder data MariaDB. File backup asli tidak lagi tersedia di lokasi sebelumnya.

Sebelum restore:

Hentikan proses MariaDB Server.

Pastikan folder datadir kosong.

Jalankan perintah restore.

Contoh menggunakan --copy-back:

mariadb-backup --copy-back \
  --target-dir=/var/mariadb/backup/

Setelah restore, sesuaikan kepemilikan file dengan pengguna dan grup MariaDB Server. Biasanya keduanya menggunakan mysql.

Contoh:

chown -R mysql:mysql /var/lib/mysql/

Terakhir, jalankan kembali MariaDB Server.

### Security and Privacy

Gunakan akun backup dengan hak akses yang sesuai.

Lindungi folder backup karena berisi salinan data database.

Pastikan MariaDB Server dihentikan sebelum melakukan restore.

Periksa kepemilikan file setelah proses restore agar sesuai dengan pengguna MariaDB Server.

### Technical Summary

Incremental backup digunakan untuk menyimpan perubahan data sejak backup sebelumnya. Proses ini menggunakan LSN untuk mendeteksi perubahan pada halaman data InnoDB.

Tahapannya:

Buat full backup menggunakan --backup.

Buat incremental backup menggunakan --incremental-basedir.

Siapkan full backup menggunakan --prepare.

Terapkan setiap incremental backup menggunakan --incremental-dir.

Kembalikan hasil backup menggunakan --copy-back atau --move-back.

### Compatibility

mariadb-backup sebelumnya bernama mariabackup.

Backup incremental bertahap hanya berlaku untuk InnoDB.

Pada MariaDB 11.0 dan versi sebelumnya, file checkpoint bernama xtrabackup_checkpoints.

Hak akses tabel riwayat backup bergantung pada operasi yang dilakukan.

### Reference
MariaDB - Incremental Backup and Restore

### Partial Backup and Restore (mariadb-backup)
### Definisi
mariadb-backup (sebelumnya bernama mariabackup) menyediakan fitur partial backup, yaitu proses mencadangkan database atau tabel tertentu saja, bukan seluruh database.

Fitur ini dapat digunakan selama tabel atau partisi yang dicadangkan menggunakan InnoDB file-per-table tablespace.

### Backing up the Database Server

Untuk membuat partial backup, jalankan mariadb-backup dengan opsi --backup dan --target-dir. Folder tujuan harus kosong atau belum tersedia.

Beberapa opsi yang dapat digunakan:

--databases: Memilih database yang ingin dicadangkan.

--databases-exclude: Mengecualikan database tertentu dari backup.

--databases-file: Membaca daftar database dari sebuah file.

--tables: Memilih tabel yang ingin dicadangkan.

--tables-exclude: Mengecualikan tabel tertentu dari backup.

--tables-file: Membaca daftar tabel dari sebuah file.

Opsi pemilihan database dan tabel yang tidak menggunakan file mendukung pola regular expression (regex).

Contoh backup database dan tabel tertentu:

mariadb-backup --backup \
   --target-dir=/var/mariadb/backup/ \
   --databases='app1 app2' --tables='tab_[0-9]+' \
   --user=mariadb-backup --password=mypassword

Perintah tersebut mencadangkan database yang dipilih beserta tabel yang sesuai dengan pola nama tabel.

### Menggunakan --history pada Partial Backup

Opsi --history dapat digunakan untuk mencatat proses partial backup ke tabel riwayat backup. Catatan ini berguna untuk keperluan audit.

Contoh:

mariadb-backup --backup --databases="db1" \
  --target-dir=/backup --history=partial_db1

Hal yang perlu diperhatikan:

Partial backup tidak dapat digunakan sebagai dasar untuk rangkaian incremental backup menggunakan --incremental-history-name.

Partial backup tidak dapat memilih sebagian partisi dari sebuah tabel. Jika tabel dipartisi, pemilihan backup berlaku untuk seluruh tabel.

Jika hanya ingin mencadangkan partisi tertentu, salah satu alternatifnya adalah mengekspor file-per-table tablespace dari partisi tersebut.

Lama proses backup bergantung pada ukuran database atau tabel yang dicadangkan.

Proses backup dapat dibatalkan karena tidak mengubah data database.

Folder tujuan akan dibuat otomatis jika belum tersedia. Jika folder sudah berisi file, proses backup akan gagal.

### Preparing the Backup

File hasil backup belum tentu konsisten karena data disalin pada waktu yang berbeda selama proses backup. Karena itu, file tersebut tidak bisa langsung digunakan untuk restore.

Sebelum restore, backup harus disiapkan menggunakan opsi --prepare agar data menjadi konsisten.

Partial backup menggunakan fitur transportable tablespaces milik InnoDB. Untuk mengimpor tablespace, InnoDB membutuhkan file berekstensi .cfg. Oleh karena itu, gunakan opsi --export saat proses persiapan backup.

Contoh:

mariadb-backup --prepare --export \
   --target-dir=/var/mariadb/backup/

Jika proses selesai tanpa error, backup sudah siap digunakan untuk restore.

Catatan kompatibilitas: Pada versi MariaDB yang belum mendukung opsi --export, file .cfg tidak dapat dibuat saat proses --prepare. Namun, dalam banyak kasus, tablespace masih dapat diimpor hanya menggunakan file .ibd.

Restoring the Backup

Proses restore partial backup berbeda dengan full backup. Partial backup bukan folder data MariaDB yang lengkap karena data dictionary InnoDB masih menyimpan informasi tabel dan database yang tidak ikut dicadangkan.

Oleh karena itu, opsi --copy-back dan --move-back tidak digunakan untuk mengembalikan partial backup secara langsung. File tablespace InnoDB harus diimpor secara manual ke server tujuan.

Restoring Individual Non-Partitioned Tables

Untuk mengembalikan tabel yang tidak menggunakan partisi:

Cari file .ibd dan .cfg milik tabel di folder backup.

Impor kedua file tersebut menggunakan proses Importing Transportable Tablespaces for Non-partitioned Tables.

Restoring Individual Partitions and Partitioned Tables

Untuk mengembalikan tabel yang menggunakan partisi:

Cari file .ibd dan .cfg dari partisi yang ingin dikembalikan.

Impor file tersebut menggunakan proses Importing Transportable Tablespaces for Partitioned Tables.

Restoring Individual Tables with Full-Text Indexes

Saat mengembalikan tabel yang memiliki indeks Full-Text Search (FTS), InnoDB terkadang menghasilkan error schema mismatch.

Untuk mengatasinya, file .cfg perlu dihapus, data diimpor ke tabel tanpa indeks tambahan, lalu indeks yang dibutuhkan dibuat kembali.

Contoh mengembalikan tabel t1 dari database db1:

Hapus tabel yang akan dipulihkan:

DROP TABLE IF EXISTS db1.t1;

Buat tabel kosong untuk menampung data:

CREATE TABLE db1.t1(f1 CHAR(10)) ENGINE=INNODB;

Buang tablespace tabel tersebut:

ALTER TABLE db1.t1 DISCARD TABLESPACE;

Salin file tabel dari folder backup ke folder data database:

sudo cp /data/backups/part/db1/t1.* /var/lib/mysql/db1

Hapus file .cfg:

sudo rm /var/lib/mysql/db1/t1.cfg

Atur kepemilikan file agar sesuai dengan pengguna sistem MariaDB:

sudo chown mysql:mysql /var/lib/mysql/db1/t1.*

### Impor tablespace ke tabel:

ALTER TABLE db1.t1 IMPORT TABLESPACE;

Periksa apakah data berhasil dikembalikan:

SELECT * FROM db1.t1;

Buat kembali indeks Full-Text yang dibutuhkan:

ALTER TABLE db1.t1 FORCE, ADD FULLTEXT INDEX f_idx(f1);

Periksa struktur tabel setelah proses restore:

SHOW CREATE TABLE db1.t1\G

Setelah langkah-langkah tersebut selesai, tabel beserta indeks Full-Text-nya sudah berhasil dipulihkan.

### Security and Privacy

Batasi akses ke file backup karena dapat berisi data penting dari database.

Gunakan akun MariaDB dengan hak akses yang sesuai saat menjalankan backup.

Pastikan file backup berasal dari sumber tepercaya sebelum mengimpornya.

Periksa kembali kepemilikan dan izin akses file setelah proses restore.

### Technical Summary

Partial backup pada mariadb-backup memungkinkan pengguna memilih database atau tabel tertentu untuk dicadangkan. Opsi seperti --databases, --tables, dan --tables-exclude membantu mengatur data yang disertakan.

Sebelum restore, backup harus diproses menggunakan --prepare --export. Pengembalian data dilakukan dengan mengimpor tablespace secara manual, bukan menggunakan --copy-back atau --move-back.

### Compatibility

Partial backup hanya mendukung tabel atau partisi yang menggunakan InnoDB file-per-table tablespace.

Pemilihan sebagian partisi dari sebuah tabel belum didukung.

Dukungan opsi --export bergantung pada versi MariaDB yang digunakan.

Beberapa versi lama mungkin dapat mengimpor tablespace tanpa file .cfg, tetapi hal ini tidak selalu berhasil.

### Reference
Partial Backup and Restore (mariadb-backup)

MariaDB Backup Options

MariaDB Backup Overview

### Point-In-Time Recovery (PITR, mariadb-backup)
### Definisi 
Point-In-Time Recovery (PITR) adalah proses mengembalikan database ke kondisi pada waktu tertentu. Metode ini berguna ketika ingin memulihkan data hingga sebelum terjadi kesalahan atau kehilangan data.

Backup biasa dapat mengembalikan data ke kondisi saat backup dibuat, tetapi tidak mengembalikan perubahan yang tersimpan dalam binary log. Oleh karena itu, PITR dilakukan dengan dua tahap:

Mengembalikan data menggunakan full backup atau incremental backup.

Menggunakan mysqlbinlog untuk menerapkan perubahan dari binary log sampai waktu yang diinginkan.
### Menemukan Posisi Binary Log

Saat MariaDB Backup dijalankan pada server yang mengaktifkan binary log, informasi posisi binary log akan disimpan dalam file:

mariadb_backup_binlog_info: Nama file pada versi terbaru.

xtrabackup_binlog_info: Nama file pada versi lama.

Binary log harus diaktifkan agar PITR dapat dilakukan.

Contoh melihat informasi posisi binary log:

cat /data/backups/full/mariadb_backup_binlog_info

Contoh hasil:

mariadb-node4.00001     321

Angka 321 menunjukkan posisi awal binary log yang akan digunakan saat proses pemulihan.
### Mengatur Data Directory Baru

Ubah file konfigurasi MariaDB, misalnya my.cnf, agar menggunakan folder data baru. Cara ini membantu memisahkan data hasil pemulihan dari data sebelumnya.

Contoh:

[mysqld]
datadir=/var/lib/mysql_new
### Mengembalikan Backup

Pulihkan data dari full backup atau incremental backup yang sudah disiapkan sebelumnya. Proses restore dilakukan ke folder data baru yang telah ditentukan.

### Menjalankan MariaDB Server

Setelah proses restore selesai, jalankan kembali MariaDB Server menggunakan perintah:

systemctl start mariadb

### Membuat Script Menggunakan mysqlbinlog

Gunakan utilitas mysqlbinlog untuk membuat file SQL dari binary log. Perintah ini menggunakan posisi awal binary log dan waktu akhir pemulihan yang diinginkan.

Contoh:

mysqlbinlog --start-position=321 \
      --stop-datetime="2019-06-28 12:00:00" \
      /var/lib/mysql/mariadb-node4.00001 \
      > mariadb-binlog.sql

  --start-position=321: Menentukan posisi awal pembacaan binary log.

--stop-datetime: Menentukan batas waktu pemulihan.

/var/lib/mysql/mariadb-node4.00001: Menentukan file binary log yang dibaca.

> mariadb-binlog.sql: Menyimpan hasilnya ke dalam file SQL.

Perintah ini dijalankan menggunakan pengguna biasa, bukan root.
### Menjalankan Script Pemulihan

Setelah file SQL berhasil dibuat, jalankan script tersebut pada server MariaDB yang menggunakan data directory baru.

Contoh:

mariadb < mariadb-binlog.sql

Perintah tersebut menerapkan kembali perubahan dari binary log hingga waktu yang telah ditentukan.
### Technical Summary

PITR memungkinkan database dikembalikan ke waktu tertentu dengan menggabungkan full atau incremental backup dan binary log.

Prosesnya dimulai dengan mencari posisi binary log, menyiapkan data directory baru, mengembalikan backup, lalu menggunakan mysqlbinlog untuk menerapkan perubahan sampai waktu yang diinginkan.
### Compatibility

PITR membutuhkan binary log yang sudah diaktifkan pada MariaDB Server.

Nama file informasi binary log dapat berbeda berdasarkan versi MariaDB.

MariaDB 13.0 menyediakan metode PITR alternatif menggunakan InnoDB log archiving.
### Reference

Point-In-Time Recovery (PITR, mariadb-backup)

### Restoring Individual Databases From a Full Backup (mariadb-backup)
### Definisi
mariadb-backup sebelumnya dikenal dengan nama mariabackup.

Pemulihan satu database dari full backup tidak dapat dilakukan secara langsung dengan mudah menggunakan mariadb-backup. Memindahkan file data saja ke datadir juga tidak cukup karena tabel belum terdaftar di InnoDB, sehingga dapat menyebabkan error.

Ada dua cara yang dapat digunakan:

Melakukan full restore ke database sementara, kemudian mengambil database yang dibutuhkan menggunakan mariadb-dump.

Melakukan partial backup untuk database yang ingin dipulihkan.

Metode yang dijelaskan di sini telah diuji menggunakan InnoDB. Jika database memiliki stored procedure atau trigger, keduanya perlu dihapus dan dibuat ulang.
### Masalah yang Diatasi

Metode ini membantu mengatasi beberapa masalah, seperti:

Tabel belum terdaftar di InnoDB sehingga tidak dapat diakses jika file datanya hanya dipindahkan.

Tabel yang memiliki foreign key perlu dibuat tanpa foreign key terlebih dahulu agar proses DISCARD TABLESPACE tidak mengalami error.

Single Node

Berikut langkah-langkah untuk memulihkan satu database dari full backup pada satu server.

1. Membuat Backup Struktur Tabel

Pertama, ambil struktur database tanpa datanya menggunakan opsi --no-data. Sebaiknya proses ini dijadwalkan secara rutin, misalnya setiap hari atau setiap enam jam, menggunakan cronjob.

mariadb-dump -u root -p --all-databases --no-data > nodata.sql

2. Memilih Struktur Database yang Dibutuhkan

Gunakan sed untuk mengambil struktur database yang ingin dipulihkan. Setelah itu, periksa kembali hasilnya menggunakan editor teks seperti vim.

sed -n '/Current Database: `DATABASENAME`/, /Current Database:/p' nodata.sql > trimednodata.sql
vim trimednodata.sql

Pastikan file hanya berisi struktur database yang dibutuhkan.

3. Menyiapkan Backup

Jika menggunakan incremental backup, siapkan terlebih dahulu seluruh rangkaian backup tersebut. Setelah itu, jalankan --prepare dengan opsi --export pada folder full backup.

Opsi --export digunakan untuk membuat file berekstensi .cfg yang diperlukan InnoDB saat mengimpor tablespace.

mariadb-backup --prepare --export --target-dir=/media/backups/fullbackupfolder

4. Mengimpor Struktur Tabel

Masukkan struktur tabel ke database. Jika database belum tersedia, buat database tersebut terlebih dahulu.

mysql -u root -p schema_name < nodata.sql

Setelah struktur tabel dimasukkan, tabel sudah terdaftar di InnoDB.

5. Membuat Perintah untuk Mengelola Tablespace dan Foreign Key

Gunakan database information_schema untuk membuat perintah SQL yang nantinya digunakan untuk:

Menghapus foreign key.

Menghapus tablespace.

Mengimpor kembali tablespace.

Membuat ulang foreign key.

Nama database pada bagian WHERE harus disesuaikan dengan database yang ingin dipulihkan.

Jika ingin menyimpan hasil query langsung ke file di sistem operasi, tambahkan bagian berikut setelah SELECT dan sebelum FROM:

INTO OUTFILE '/tmp/filename.SQL'
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'

Berikut query yang diperlukan:

Membuat perintah DISCARD TABLESPACE:

USE information_schema;

SELECT concat("ALTER TABLE ",table_name," DISCARD TABLESPACE;") AS discard_tablespace
FROM information_schema.tables
WHERE TABLE_SCHEMA="DATABASENAME";

Membuat perintah IMPORT TABLESPACE:

SELECT concat("ALTER TABLE ",table_name," IMPORT TABLESPACE;") AS import_tablespace
FROM information_schema.tables
WHERE TABLE_SCHEMA="DATABASENAME";

Membuat perintah untuk menghapus foreign key:

SELECT
CONCAT ("ALTER TABLE ", rc.CONSTRAINT_SCHEMA, ".",rc.TABLE_NAME,
" DROP FOREIGN KEY ", rc.CONSTRAINT_NAME,";") AS drop_keys
FROM REFERENTIAL_CONSTRAINTS AS rc
WHERE CONSTRAINT_SCHEMA = 'DATABASENAME';

Membuat perintah untuk menambahkan kembali foreign key:

SELECT
CONCAT ("ALTER TABLE ",
KCU.CONSTRAINT_SCHEMA, ".",
KCU.TABLE_NAME,
" ADD CONSTRAINT ",
KCU.CONSTRAINT_NAME,
" FOREIGN KEY ",
"(`",KCU.COLUMN_NAME,"`)",
" REFERENCES `",REFERENCED_TABLE_NAME,"`",
" (`",REFERENCED_COLUMN_NAME,"`)",
" ON UPDATE ",
(SELECT UPDATE_RULE
 FROM REFERENTIAL_CONSTRAINTS
 WHERE CONSTRAINT_NAME = KCU.CONSTRAINT_NAME
 AND CONSTRAINT_SCHEMA = KCU.CONSTRAINT_SCHEMA),
" ON DELETE ",
(SELECT DELETE_RULE
 FROM REFERENTIAL_CONSTRAINTS
 WHERE CONSTRAINT_NAME = KCU.CONSTRAINT_NAME
 AND CONSTRAINT_SCHEMA = KCU.CONSTRAINT_SCHEMA),
";") AS add_keys
FROM KEY_COLUMN_USAGE AS KCU
WHERE KCU.CONSTRAINT_SCHEMA = 'DATABASENAME'
AND KCU.POSITION_IN_UNIQUE_CONSTRAINT >= 0
AND KCU.CONSTRAINT_NAME NOT LIKE 'PRIMARY';

Simpan hasil query tersebut ke file atau salin melalui aplikasi database.

6. Menghapus Foreign Key

Jalankan perintah ALTER TABLE ... DROP FOREIGN KEY yang sudah dibuat sebelumnya.

Contoh:

ALTER TABLE schemaname.tablename DROP FOREIGN KEY key_name;

7. Menghapus Tablespace

Setelah foreign key dihapus, jalankan perintah DISCARD TABLESPACE untuk setiap tabel.

ALTER TABLE test DISCARD TABLESPACE;

8. Menyalin File Backup

Keluar dari database, lalu buka folder full backup. Salin semua file .cfg dan .ibd ke folder datadir MariaDB.

Contoh:

cp *.cfg /var/lib/mysql
cp *.ibd /var/lib/mysql

Sesuaikan lokasi /var/lib/mysql dengan lokasi datadir pada server.

9. Mengatur Kepemilikan File

Pastikan file yang sudah disalin dimiliki oleh pengguna sistem mysql, agar MariaDB dapat mengaksesnya.

sudo chown -R mysql:mysql /var/lib/mysql

10. Mengimpor Tablespace

Jalankan kembali perintah IMPORT TABLESPACE untuk setiap tabel.

ALTER TABLE test IMPORT TABLESPACE;

11. Membuat Kembali Foreign Key

Setelah tablespace berhasil diimpor, jalankan perintah untuk menambahkan kembali foreign key.

Contoh:

ALTER TABLE schemaname.tablename
ADD CONSTRAINT key_name
FOREIGN KEY (`column_name`)
REFERENCES `foreign_table` (`column_name`)
ON UPDATE NO ACTION
ON DELETE NO ACTION;

12. Memeriksa Hasil Restore

Pemulihan satu database telah selesai. Untuk memastikan data berhasil dipulihkan, lakukan pemeriksaan pada beberapa tabel.

USE DATABASE;
SELECT * FROM test LIMIT 10;

Replica Nodes

Jika menggunakan konfigurasi primary-replica, lakukan proses pemulihan pada node primary terlebih dahulu.

Setelah itu, replica dapat diperbarui dengan mengambil full dump menggunakan mariadb-dump atau membuat full backup baru menggunakan mariadb-backup.

Contoh membuat full dump beserta informasi posisi replikasi:

mariadb-dump -u user -p --single-transaction --master-data=2 > fullbackup.sql

Setelah file dipindahkan ke replica, gunakan perintah Linux less untuk melihat informasi CHANGE MASTER di dalam file tersebut.

Urutan proses pada replica:

Hentikan proses replica.

Pulihkan data.

Jalankan perintah CHANGE MASTER sesuai informasi backup.

Jalankan kembali proses replica.

Jika menggunakan mariadb-backup, backup replica dapat dibuat dengan perintah berikut:

mariadb-backup --backup \
   --slave-info --safe-slave-backup \
   --target-dir=/var/mariadb/backup/ \
   --user=mariadb-backup --password=mypassword

Untuk langkah pemulihan replica secara lengkap, ikuti panduan Setting up a Replica with mariadb-backup.

Galera Cluster

Pada Galera Cluster, beberapa perintah tidak direplikasi secara otomatis ke node lain. Salah satunya adalah perintah DISCARD TABLESPACE dan IMPORT TABLESPACE.

Karena itu, beberapa langkah harus dijalankan pada seluruh node.

1. Menghapus Foreign Key

Jalankan perintah penghapusan foreign key hanya pada satu node, karena perubahan ini akan direplikasi ke node lainnya.

ALTER TABLE schemaname.tablename DROP FOREIGN KEY key_name;

2. Menghapus Tablespace

Jalankan perintah DISCARD TABLESPACE pada setiap node, karena perintah ini tidak direplikasi oleh Galera.

ALTER TABLE test DISCARD TABLESPACE;

3. Menyalin File Backup ke Setiap Node

Salin file .cfg dan .ibd dari full backup ke folder datadir pada setiap server.

Backup yang sama dapat digunakan untuk seluruh node.

cp *.cfg /var/lib/mysql
cp *.ibd /var/lib/mysql

4. Mengatur Kepemilikan File

Pastikan file dimiliki oleh pengguna sistem mysql pada setiap node.

sudo chown -R mysql:mysql /var/lib/mysql

5. Mengimpor Tablespace

Jalankan perintah IMPORT TABLESPACE pada setiap node.

ALTER TABLE test IMPORT TABLESPACE;

6. Membuat Kembali Foreign Key

Jalankan perintah untuk menambahkan kembali foreign key hanya pada satu node, karena perubahan ini akan direplikasi ke node lainnya.

ALTER TABLE schemaname.tablename
ADD CONSTRAINT key_name
FOREIGN KEY (`column_name`)
REFERENCES `foreign_table` (`column_name`)
ON UPDATE NO ACTION
ON DELETE NO ACTION;

### Technical Summary
Pemulihan satu database dari full backup dilakukan dengan menyiapkan struktur tabel, menyiapkan backup menggunakan --prepare --export, menghapus foreign key dan tablespace, lalu menyalin file .cfg dan .ibd ke datadir.

Setelah file disalin dan kepemilikannya diatur, tablespace diimpor kembali dan foreign key dibuat ulang.

Prosedur berbeda untuk setiap lingkungan:

Single Node: Seluruh proses dilakukan pada satu server.

Replica Nodes: Data pada replica perlu dipulihkan dan informasi replikasi diperbarui.

Galera Cluster: Perintah tertentu harus dijalankan pada semua node karena tidak direplikasi secara otomatis.

### Compatibility
Metode ini telah diuji menggunakan InnoDB.

Proses impor menggunakan file .cfg dan .ibd dari backup.

Stored procedure dan trigger perlu dihapus dan dibuat ulang jika terdapat pada database yang dipulihkan.

Pada Galera Cluster, DISCARD TABLESPACE dan IMPORT TABLESPACE harus dijalankan pada setiap node.

### Reference
Restoring Individual Databases From a Full Backup (mariadb-backup)

Setting up a Replica with mariadb-backup

Files Created by mariadb-backup

### Restoring Individual Tables and Partitions (mariadb-backup)
Saat menggunakan `mariadb-backup`, kita tidak harus memulihkan semua tabel atau partisi yang ada di dalam backup. Kita bisa memilih tabel atau partisi tertentu saja, termasuk dari full backup, selama tabel atau partisi tersebut menggunakan **InnoDB file-per-table tablespace**.

Panduan ini menjelaskan cara memulihkan tabel dan partisi tertentu tanpa harus mengembalikan seluruh database.

Untuk informasi lebih lanjut:
- [Daftar opsi mariadb-backup](https://mariadb.com/docs/server/server-usage/backup-and-restore/mariadb-backup/mariadb-backup-options)
- [Penjelasan mariadb-backup](https://mariadb.com/docs/server/server-usage/backup-and-restore/mariadb-backup/mariadb-backup-overview)

### Preparing the Backup

Sebelum backup dapat dipulihkan, data di dalamnya harus disiapkan terlebih dahulu agar konsisten. Proses ini dilakukan menggunakan opsi `--prepare`.

Pemulihan tabel dan partisi tertentu menggunakan fitur *transportable tablespaces* milik InnoDB. Saat mengimpor tablespace, InnoDB membutuhkan file berekstensi `.cfg`.

Agar `mariadb-backup` membuat file tersebut, tambahkan opsi `--export` saat proses prepare.

Contoh:

```bash
mariadb-backup --prepare --export \
   --target-dir=/var/mariadb/backup/ \
   --user=mariadb-backup --password=mypassword
```

Jika proses selesai tanpa error, backup siap digunakan untuk pemulihan.

### catatan 

Pada versi MariaDB yang lebih lama, `mariadb-backup` belum mendukung opsi `--export`. Akibatnya, file `.cfg` tidak dapat dibuat saat proses `--prepare`.

Namun, dalam banyak kasus, InnoDB masih dapat mengimpor tablespace tanpa file `.cfg`. Jadi, pemulihan tabel atau partisi tertentu mungkin tetap bisa dilakukan hanya dengan file `.ibd`.

Jika menggunakan full backup dan membutuhkan file `.cfg`, lakukan langkah berikut:

1. Siapkan backup seperti biasa tanpa opsi `--export`.
2. Pulihkan backup secara penuh.
3. Jalankan MariaDB Server.
4. Gunakan fitur bawaan server untuk menyalin *transportable tablespaces*.

Informasi lebih lanjut dapat dilihat pada [MDEV-13466](https://jira.mariadb.org/browse/MDEV-13466).

### Restoring the Backup

Proses pemulihan tabel atau partisi tertentu berbeda dengan pemulihan full backup.

Kita tidak menggunakan opsi `--copy-back` atau `--move-back`. Sebagai gantinya, setiap file tablespace InnoDB harus diimpor secara manual ke server tujuan.

Cara pemulihannya bergantung pada apakah tabel menggunakan partisi atau tidak.

#### Restoring Individual Non-Partitioned Tables
Untuk memulihkan tabel yang tidak menggunakan partisi:

1. Cari file `.ibd` dan `.cfg` milik tabel tersebut di dalam folder backup.
2. Impor kedua file menggunakan prosedur **Importing Transportable Tablespaces for Non-partitioned Tables**.

#### Restoring Individual Partitions and Partitioned Tables
Untuk memulihkan tabel yang menggunakan partisi atau hanya partisi tertentu:

1. Cari file `.ibd` dan `.cfg` milik partisi yang ingin dipulihkan di dalam folder backup.
2. Impor file tersebut menggunakan prosedur [Importing Transportable Tablespaces for Partitioned Tables](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-tablespaces/innodb-file-per-table-tablespaces#importing-transportable-tablespaces-for-partitioned-tables).

### Technical Summary
Pemulihan tabel dan partisi tertentu menggunakan fitur *transportable tablespaces* dari InnoDB.

Prosesnya meliputi:

- Menyiapkan backup menggunakan opsi `--prepare`.
- Menambahkan opsi `--export` agar file `.cfg` dibuat.
- Mencari file `.ibd` dan `.cfg` dari tabel atau partisi yang ingin dipulihkan.
- Mengimpor tablespace secara manual ke server tujuan.

### Compatibility
- Metode ini berlaku untuk tabel atau partisi yang menggunakan InnoDB file-per-table tablespace.
- File `.cfg` diperlukan dalam proses impor tablespace, tetapi pada banyak kasus impor masih dapat dilakukan tanpa file tersebut.
- Versi MariaDB yang lebih lama belum mendukung opsi `--export` saat proses `--prepare`.

### Reference
- [Restoring Individual Tables and Partitions (mariadb-backup)](https://mariadb.com/docs/server/server-usage/backup-and-restore/mariadb-backup/restoring-individual-tables-and-partitions)
- [InnoDB File-Per-Table Tablespaces](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-tablespaces/innodb-file-per-table-tablespaces)
- [MDEV-13466](https://jira.mariadb.org/browse/MDEV-13466)

### Setting up a Replica (mariadb-backup)
### Definisi
menjelaskan cara menyiapkan server replica menggunakan backup dari server primary dengan bantuan mariadb-backup.

Istilah master dan slave sebelumnya digunakan dalam sistem replikasi. MariaDB mulai memperkenalkan istilah pengganti, yaitu primary dan replica. Namun, istilah lama masih digunakan untuk menjaga kompatibilitas dengan versi sebelumnya.

mariadb-backup sebelumnya dikenal dengan nama mariabackup.

Jika menggunakan MariaDB Galera Cluster, terdapat panduan khusus untuk mengatur replikasi antara Galera Cluster dan MariaDB Server atau antara dua Galera Cluster.

### Back up the Database and Prepare It

Langkah pertama adalah membuat full backup baru dari salah satu server dalam sistem replikasi, kemudian menyiapkannya menggunakan opsi --prepare.

Jika sumber backup berasal dari server primary, tidak diperlukan opsi tambahan.

Contoh:

mariadb-backup --backup \
   --target-dir=/var/mariadb/backup/ \
   --user=mariadb-backup --password=mypassword

Namun, jika sumber backup berasal dari server replica, gunakan opsi --slave-info dan jika diperlukan tambahkan --safe-slave-backup.

mariadb-backup --backup \
   --slave-info --safe-slave-backup \
   --target-dir=/var/mariadb/backup/ \
   --user=mariadb-backup --password=mypassword

Setelah backup selesai, siapkan backup menggunakan perintah berikut:

mariadb-backup --prepare \
   --target-dir=/var/mariadb/backup/

Copy the Backup to the New Replica

Setelah backup selesai disiapkan, salin folder backup ke server replica baru.

### Contoh menggunakan rsync:

rsync -avP /var/mariadb/backup dbserver2:/var/mariadb/backup

Perintah tersebut menyalin folder backup ke server dbserver2.

Restore the Backup on the New Replica

Folder datadir pada replica baru harus dalam keadaan kosong.

Jika sedang membangun ulang replica yang sudah ada, hapus terlebih dahulu file data lama. Hal ini karena mariadb-backup --copy-back tidak dapat dijalankan jika folder datadir masih berisi file.

### Pulihkan backup ke folder data menggunakan perintah:

mariadb-backup --copy-back \
   --target-dir=/var/mariadb/backup/

Jika diperlukan, sesuaikan kepemilikan file agar dapat diakses oleh pengguna sistem MariaDB.

chown -R mysql:mysql /var/lib/mysql/

Create a Replication User on the Primary

Sebelum replica mulai menerima perubahan data, buat akun khusus pada server primary yang akan digunakan replica untuk terhubung.

Berikan hak akses REPLICATION SLAVE kepada akun tersebut.

Contoh:

CREATE USER 'repl'@'dbserver2' IDENTIFIED BY 'password';

GRANT REPLICATION SLAVE ON *.* TO 'repl'@'dbserver2';

Keterangan:

repl: Nama akun untuk replikasi.

dbserver2: Host tempat replica berjalan.

password: Kata sandi akun.

REPLICATION SLAVE: Hak akses yang diperlukan untuk menjalankan replikasi.

### Configure the New Replica

Sebelum menjalankan MariaDB Server pada replica baru, lakukan konfigurasi terlebih dahulu.

Hal yang perlu diperhatikan:

Pastikan nilai server_id berbeda dari server lain dalam sistem replikasi.

Periksa pengaturan replikasi lainnya.

Sesuaikan variabel sistem GTID jika digunakan dalam lingkungan tersebut.

Setelah konfigurasi selesai, jalankan MariaDB Server pada replica baru.

### Start Replication on the New Replica

Langkah berikutnya adalah mengambil informasi posisi replikasi dari folder backup awal.

### Lokasi informasi tersebut bergantung pada asal backup:

Jika backup berasal dari primary, informasi tersedia dalam file xtrabackup_binlog_info.

Jika backup berasal dari replica dan menggunakan opsi --slave-info, informasi tersedia dalam file xtrabackup_slave_info.

### mariadb-backup menyimpan informasi replikasi dalam dua bentuk:

GTID coordinates: Posisi replikasi menggunakan GTID.

Binary log file and position: Nama file binary log dan posisi terakhirnya.

### Contoh informasi replikasi:

mariadb-bin.000096 568 0-1-2

Informasi tersebut digunakan untuk mengatur koneksi primary melalui CHANGE MASTER TO, kemudian memulai replikasi menggunakan START SLAVE.

Menggunakan GTID

Jika menggunakan GTID, atur terlebih dahulu nilai gtid_slave_pos berdasarkan informasi GTID dari file xtrabackup_binlog_info atau xtrabackup_slave_info.

Contoh melihat informasi backup:

cat xtrabackup_binlog_info

Contoh hasil:

mariadb-bin.000096 568 0-1-2

Atur posisi GTID dan konfigurasi koneksi ke primary menggunakan perintah berikut:

SET GLOBAL gtid_slave_pos = "0-1-2";

CHANGE MASTER TO
   MASTER_HOST="dbserver1",
   MASTER_PORT=3306,
   MASTER_USER="repl",
   MASTER_PASSWORD="password",
   MASTER_USE_GTID=slave_pos;

START SLAVE;

Keterangan:

gtid_slave_pos: Menentukan posisi GTID replica.

MASTER_HOST: Alamat server primary.

MASTER_PORT: Port koneksi primary.

MASTER_USER: Akun replikasi.

MASTER_PASSWORD: Kata sandi akun replikasi.

MASTER_USE_GTID=slave_pos: Menggunakan posisi GTID yang telah ditentukan.

Menggunakan Binary Log File dan Position

Selain GTID, replikasi juga dapat diatur menggunakan nama file binary log dan posisi.

Masukkan informasi file dan posisi dari xtrabackup_binlog_info atau xtrabackup_slave_info ke dalam perintah CHANGE MASTER TO.

Contoh:

CHANGE MASTER TO
   MASTER_HOST="dbserver1",
   MASTER_PORT=3306,
   MASTER_USER="repl",
   MASTER_PASSWORD="password",
   MASTER_LOG_FILE='mariadb-bin.000096',
   MASTER_LOG_POS=568;

START SLAVE;

Keterangan:

MASTER_LOG_FILE: Nama file binary log yang digunakan.

MASTER_LOG_POS: Posisi awal pembacaan binary log.

START SLAVE: Memulai proses replikasi.

Check the Status of the New Replica

Setelah konfigurasi selesai, periksa status replica untuk memastikan proses replikasi berjalan.

Gunakan perintah:

SHOW SLAVE STATUS\G

Perintah tersebut menampilkan informasi mengenai koneksi replica dengan primary dan status proses replikasi.

### Technical Summary
Menyiapkan replica menggunakan mariadb-backup dilakukan melalui beberapa tahap:

Membuat dan menyiapkan full backup dari primary atau replica.

Menyalin backup ke server replica baru.

Memulihkan backup ke folder datadir.

Membuat akun replikasi pada primary.

Mengatur konfigurasi replica, termasuk server_id.

Mengatur posisi replikasi menggunakan GTID atau binary log.

Memulai dan memeriksa status replikasi.

### Compatibility
Backup dapat berasal dari server primary maupun replica.

Jika backup berasal dari replica, gunakan --slave-info agar informasi posisi replikasi ikut disimpan.

Penggunaan GTID bergantung pada konfigurasi replikasi yang diterapkan.

Istilah MASTER dan SLAVE masih digunakan dalam perintah SQL MariaDB untuk menjaga kompatibilitas.

### Reference
Setting up a Replica (mariadb-backup)

MariaDB Backup Options

MariaDB Backup Overview

### Mengelola Tabel di MariaDB Server
### Definisi
membahas cara mengelola tabel di MariaDB Server, mulai dari membuat, mengubah, sampai menghapus tabel. Selain itu, materi ini juga membahas jenis-jenis data dan storage engine yang bisa digunakan agar database tersusun dengan baik.

Copying Tables Between Databases and Servers

Bagian ini menjelaskan beberapa cara untuk menyalin tabel dari satu database atau server MariaDB ke database atau server lainnya. Cara yang digunakan antara lain FLUSH TABLES FOR EXPORT dan mysqldump.

### ALTER TABLE
ALTER TABLE digunakan untuk mengubah struktur tabel yang sudah dibuat. Misalnya, menambahkan, mengubah, atau menghapus kolom, mengatur indeks, mengubah constraints, dan menyesuaikan properti tabel lainnya.

### CREATE TABLE
CREATE TABLE digunakan untuk membuat tabel baru di MariaDB. Saat membuat tabel, kita bisa menentukan kolom, tipe data, constraints, indeks, dan storage engine yang ingin digunakan.

### DROP TABLE
DROP TABLE digunakan untuk menghapus tabel dari database. Perintah ini memiliki beberapa pilihan, seperti IF EXISTS, TEMPORARY, WAIT/NOWAIT, serta RESTRICT dan CASCADE untuk mengatur proses penghapusan tabel.

### Data Types
Data types adalah jenis data yang menentukan nilai apa saja yang bisa disimpan dalam sebuah kolom. MariaDB menyediakan beberapa jenis tipe data, yaitu:

Numeric: untuk menyimpan angka.

String: untuk menyimpan teks atau karakter.

Date and Time: untuk menyimpan tanggal dan waktu.

Spatial: untuk menyimpan data yang berkaitan dengan lokasi atau bentuk geografis.

JSON: untuk menyimpan data dalam format JSON.

### Storage Engines
Storage engine adalah bagian dari MariaDB yang mengatur bagaimana data disimpan dan dikelola. MariaDB menyediakan beberapa storage engine, seperti InnoDB, Aria, MyISAM, dan lainnya. Setiap storage engine memiliki fitur dan kegunaan yang berbeda, sehingga penggunaannya bisa disesuaikan dengan kebutuhan database.

### Quickstart Guides
Tutorial praktis tentang pengelolaan tabel sekarang tersedia di bagian Quickstart Guides, yang mencakup:

Altering Tables: panduan untuk mengubah struktur tabel.

Getting Started with Indexes: panduan dasar untuk mulai menggunakan indeks.

Creating & Using Views: panduan untuk membuat dan menggunakan views.

### Copying Tables Between Databases and Servers
menjelaskan beberapa cara untuk menyalin tabel antar database atau server MariaDB, salah satunya menggunakan FLUSH TABLES FOR EXPORT dan mysqldump.

MariaDB memudahkan proses penyalinan tabel dari satu database atau server ke tempat lain. Cara ini bisa digunakan pada tabel yang memakai storage engine Archive, Aria, CSV, InnoDB, MyISAM, MERGE, dan XtraDB.
### Cara Menyalin Tabel

Langkah umum untuk menyalin tabel adalah:

FLUSH TABLES db_name.table_name FOR EXPORT;

# Salin file-file yang berhubungan dengan tabel

UNLOCK TABLES;

File tabel biasanya berada di dalam folder datadir/nama_database. Untuk mengetahui lokasi datadir, jalankan perintah:

SELECT @@datadir;

Saat menyalin tabel, semua file yang memiliki nama tabel dan ekstensi berbeda harus ikut disalin. Contohnya, tabel Aria bernama foo memiliki file foo.frm, foo.MAI, foo.MAD, dan mungkin foo.TRG jika tabel tersebut menggunakan trigger.

Jika tabel akan dibagikan kepada pengguna yang hanya membutuhkan akses baca (read-only) dan ukuran penyimpanannya ingin diperkecil, disarankan menggunakan engine Aria atau MyISAM. Kedua engine tersebut dapat mengompres tabel menggunakan aria_pack atau myisampack.

MyISAM lebih mudah dipindahkan antarserver karena tidak bergantung pada kesamaan pengaturan server. Sementara itu, Aria dan InnoDB membutuhkan ukuran blok (block size) yang sama pada kedua server.
### Copying Tables When the MariaDB Server is Down

Beberapa storage engine dapat menyalin tabel tanpa menggunakan FLUSH TABLES ... FOR EXPORT, asalkan server sumber dalam keadaan mati dan server tujuan tidak sedang mengakses file selama proses penyalinan.

Engine yang mendukung cara ini antara lain:

Archive: mendukung penyalinan saat server sumber mati.

Aria: membutuhkan proses shutdown yang benar. Tabel akan diperbaiki secara otomatis di server tujuan jika aria_chk --zerofill belum dijalankan. Jika perintah tersebut sudah dijalankan, tabel bisa langsung digunakan tanpa menunggu proses perbaikan.

CSV: mendukung penyalinan saat server sumber mati.

MyISAM: mendukung penyalinan saat server sumber mati.

MERGE: file .MRG bisa disalin meskipun server masih berjalan karena isinya hanya berupa daftar tabel yang tergabung dalam tabel MERGE.
### Copying Tables Live From a Running MariaDB Server

Untuk engine Archive, Aria, CSV, MyISAM, dan MERGE, tabel juga bisa disalin saat server masih berjalan dengan syarat:

Jalankan FLUSH TABLES atau FLUSH TABLE nama_tabel terlebih dahulu untuk tabel yang ingin disalin.

Pastikan server tidak sedang mengakses tabel selama proses penyalinan.

Keuntungan menggunakan FLUSH TABLES nama_tabel FOR EXPORT adalah tabel akan dikunci untuk proses baca sampai perintah UNLOCK TABLES dijalankan.

Perhatian: Menyalin tabel secara langsung saat server berjalan memiliki risiko kerusakan data jika prosesnya tidak dilakukan dengan benar. Tabel asli tetap aman, tetapi salinan tabel bisa mengalami kerusakan.
### An Efficient Way to Give Someone Else Access to a Read Only Table

Jika ingin membagikan data tabel kepada pengguna lain agar bisa digunakan di server MariaDB mereka dengan akses baca saja, tabel bisa disiapkan dan dikompres terlebih dahulu.

Pertama, buat tabel tanpa indeks agar proses pengisian data lebih cepat. Pada contoh ini digunakan TRANSACTIONAL=0 dan ROW_FORMAT=DYNAMIC agar tabel Aria menggunakan format baris sekecil mungkin.

Setelah file tabel disalin, kompres tabel dan buat indeksnya kembali. Untuk mempercepat proses pembuatan indeks, gunakan ukuran sort buffer yang besar.

aria_pack /tmp/new_table
aria_chk -rq --ignore-control-file --sort_buffer_size=1G /tmp/new_table

Perintah aria_pack digunakan untuk mengompres tabel, sedangkan aria_chk digunakan untuk memeriksa dan memperbaiki tabel sekaligus membangun kembali indeksnya.

Proses untuk tabel MyISAM hampir sama, tetapi perintah myisamchk tidak memiliki opsi --ignore-control-file.
### Copying InnoDB's Transportable Tablespaces

InnoDB memiliki fitur transportable tablespaces pada tabel yang menggunakan file-per-table. Artinya, file tablespace dari satu server MariaDB bisa dipindahkan dan digunakan di server lainnya.

Untuk informasi lebih lanjut, lihat panduan Copying Transportable Tablespaces.
### Importing Tables

Sebagian besar tabel yang menggunakan storage engine selain InnoDB bisa langsung digunakan setelah file-nya disalin ke folder datadir server tujuan.

Namun, hal ini berbeda dengan tabel InnoDB. Tabel InnoDB harus diimpor terlebih dahulu menggunakan perintah:

ALTER TABLE nama_tabel IMPORT TABLESPACE;

### ALTER TABLE
### Definisi
ALTER TABLE adalah perintah MariaDB yang digunakan untuk mengubah struktur tabel yang sudah ada. Perubahan yang bisa dilakukan antara lain menambah atau menghapus kolom, membuat atau menghapus indeks, mengubah tipe data kolom, mengganti nama kolom, hingga mengubah nama tabel.
### Syntax

Berikut bentuk umum penggunaan ALTER TABLE:

ALTER [ONLINE] [IGNORE] TABLE [IF EXISTS] nama_tabel
    [WAIT n | NOWAIT]
    alter_specification [, alter_specification] ...;

### Beberapa pilihan yang bisa digunakan dalam alter_specification antara lain:
ADD COLUMN: menambahkan kolom baru.

DROP COLUMN: menghapus kolom.

MODIFY COLUMN: mengubah tipe data atau atribut kolom.

CHANGE COLUMN: mengubah nama sekaligus definisi kolom.

ADD INDEX: menambahkan indeks.

DROP INDEX: menghapus indeks.

ADD PRIMARY KEY: menambahkan primary key.

DROP PRIMARY KEY: menghapus primary key.

ADD FOREIGN KEY: menambahkan foreign key.

DROP FOREIGN KEY: menghapus foreign key.

RENAME TO: mengganti nama tabel.

RENAME COLUMN: mengganti nama kolom.

CONVERT TO CHARACTER SET: mengubah character set tabel.

ADD PARTITION dan DROP PARTITION: menambah atau menghapus partisi.
Perintah ALTER TABLE juga menyediakan pilihan untuk mengatur storage engine, constraints, tablespace, serta proses perubahan tabel.
### Description

ALTER TABLE memungkinkan kita mengubah struktur tabel tanpa harus membuat tabel baru dari awal. Kita bisa menambah atau menghapus kolom, membuat atau menghapus indeks, mengubah tipe data, serta mengganti nama kolom maupun tabel.

Jika tabel sedang digunakan oleh koneksi lain, MariaDB akan menunggu sampai metadata lock dilepaskan sebelum menjalankan perintah tersebut. Hal ini juga berlaku untuk tabel yang tidak menggunakan transaksi (non-transactional tables).

Saat menambahkan UNIQUE index pada kolom yang memiliki nilai duplikat, MariaDB akan menghasilkan error dan menghentikan proses. Kita bisa menggunakan opsi IGNORE untuk mengabaikan nilai duplikat saat membuat indeks. Namun, cara ini tidak memberikan kendali atas data mana yang akan dipertahankan atau dihapus.

ALTER TABLE juga bisa digunakan untuk mengganti nama tabel.

### Privileges

Untuk menjalankan ALTER TABLE, pengguna umumnya membutuhkan hak akses ALTER pada tabel atau database.

Jika ingin mengganti nama tabel, pengguna juga membutuhkan hak akses DROP, CREATE, dan INSERT pada tabel atau database tersebut.

### Online DDL
Online DDL memungkinkan perubahan struktur tabel dilakukan dengan gangguan yang lebih sedikit terhadap aktivitas database.

MariaDB menyediakan opsi ALGORITHM dan LOCK untuk mengatur bagaimana perubahan dilakukan dan seberapa besar akses pengguna lain dibatasi selama proses berlangsung.

Lihat panduan InnoDB Online DDL Overview untuk informasi lebih lanjut mengenai Online DDL pada InnoDB.

### ALTER ONLINE TABLE
ALTER ONLINE TABLE digunakan untuk mengubah tabel dengan tetap mengizinkan aktivitas DML secara bersamaan. Perintah ini juga bisa digunakan pada tabel yang memiliki partisi.

Perintah tersebut setara dengan:

ALTER TABLE nama_tabel LOCK = NONE;

### WAIT/NOWAIT
WAIT dan NOWAIT digunakan untuk mengatur waktu tunggu saat perintah membutuhkan lock.

WAIT n: menunggu hingga batas waktu yang ditentukan.

NOWAIT: tidak menunggu jika lock belum tersedia.

### IF EXISTS dan IF NOT EXISTS

Kedua pilihan ini digunakan agar perintah tidak menghasilkan error ketika objek yang ingin diubah ternyata sudah ada atau belum ada.

Contohnya, pilihan ini dapat digunakan pada perintah:

ADD COLUMN IF NOT EXISTS

ADD INDEX IF NOT EXISTS

ADD FOREIGN KEY IF NOT EXISTS

ADD PARTITION IF NOT EXISTS

DROP COLUMN IF EXISTS

DROP INDEX IF EXISTS

DROP FOREIGN KEY IF EXISTS

DROP PARTITION IF EXISTS

CHANGE COLUMN IF EXISTS

MODIFY COLUMN IF EXISTS

Jika kondisi tersebut terpenuhi, MariaDB tidak akan menghentikan perintah karena error. Sebagai gantinya, MariaDB akan memberikan peringatan (warning) dan melanjutkan ke perintah berikutnya.

Jika IF EXISTS digunakan setelah ALTER TABLE, perintah juga tidak akan menghasilkan error apabila tabel yang disebutkan tidak ditemukan.

Contoh:

CREATE TABLE t (i INT);

ALTER TABLE IF EXISTS t
RENAME COLUMN IF EXISTS i TO k;

### Column Definitions
Definisi kolom pada ALTER TABLE menggunakan aturan yang sama seperti pada perintah CREATE TABLE. Di dalamnya terdapat pengaturan nama kolom, tipe data, nilai default, dan atribut lainnya.

### Index Definitions
Definisi indeks pada ALTER TABLE juga mengikuti aturan yang sama seperti pada CREATE TABLE.

Selain menggunakan ALTER TABLE, indeks juga bisa ditambahkan atau dihapus menggunakan perintah CREATE INDEX dan DROP INDEX.
### Character Sets and Collations
Character set dan collation dapat diubah menggunakan beberapa pilihan berikut:

CONVERT TO CHARACTER SET charset_name
[COLLATE collation_name];

DEFAULT CHARACTER SET = charset_name;

DEFAULT COLLATE = collation_name;

Character set menentukan kumpulan karakter yang digunakan untuk menyimpan teks, sedangkan collation mengatur cara teks dibandingkan dan diurutkan.

### Alter Specifications
Bagian ini menjelaskan berbagai perubahan yang bisa dilakukan menggunakan ALTER TABLE.
### Table Options

Pilihan untuk mengubah pengaturan tabel mengikuti aturan yang sama seperti pada bagian CREATE TABLE: Table Options.
### ADD COLUMN
Digunakan untuk menambahkan kolom baru ke dalam tabel. Kita juga bisa menambahkan beberapa kolom sekaligus.

Contoh:

ALTER TABLE nama_tabel
ADD COLUMN alamat VARCHAR(100);

Pilihan FIRST digunakan untuk menempatkan kolom di posisi pertama, sedangkan AFTER nama_kolom digunakan untuk menempatkannya setelah kolom tertentu.

Urutan kolom biasanya tidak terlalu berpengaruh terhadap penggunaan tabel.
### DROP COLUMN
Digunakan untuk menghapus kolom dari tabel.

Contoh:

ALTER TABLE nama_tabel
DROP COLUMN alamat;

Jika kolom tersebut merupakan bagian dari indeks, kolom juga akan dihapus dari indeks terkait. Indeks akan ikut dihapus jika semua kolom yang membentuk indeks tersebut sudah dihapus.

Namun, kolom yang menjadi bagian dari UNIQUE constraint dengan beberapa kolom tidak bisa langsung dihapus jika penghapusan tersebut mengubah aturan keunikannya. Kita perlu menghapus dan membuat ulang constraint yang sesuai.

MariaDB juga mendukung penghapusan kolom secara langsung (instant DROP COLUMN) pada kondisi tertentu.

Pilihan CASCADE dan RESTRICT tersedia untuk memudahkan kompatibilitas dengan database lain, tetapi di MariaDB keduanya tidak memberikan pengaruh.
### MODIFY COLUMN
Digunakan untuk mengubah tipe data atau atribut suatu kolom tanpa mengganti namanya. Posisi kolom tetap sama dan indeks yang berkaitan dengan kolom tersebut akan dipertahankan.

Saat mengubah kolom, seluruh atribut yang ingin tetap digunakan harus ditulis kembali.

Contoh:

CREATE TABLE t1 (
    a INT UNSIGNED AUTO_INCREMENT,
    PRIMARY KEY (a)
);

ALTER TABLE t1
MODIFY a BIGINT UNSIGNED AUTO_INCREMENT;

Pada contoh tersebut, tipe data kolom a diubah dari INT menjadi BIGINT.

CHANGE COLUMN

Digunakan untuk mengubah nama sekaligus definisi kolom. Posisi kolom dan indeks yang berkaitan tetap dipertahankan.

Contoh:

ALTER TABLE t1
CHANGE a b BIGINT UNSIGNED AUTO_INCREMENT;

Perintah tersebut mengubah nama kolom a menjadi b sekaligus mengubah tipe datanya.

ALTER COLUMN

Digunakan untuk mengubah pengaturan kolom, misalnya menetapkan atau menghapus nilai default.

Contoh:

ALTER TABLE t1
ALTER b SET DEFAULT 'hello';

Untuk menghapus nilai default, gunakan:

ALTER TABLE t1
ALTER b DROP DEFAULT;

RENAME INDEX/KEY

Digunakan untuk mengganti nama indeks yang sudah ada.

Contoh:

ALTER TABLE t1
RENAME INDEX i_old TO i_new;

RENAME COLUMN

Digunakan untuk mengganti nama kolom tanpa mengubah definisinya.

Contoh:

ALTER TABLE t1
RENAME COLUMN c_old TO c_new;

### ADD PRIMARY KEY
Digunakan untuk menambahkan primary key pada tabel. Primary key berfungsi sebagai identitas unik setiap baris data.

Nama indeks primary key selalu PRIMARY, meskipun kita memberikan nama lain saat membuatnya.

### DROP PRIMARY KEY
Digunakan untuk menghapus primary key dari tabel.

Sama seperti saat menambahkan primary key, nama indeksnya tetap menggunakan PRIMARY.

### ADD FOREIGN KEY
Digunakan untuk menambahkan foreign key yang menghubungkan kolom pada suatu tabel dengan kolom yang menjadi referensi di tabel lain.

Kolom yang dijadikan referensi harus memiliki indeks dan nilainya harus sesuai dengan nilai foreign key.

Pilihan ON DELETE dan ON UPDATE digunakan untuk menentukan tindakan ketika data pada tabel induk (parent table) dihapus atau diubah.
### Beberapa pilihan yang tersedia:
RESTRICT: mencegah penghapusan atau perubahan data yang masih digunakan sebagai referensi.

NO ACTION: memiliki fungsi yang sama dengan RESTRICT di MariaDB.

CASCADE: perubahan atau penghapusan pada tabel induk akan diterapkan juga pada tabel anak (child table).

SET NULL: kolom foreign key pada tabel anak akan diubah menjadi NULL.

SET DEFAULT: mengatur kolom foreign key pada tabel anak ke nilai default. Pilihan ini hanya didukung oleh storage engine PBXT yang sudah tidak dipelihara dan dinonaktifkan secara default.

Jika ON DELETE atau ON UPDATE tidak ditentukan, perilaku default-nya adalah RESTRICT.
### DROP FOREIGN KEY
Digunakan untuk menghapus foreign key dari tabel.

Contoh:

ALTER TABLE nama_tabel
DROP FOREIGN KEY fk_nama;

### ADD INDEX
Digunakan untuk menambahkan indeks biasa (plain index) pada satu atau beberapa kolom. Indeks ini tidak bersifat unik dan bukan primary key maupun foreign key.
### DROP INDEX
Digunakan untuk menghapus indeks biasa yang sudah ada pada tabel.
### ADD UNIQUE INDEX
Digunakan untuk menambahkan indeks yang memastikan nilai pada kolom tidak memiliki duplikat. Namun, nilai NULL tetap diperbolehkan.

Jika kita mencoba memasukkan nilai duplikat ke dalam kolom yang memiliki UNIQUE index, MariaDB akan menghasilkan error.
### DROP UNIQUE INDEX
Digunakan untuk menghapus UNIQUE index dari tabel.
### ADD FULLTEXT INDEX
Digunakan untuk menambahkan indeks FULLTEXT, yang membantu pencarian teks pada kolom tertentu.
### DROP FULLTEXT INDEX
Digunakan untuk menghapus indeks FULLTEXT dari tabel.
### ADD SPATIAL INDEX
Digunakan untuk menambahkan indeks SPATIAL yang berkaitan dengan data geografis atau bentuk ruang.
### DROP SPATIAL INDEX
Digunakan untuk menghapus indeks SPATIAL dari tabel.
### ENABLE/DISABLE KEYS
Digunakan untuk menonaktifkan atau mengaktifkan indeks tertentu pada tabel.
### DISABLE KEYS:
menonaktifkan indeks non-unik pada storage engine yang mendukungnya, seperti MyISAM dan Aria. Hal ini bisa mempercepat proses memasukkan data ke tabel kosong.
### ENABLE KEYS: 
mengaktifkan kembali indeks yang sebelumnya dinonaktifkan.
### RENAME TO
Digunakan untuk mengganti nama tabel.

Contoh:

ALTER TABLE nama_lama
RENAME TO nama_baru;

### ADD CONSTRAINT

Digunakan untuk menambahkan aturan (constraint) pada satu atau beberapa kolom. Constraint berfungsi memastikan data yang dimasukkan sesuai dengan ketentuan tertentu.

Contohnya, kita bisa menggunakan CHECK untuk memastikan jumlah debit dan kredit memiliki total nol.

ALTER TABLE account_ledger
ADD CONSTRAINT is_balanced
CHECK ((debit_amount + credit_amount) = 0);

Sebelum data dimasukkan atau diperbarui, MariaDB akan memeriksa constraint yang berlaku. Jika ada aturan yang tidak terpenuhi, perubahan data akan ditolak.

Nama constraint bersifat opsional. Jika tidak ditentukan, MariaDB akan membuatkan nama secara otomatis.

Untuk melihat daftar constraint pada tabel, gunakan:

SELECT CONSTRAINT_NAME, TABLE_NAME, CONSTRAINT_TYPE
FROM information_schema.TABLE_CONSTRAINTS
WHERE TABLE_NAME = 'account_ledger';

Pemeriksaan constraint juga bisa dinonaktifkan sementara melalui variabel check_constraint_checks dengan mengaturnya menjadi OFF.

DROP CONSTRAINT

Digunakan untuk menghapus constraint yang sudah ada pada tabel.

Contoh:

ALTER TABLE nama_tabel
DROP CONSTRAINT nama_constraint;

Nama constraint bisa ditentukan sendiri atau dibuat otomatis oleh MariaDB. Untuk melihat nama dan jenis constraint, kita bisa menggunakan information_schema.TABLE_CONSTRAINTS.

ADD SYSTEM VERSIONING

Digunakan untuk mengaktifkan system versioning pada tabel. Fitur ini memungkinkan MariaDB menyimpan riwayat perubahan data berdasarkan waktu.

DROP SYSTEM VERSIONING

Digunakan untuk menghapus fitur system versioning dari tabel.

ADD PERIOD FOR

Digunakan untuk menambahkan periode waktu pada tabel. Fitur ini berkaitan dengan system-versioned tables, application-time-period tables, dan bitemporal tables.

FORCE

ALTER TABLE ... FORCE digunakan untuk memaksa MariaDB membangun ulang tabel.

Contoh:

ALTER TABLE nama_tabel FORCE;

Pada InnoDB, proses pembangunan ulang tabel bisa membantu menggunakan kembali ruang penyimpanan yang sebelumnya ditempati oleh baris yang sudah dihapus. Namun, ruang tersebut baru benar-benar dikembalikan jika innodb_file_per_table diaktifkan.

Proses ini juga bisa gagal jika data atau nilai default tidak sesuai dengan pengaturan sql_mode yang sedang digunakan.

Partitions

MariaDB menyediakan beberapa pilihan ALTER TABLE untuk mengelola partisi pada tabel.

ADD PARTITION

Digunakan untuk menambahkan partisi baru ke tabel yang sudah menggunakan partitioning.

ANALYZE PARTITION

Digunakan untuk menganalisis partisi agar informasi statistiknya diperbarui.

CHECK PARTITION

Digunakan untuk memeriksa kondisi partisi pada tabel.

COALESCE PARTITION

Digunakan untuk mengurangi jumlah partisi pada tabel yang menggunakan metode HASH atau KEY.

CONVERT PARTITION / TABLE

Mulai MariaDB 11.4, fitur ini dapat digunakan untuk mengubah partisi menjadi tabel biasa atau sebaliknya.

CONVERT PARTITION: mengubah partisi menjadi tabel biasa.

CONVERT TABLE: memasukkan tabel biasa menjadi salah satu partisi pada tabel yang sudah dipartisi.

Fitur ini juga menyediakan pilihan WITH VALIDATION atau WITHOUT VALIDATION untuk mengatur pemeriksaan data.

DROP PARTITION

Digunakan untuk menghapus partisi tertentu beserta seluruh data yang ada di dalamnya. Fitur ini berlaku untuk partisi RANGE dan LIST.

EXCHANGE PARTITION

Mulai MariaDB 11.4, fitur ini digunakan untuk menukar isi suatu partisi dengan tabel lain melalui pertukaran tablespace.

OPTIMIZE PARTITION

Digunakan untuk mengoptimalkan partisi tertentu.

REMOVE PARTITIONING

Digunakan untuk menghapus pengaturan partitioning dari tabel.

REORGANIZE PARTITION

Digunakan untuk mengatur ulang partisi, misalnya membagi atau menggabungkan partisi tertentu.

TRUNCATE PARTITION

Digunakan untuk menghapus seluruh data dalam partisi tertentu tanpa menghapus struktur partisinya.

DISCARD TABLESPACE

Digunakan untuk melepaskan tablespace dari tabel InnoDB. Fitur ini biasanya digunakan dalam proses pemindahan atau pengelolaan tablespace.

IMPORT TABLESPACE

Digunakan untuk mengimpor tablespace ke tabel InnoDB. Tablespace tersebut harus berasal dari server sebelumnya dan telah disiapkan menggunakan FLUSH TABLES FOR EXPORT.

Perintah ALTER TABLE ... IMPORT TABLESPACE hanya berlaku untuk tabel InnoDB. Storage engine lain seperti Aria dan MyISAM biasanya bisa langsung mengenali file data setelah ditempatkan pada folder datadir yang benar.

ALGORITHM

ALGORITHM digunakan untuk menentukan cara MariaDB menjalankan perubahan struktur tabel. Pilihan ini merupakan bagian dari fitur Online DDL.

Ada beberapa jenis algoritma yang tersedia:

DEFAULT: menggunakan algoritma paling sesuai dengan operasi yang dilakukan.

COPY: membuat salinan tabel dengan struktur baru, lalu memindahkan data ke tabel tersebut.

INPLACE: melakukan perubahan menggunakan optimasi dari storage engine tanpa selalu menyalin seluruh tabel.

NOCOPY: melakukan perubahan tanpa membangun ulang clustered index.

INSTANT: melakukan perubahan tanpa mengubah file data.

ALGORITHM=DEFAULT

Merupakan pilihan default jika algoritma tidak ditentukan. MariaDB akan menggunakan cara yang paling sesuai dan efisien untuk perubahan yang dilakukan.

Variabel old_alter_table sudah deprecated. Variabel alter_algorithm yang sebelumnya digunakan untuk mengatur algoritma default juga dihapus mulai MariaDB 11.5.

ALGORITHM=COPY

Menggunakan cara lama dengan membuat tabel sementara, menyalin seluruh data, menghapus tabel asli, lalu mengganti tabel sementara dengan nama tabel asli.

Contoh gambaran prosesnya:

CREATE TEMPORARY TABLE tmp_tab (...);

INSERT INTO tmp_tab
SELECT * FROM original_tab;

DROP TABLE original_tab;

RENAME TABLE tmp_tab TO original_tab;

Cara ini bisa memakan waktu karena seluruh data harus disalin kembali. Jika ada beberapa perubahan yang membutuhkan pembangunan ulang tabel, sebaiknya gabungkan semuanya dalam satu perintah ALTER TABLE agar proses penyalinan tidak dilakukan berkali-kali.

Mulai MariaDB 11.2, sebagian besar operasi ALTER TABLE dengan ALGORITHM=COPY dapat menggunakan LOCK=NONE.

ALGORITHM=INPLACE

Digunakan untuk melakukan perubahan dengan memanfaatkan optimasi dari storage engine sehingga proses penyalinan dan pembangunan ulang tabel bisa dihindari jika memungkinkan.

Namun, beberapa operasi tetap membutuhkan pembangunan ulang tabel. Jadi, INPLACE tidak selalu berarti seluruh perubahan dilakukan tanpa membangun ulang tabel.

ALGORITHM=NOCOPY

Digunakan untuk menjalankan perubahan tanpa membangun ulang clustered index.

Jika operasi yang diminta tidak mendukung ALGORITHM=NOCOPY, MariaDB akan menghasilkan error daripada menjalankan proses yang mungkin membutuhkan waktu lebih lama.

ALGORITHM=INSTANT

Digunakan untuk menjalankan perubahan tanpa mengubah file data tabel.

Jika operasi yang dilakukan tidak mendukung algoritma ini, MariaDB akan menghasilkan error.

LOCK

LOCK digunakan untuk mengatur jenis penguncian tabel selama proses ALTER TABLE berlangsung. Pilihan yang tersedia antara lain:

DEFAULT: menggunakan penguncian paling ringan yang didukung oleh operasi tersebut.

NONE: tidak mengunci tabel sehingga aktivitas DML tetap bisa berjalan. Jika operasi tidak mendukung pilihan ini, MariaDB akan menghasilkan error.

SHARED: memberikan akses baca, tetapi membatasi perubahan data secara bersamaan.

EXCLUSIVE: mengunci tabel sehingga aktivitas DML lain tidak bisa berjalan selama proses berlangsung.

Setiap storage engine memiliki dukungan penguncian yang berbeda. Jika jenis lock yang dipilih tidak didukung oleh operasi tersebut, MariaDB akan menghasilkan error.

Jika tidak menentukan pilihan LOCK, MariaDB akan menggunakan LOCK=DEFAULT.

ALTER ONLINE TABLE memiliki fungsi yang sama dengan LOCK=NONE, yaitu memungkinkan aktivitas DML tetap berjalan selama perubahan tabel dilakukan.

Index Options

Pengaturan indeks pada ALTER TABLE mengikuti aturan dan pilihan yang sama seperti pada halaman CREATE TABLE.

Progress Reporting

MariaDB menyediakan fitur progress reporting untuk menampilkan perkembangan proses ALTER TABLE. Fitur ini dapat digunakan oleh client yang mendukung protokol pelaporan progres.

Contoh:

ALTER TABLE test ENGINE=Aria;

Saat proses berjalan, MariaDB dapat menampilkan informasi seperti tahap pekerjaan dan persentase penyelesaiannya.

Informasi progres juga bisa dilihat melalui:

SHOW PROCESSLIST

information_schema.PROCESSLIST

Aborting ALTER TABLE Operations

Jika proses ALTER TABLE dihentikan karena koneksi diputus atau perintah dibatalkan, MariaDB akan membatalkan perubahan secara bertahap.

Proses pembatalan ini bisa memerlukan waktu cukup lama, tergantung seberapa jauh proses perubahan sudah berjalan.

Pada algoritma COPY, proses pembatalan telah dioptimalkan agar tidak terlalu banyak menggunakan undo logging, sehingga pembatalan menjadi lebih cepat dibandingkan versi sebelumnya.

Atomic ALTER TABLE

ALTER TABLE bersifat atomic pada sebagian besar storage engine, termasuk InnoDB, MyRocks, MyISAM, dan Aria.

Artinya, jika server mengalami crash atau mati listrik saat proses perubahan berlangsung, setelah proses pemulihan selesai, kondisi tabel akan tetap konsisten. MariaDB akan menggunakan struktur tabel lama atau struktur tabel baru secara utuh.

Pada versi MariaDB yang lebih lama, gangguan saat proses perubahan bisa meninggalkan file sementara yang belum dibersihkan.

Replication

Mulai MariaDB 10.8, proses replikasi ALTER TABLE mengalami perubahan. Sebelumnya, perintah harus selesai dijalankan di server utama (primary) terlebih dahulu sebelum diteruskan ke server replica.

Pada versi 10.8 dan yang lebih baru, proses replikasi bisa dimulai di replica sejak perintah mulai dijalankan di primary. Dengan begitu, keterlambatan replikasi akibat operasi ALTER TABLE yang berat dapat dikurangi.

Examples

Berikut beberapa contoh penggunaan ALTER TABLE:

1. Menambahkan kolom baru

ALTER TABLE t1
ADD x INT;

Perintah ini menambahkan kolom x dengan tipe data INT ke tabel t1.

2. Menghapus kolom

ALTER TABLE t1
DROP x;

Perintah ini menghapus kolom x dari tabel t1.

3. Mengubah tipe data kolom

ALTER TABLE t1
MODIFY x BIGINT UNSIGNED;

Perintah ini mengubah tipe data kolom x menjadi BIGINT UNSIGNED.

4. Mengubah nama dan tipe data kolom

ALTER TABLE t1
CHANGE a b BIGINT UNSIGNED AUTO_INCREMENT;

Perintah ini mengubah nama kolom a menjadi b sekaligus mengubah tipe datanya.

5. Menggabungkan beberapa perubahan

ALTER TABLE t1
DROP x,
ADD x2 INT,
CHANGE y y2 INT;

Perintah ini melakukan beberapa perubahan sekaligus, yaitu menghapus kolom x, menambahkan kolom x2, dan mengganti nama kolom y menjadi y2.

Contoh lainnya

Mengubah storage engine dan menambahkan komentar pada tabel:

ALTER TABLE t1
ENGINE = InnoDB
COMMENT = 'First of three tables containing usage info';

Membangun ulang tabel:

ALTER TABLE t1 FORCE;

Menghapus indeks:

ALTER TABLE rooms
DROP INDEX u;

Menambahkan unique index:

ALTER TABLE rooms
ADD UNIQUE INDEX u(room_number);

Menambahkan primary key pada tabel dengan application-time period:

ALTER TABLE rooms
ADD PRIMARY KEY(room_number, p WITHOUT OVERLAPS);

Mulai MariaDB 10.8, proses replikasi perubahan tabel juga bisa diatur agar dimulai lebih awal dengan menjalankan perintah berikut sebelum ALTER TABLE:

SET @@SESSION.binlog_alter_two_phase = TRUE;

Dengan pengaturan tersebut, informasi perubahan akan dikirim ke replica dalam dua tahap, sehingga replica dapat mulai memproses perubahan lebih awal.

### Data Types
Data types adalah jenis data yang menentukan bentuk nilai yang bisa disimpan di dalam kolom tabel MariaDB. MariaDB menyediakan berbagai jenis tipe data, seperti angka, teks, tanggal dan waktu, data spasial, serta JSON.

### Data Type Storage Requirements
Bagian ini menjelaskan kebutuhan ruang penyimpanan untuk setiap tipe data. Informasi ini berguna untuk memperkirakan kapasitas penyimpanan dan mengatur struktur database agar lebih efisien.
### AUTO_INCREMENT
`AUTO_INCREMENT` digunakan untuk menghasilkan angka secara otomatis setiap kali data baru ditambahkan ke tabel. Fitur ini biasanya digunakan pada kolom ID agar setiap baris memiliki nomor yang berbeda.
### AUTO_INCREMENT FAQ
Bagian ini membahas pertanyaan yang sering muncul tentang `AUTO_INCREMENT`, seperti mengapa nomor urut bisa memiliki jeda, cara mengatur ulang nilai berikutnya, dan perbedaan perilakunya pada berbagai storage engine.
### NULL Values
`NULL` digunakan untuk menunjukkan bahwa suatu kolom tidak memiliki nilai atau nilainya belum diketahui. `NULL` berbeda dengan angka `0` atau teks kosong.

Dalam MariaDB, `NULL` memiliki aturan khusus saat digunakan bersama operator perbandingan dan fungsi tertentu.
### ROW TYPE OF
`ROW TYPE OF` merupakan fitur kompatibilitas PL/SQL yang digunakan untuk membuat variabel dengan struktur yang mengikuti satu baris data dari tabel atau cursor.

Dengan fitur ini, variabel bisa menyesuaikan struktur kolom tanpa harus menuliskan tipe data setiap kolom satu per satu.
### SERIAL
`SERIAL` merupakan singkatan dari kombinasi tipe data berikut:

```sql
BIGINT UNSIGNED NOT NULL AUTO_INCREMENT UNIQUE
```

Tipe data ini biasanya digunakan untuk membuat kolom ID yang nilainya bertambah otomatis dan harus unik.
### TYPE OF
`TYPE OF` digunakan untuk mendeklarasikan variabel atau parameter dengan tipe data yang mengikuti kolom tabel atau variabel lain yang sudah ada.

Fitur ini membantu agar tipe data yang digunakan tetap sesuai dengan sumber acuannya.

### Numeric Data Types
Numeric data types digunakan untuk menyimpan data berupa angka. Beberapa jenisnya antara lain:

- INT dan BIGINT: digunakan untuk menyimpan bilangan bulat dengan rentang nilai yang berbeda.
- DECIMAL(M,D): digunakan untuk menyimpan angka desimal dengan ketelitian tertentu.
- FLOAT dan DOUBLE: digunakan untuk menyimpan angka pecahan.

Pemilihan tipe data angka perlu disesuaikan dengan rentang nilai dan tingkat ketelitian yang dibutuhkan.
### Date and Time Data Types
Date and time data types digunakan untuk menyimpan informasi tanggal dan waktu. Jenis yang tersedia antara lain:

- **DATE:** menyimpan tanggal.
- **DATETIME:** menyimpan tanggal dan waktu.
- **TIMESTAMP:** menyimpan informasi waktu berdasarkan timestamp.
- **TIME:** menyimpan nilai waktu atau durasi.
- **YEAR:** menyimpan nilai tahun.

### String Data Types
String data types digunakan untuk menyimpan teks maupun data berbentuk biner. Beberapa jenisnya yaitu:

- **CHAR:** menyimpan teks dengan panjang tetap.
- **VARCHAR:** menyimpan teks dengan panjang yang dapat berubah sesuai isi data.
- **TEXT:** menyimpan teks dengan ukuran lebih besar.
- **BINARY:** menyimpan data biner dengan panjang tetap.
- **BLOB:** menyimpan data biner berukuran besar, seperti file atau gambar.

### 
